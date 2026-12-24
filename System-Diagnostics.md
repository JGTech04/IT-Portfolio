# Project 001 - Windows System Diagnostics

### Objective 
Learn how to inspect Windows system performance
and troubleshoot basic network connectivity.

### Environment
- Operating System: Windows 11
- Tools: Task Manager, Command Prompt, Powershell

## Tasks Completed

### 1. CPU Inspection
Used Task Manager to inspect CPU utilization.
### CPU Troubleshooting
- Checked CPU utilization in Task Manager.
- Sorted running processes by CPU usage.
- How to identify applications consuming excessive resources and determining whether or not that task is necessary or not.
<img width="1619" height="795" alt="Screenshot 2026-12-23 135958" src="https://github.com/user-attachments/assets/763ad6c5-3300-411f-b922-f12fe7836520" />

### 2. Memory Inspection
Used Task Manager to inspect RAM utilization.
### Memory Troubleshooting
- Checked RAM utilization.
- Identified applications using the most memory.
- Check if that task is continually increasing memory consumption and discovering it's origin.
<img width="1619" height="795" alt="Screenshot 2026-12-23 140003" src="https://github.com/user-attachments/assets/9aa62773-746c-4a0a-9b36-7731f9b246a7" />

### 3. Disk Inspection
Reviewed disk activity and storage performance.
### Disk Troubleshooting
- Checked disk active time.
- Investigated processes using disk resources.
- Checking physical disk health by using command "Get-PhysicalDisk" in Powershell.
<img width="1619" height="795" alt="Screenshot 2026-12-23 140007" src="https://github.com/user-attachments/assets/31a7516b-0abf-4a66-a3fb-2138be4452a8" />

### 4. Network Configuration
Used multiple commands to inspect connection information.
### Network Troubleshooting
- Used command: <mark>"ipconfig /all"</mark> to inspect network IP/APIPA addresses.
- Used command <mark>"ipconfig /release"</mark> and <mark>"ipconfig /renew"</mark> to remove then request a new HDCP IPv4 lease.
- Used multiple <mark>"ping"</mark> commands in order to test reachability of the network and measure its latency.
- Used command <mark>"nslookup"</mark> and <mark>"ipconfig /flushdns"</mark> to investigate DNS then resetting the device's cache if necessary.
<img width="1619" height="795" alt="Screenshot 2026-12-23 140014" src="https://github.com/user-attachments/assets/0e31db3e-12ca-4658-9181-404286ee1d0a" />
