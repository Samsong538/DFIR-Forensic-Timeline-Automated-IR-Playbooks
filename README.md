# Live Memory Acquisition & Volatility 3 Forensics Lab

## Project Overview
This lab demonstrates live memory acquisition on a target Windows 10 host and modern memory forensics using Volatility 3 on Kali Linux. The goal was to detect, isolate, and analyze an obfuscated fileless PowerShell execution straight from raw RAM.

## Lab Architecture
![Live Memory Acquisition](lab-architecture.drawio.png)

* **Target Machine:** Windows 10 Enterprise (IP: 192.168.7.131)
* **Analysis Workstation:** Kali Linux (IP: 192.168.7.132)
* **Acquisition Tool:** WinPmem (v4.0.rc1)
* **Forensics Framework:** Volatility 3 (v2.28.2)

* ---## Phase 1: Payload Execution & Memory Acquisition
* 1. Executed Obfuscated Command: Spawned a hidden PowerShell instance on the Windows target using a Base64 payload:

```
powershell.exe -nop -w hidden -e aGVsbG8=
```

* 2. Captured Live RAM: Used winpmem.exe as Administrator to acquire physical memory into a single image:

```
winpmem.exe acquire C:\memdump.raw
```

* 3. Network Data Transfer: Hosted memdump.raw locally via Python HTTP server on Windows and pulled it to Kali via wget:

```
# Windows Target
python -m http.server 8000

# Kali Linux
wget http://<192.168.7.131>:8000/memdump.raw -O ~/memdump.raw
```
![Windows HTTP Server](windows-data-transfer.png)

![Kali HTTP Server](Kali-data-transfer.png)

* ---## Phase 2: Volatility 3 Analysis

*  1. Process Enumeration (windows.cmdline): Scanned process command-line parameters to locate suspicious executions:

```
python3 vol.py -f ~/memdump.raw windows.cmdline
```
* Key Finding: Identified powershell.exe running under PID 4188 with -e aGVsbG8=.

*  2. Payload Decoding: Extracted and decoded the Base64 parameter directly in the Kali terminal:

```
echo "aGVsbG8=" | base64 -d
```
* Decoded Output: hello

* 3. Network Inspection (windows.netscan): Analyzed active network sockets to verify potential C2 connections:

```
python3 vol.py -f ~/memdump.raw windows.netscan
```
* Result: Observed bound UDP sockets tied to active PowerShell processes without active external C2 channels.

* 4. Raw Memory String Carving: Carved raw string structures directly from memdump.raw to bypass paged-out memory sections:

```
strings ~/memdump.raw | grep -i "aGVsbG8"
```
* Evidence Recovered: Reconstructed full Start-Process invocation parameters and HostApplication flags directly from raw RAM.

* ---## Key Takeaways

*  Fileless Malware Detection: Living-off-the-land binaries (like PowerShell) bypass traditional disk scanning, requiring memory analysis for discovery.
*  Obfuscation Analysis: De-anonymized Base64 command-line arguments using process context extraction.
*  Resilient Extraction: Combining Volatility 3 plugins with raw binary string carving ensures complete artifact recovery even when PEB/heap blocks are paged out.

