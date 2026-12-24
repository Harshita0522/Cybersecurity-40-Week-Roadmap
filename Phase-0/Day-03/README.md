# Day 3 – Linux Services and PowerShell Basics

## Topics Covered

- Linux Services and systemd
- Managing Linux services using systemctl
- Introduction to Windows PowerShell
- Windows system information
- Process and service investigation
- Network investigation
- Windows users and security

## Linux Practical Commands
```bash
systemctl list-units --type=service --state=running
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
```

## PowerShell Practical Commands
```powershell
$PSVersionTable
whoami
Get-ComputerInfo
Get-Process
Get-Service
Get-Date
Get-Location
```

## Network Investigation
```powershell
ipconfig
ipconfig /all
ping 8.8.8.8
netstat -ano
```

## Windows Security Commands
```powershell
Get-LocalUser
Get-LocalGroup
whoami /priv
Get-ExecutionPolicy
```

## Revision

Completed a 10-question Day 3 knowledge assessment.
