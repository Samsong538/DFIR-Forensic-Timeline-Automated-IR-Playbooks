# Live Memory Acquisition & Volatility 3 Forensics Lab

## Project Overview
This lab demonstrates live memory acquisition on a target Windows 10 host and modern memory forensics using Volatility 3 on Kali Linux. The goal was to detect, isolate, and analyze an obfuscated fileless PowerShell execution straight from raw RAM.

## Lab Architecture
![Live Memory Acquisition](lab-architecture.drawio.png)

* **Target Machine:** Windows 10 Enterprise (IP: 192.168.7.131)
* **Analysis Workstation:** Kali Linux (IP: 192.168.7.132)
* **Acquisition Tool:** WinPmem (v4.0.rc1)
* **Forensics Framework:** Volatility 3 (v2.28.2)

## Phase 1: Payload Execution & Memory Acquisition
1. Executed Obfuscated Command: Spawned a hidden PowerShell instance on the Windows target using a Base64 payload:

```
powershell.exe -nop -w hidden -e aGVsbG8=
```

2. Captured Live RAM: Used winpmem.exe as Administrator to acquire physical memory into a single image:

```
winpmem.exe acquire C:\memdump.raw
```

3. Network Data Transfer: Hosted memdump.raw locally via Python HTTP server on Windows and pulled it to Kali via wget:

```
# Windows Target
python -m http.server 8000

# Kali Linux
wget [http://192.168.7.131:8000/memdump.raw](http://192.168.7.131:8000/memdump.raw) -O ~/memdump.raw
```
![Windows HTTP Server](windows-data-transfer.png)

![Kali HTTP Server](Kali-data-transfer.png)

## Phase 2: Volatility 3 Analysis

1. Process Enumeration (windows.cmdline): Scanned process command-line parameters to locate active execution structures:

```
python3 vol.py -f ~/memdump.raw windows.cmdline
```
![Enumeration](Powershell-PID-4188.png)

* Key Finding: Flagged suspicious background process powershell.exe under PID 4188. The plugin returned a blank command line (-) due to paged-out memory structures.

2. Memory Extraction Attempts (dumpfiles / memmap / envars): Ran standard Volatility 3 extraction plugins against PID 4188:
* windows.dumpfiles: No executable backing files found in cache.
* windows.memmap: Generated fragmented raw page chunks.
* windows.envars: Returned empty table headers due to paged-out environment blocks.

3. Payload Analysis & Decoding: Decoded the known Base64 argument executed on the target machine directly within the Kali terminal:
```
echo "aGVsbG8=" | base64 -d; echo
```
![Decoding](Payload-decoding.png)

* Decoded Output: hello

4. Network Inspection (windows.netscan): Verified system network activity to check for outbound C2 channels:

```
python3 vol.py -f ~/memdump.raw windows.netscan
```
![Network Inspection](Network-Inspections.png)

* Result: Confirmed target process PID 4188 had no open TCP/UDP sockets. Flagged unbound UDP sockets associated with a separate PowerShell process (PID 6252).


## Key Takeaways

*  Fileless Malware Detection: Living-off-the-land binaries (like PowerShell) bypass traditional disk scanning, requiring memory analysis for discovery.
*  Obfuscation Analysis: De-anonymized Base64 command-line arguments using process context extraction.
*  Pivoting Around Memory Limitations: Learned how to identify and document paged-out process memory (PEB) when standard Volatility plugins (cmdline, dumpfiles, envars) encounter unmapped pages.

