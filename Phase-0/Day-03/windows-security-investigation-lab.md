# Windows Security Investigation Lab

## 1. Objective
Practice basic Windows security investigation using built-in PowerShell commands.

## 2. System Information

```powershell
Get-ComputerInfo
whoami
```

Purpose:
- Identify system information.
- Identify the currently logged-in user.

## 3. User Investigation

```powershell
Get-LocalUser
Get-LocalGroup
whoami /priv
```

Purpose:
- Examine local user accounts.
- Identify local groups.
- Review current user privileges.

## 4. Process Investigation

```powershell
Get-Process
Get-Process | Sort-Object CPU -Descending
```

Purpose:
- Examine running processes.
- Identify processes with high CPU usage.

## 5. Network Investigation

```powershell
ipconfig /all
netstat -ano
```

Purpose:
- Examine network configuration.
- Identify active connections and associated process IDs.

## 6. Event Log Investigation

```powershell
Get-WinEvent -LogName Security -MaxEvents 10
```

Purpose:
- Examine recent Windows Security events.
- Identify authentication-related activities.

Note: Administrator privileges may be required to access some Security logs.

## 7. Defender Investigation

```powershell
Get-MpComputerStatus
Get-MpThreat
```

Purpose:
- Check antivirus protection status.
- Examine detected threats.

## 8. Firewall Investigation

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule -Enabled True
```

Purpose:
- Check firewall profile status.
- Examine enabled firewall rules.

## 9. Key Learning
This lab introduces basic Windows investigation techniques used by SOC analysts.
These commands help collect information about users, processes, network connections, event logs, antivirus protection, and firewall configurations.

## 10. Important Note

This is a basic investigation lab using built-in Windows tools. No security settings or system configurations are intentionally modified.
