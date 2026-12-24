# Windows Event Logs

## 1. What are Windows Event Logs?
Windows Event Logs are records of activities occurring on a Windows operating system.
They help administrators and SOC analysts monitor system activity and investigate security incidents.

## 2. Types of Windows Event Logs

- **Application:** Records application-related events.
- **System:** Records operating system and service events.
- **Security:** Records security-related activities such as logons and account changes.
- **Setup:** Records installation and setup events.

## 3. Important Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4648 | Logon using explicit credentials |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4726 | User account deleted |
| 4732 | Member added to a security-enabled local group |

## 4. Viewing Event Logs

Open:
`Event Viewer → Windows Logs → Security`

You can also use PowerShell:

```powershell
Get-EventLog -LogName Security -Newest 10
```

Alternative:

```powershell
Get-WinEvent -LogName Security -MaxEvents 10
```

## 5. SOC Analyst Relevance
Windows Event Logs help SOC analysts:
- Investigate failed login attempts.
- Identify successful logins.
- Detect suspicious account creation.
- Investigate privilege changes.
- Build timelines during security incidents.

## 6. Practical Exercises
```powershell
Get-WinEvent -ListLog *
Get-WinEvent -LogName Security -MaxEvents 10
Get-WinEvent -LogName System -MaxEvents 10
```

Note: Access to some Security events may require administrator privileges.

## 7. Key Learning
Windows Event Logs provide valuable evidence for detecting suspicious activities and investigating security incidents.
