# Project 001 - Windows System Diagnostics

### Objective 
Learn how to inspect Windows system performance
and troubleshoot basic network connectivity.

### Environment
- Operating System: Windows 11
- Tools: Task Manager, Event Viewer, Command Prompt, PowerShell

## Tasks Completed

### 1. CPU Inspection
Used Task Manager to inspect CPU utilization and identify which processes were using the most processor resources.

### CPU Inspection and Diagnostics

- Checked overall CPU utilization in Task Manager.
- Sorted running processes by CPU usage to identify applications using the most resources.
- Reviewed resource-intensive applications and considered whether their activity was expected.
  <img width="1619" height="795" alt="Screenshot 2026-12-23 135958" src="https://github.com/user-attachments/assets/763ad6c5-3300-411f-b922-f12fe7836520" />

### 2. Memory Inspection

Used Task Manager to inspect RAM utilization and identify applications consuming the most memory.

### Memory Inspection and Diagnostics

- Checked overall memory usage.
- Identified applications and processes using the most RAM.
- Observed memory usage over time to see whether consumption continued to increase.

  <img width="1619" height="795" alt="Screenshot 2026-12-23 140003" src="https://github.com/user-attachments/assets/9aa62773-746c-4a0a-9b36-7731f9b246a7" />

### 3. Disk Inspection

Used Task Manager and PowerShell to review disk activity and inspect physical disk information.

### Disk Inspection and Diagnostics

- Checked disk active time in Task Manager.
- Identified processes using disk resources.
- Used the PowerShell command `Get-PhysicalDisk` to inspect physical disk information.
  <img width="1619" height="795" alt="Screenshot 2026-12-23 140007" src="https://github.com/user-attachments/assets/31a7516b-0abf-4a66-a3fb-2138be4452a8" />

### 4. Network Configuration and Diagnostics

Used Command Prompt to inspect network configuration and practice basic connectivity and DNS checks.

### Network Inspection and Diagnostics

- Used `ipconfig /all` to inspect IP addresses, subnet masks, default gateways, and DNS server information.
- Used `ipconfig /release` and `ipconfig /renew` to release and request a new DHCP IPv4 address.
- Used `ping` to test network reachability and check response times.
- Used `nslookup` to query DNS and `ipconfig /flushdns` to clear the local DNS resolver cache.
  <img width="1619" height="795" alt="Screenshot 2026-12-23 140014" src="https://github.com/user-attachments/assets/0e31db3e-12ca-4658-9181-404286ee1d0a" />

### 5. Event Viewer and System Logs

Used Event Viewer to inspect Windows system logs and review system activity.

### Event Log Inspection

- Opened Event Viewer and navigated to Windows Logs → System.
- Reviewed system events and their descriptions.
- Practiced using system logs as a starting point for investigating potential Windows and connectivity issues.
  <img width="1922" height="1184" alt="Screenshot 2026-12-26 181453" src="https://github.com/user-attachments/assets/ff99f4fd-2310-4dd9-9df0-d29b70284822" />
