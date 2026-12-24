# Day 03 – System Administration and Security Investigation

## 1. Topics Covered

### Linux
- Linux services
- systemd
- systemctl commands
- Service monitoring

### Windows
- PowerShell basics
- Network investigation
- User accounts and privileges
- Windows Event Logs
- Process investigation
- Task Scheduler
- Microsoft Defender
- Windows Firewall

## 2. Commands Practiced

### Linux

```bash
systemctl status ssh
systemctl list-units --type=service --state=running
systemctl is-active ssh
```

### Windows PowerShell

```powershell
Get-Process
Get-Service
Get-LocalUser
Get-ScheduledTask
Get-WinEvent -LogName Security -MaxEvents 10
Get-MpComputerStatus
Get-NetFirewallProfile
ipconfig /all
netstat -ano
```

## 3. Cybersecurity Skills Developed
- Basic Linux service management.
- Windows system administration.
- User and privilege investigation.
- Process and network monitoring.
- Windows security log analysis.
- Endpoint security investigation.
- Basic firewall inspection.

## 4. SOC Analyst Relevance
A SOC analyst must understand how operating systems work and how to investigate suspicious activities.
Day 03 introduced practical commands and tools that help analysts examine system behavior and collect information during security investigations.

## 5. Learning Outcome
By completing Day 03, I developed foundational knowledge of Linux services, Windows administration, and basic endpoint security investigation.
These skills will support my future work with SIEM tools, endpoint detection, and incident response.
