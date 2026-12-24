# Windows Process Investigation

## 1. What is a Process?
A process is an instance of a running program.

Examples:
- Chrome
- PowerShell
- Notepad
- Windows Defender

## 2. What is Process Investigation?
Process investigation involves examining running programs to identify unusual or potentially malicious activity.

## 3. Important PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-Process` | Lists running processes |
| `Get-Process -Name chrome` | Finds Chrome processes |
| `Get-Process | Sort-Object CPU -Descending` | Sorts processes by CPU usage |
| `Get-Process | Select-Object Name, Id, CPU` | Displays selected process details |
| `Stop-Process -Id 1234` | Stops a process using its PID |

## 4. Understanding Process Information

Important process attributes:
- **Process Name:** Name of the running program.
- **PID:** Unique process identifier.
- **CPU:** Processor time used by the process.
- **Memory:** RAM currently used by the process.

## 5. Identifying Suspicious Processes

SOC analysts should investigate:
- Unknown process names.
- Processes running from unusual locations.
- Unexpected high resource consumption.
- Suspicious parent-child process relationships.
- Processes executing unusual commands.

Note: High CPU or memory usage alone does not prove malicious activity.

## 6. Practical Exercises
```powershell
Get-Process
Get-Process | Sort-Object CPU -Descending
Get-Process | Select-Object Name, Id, CPU
Get-Process -Name chrome
```

## 7. SOC Analyst Relevance
Process investigation helps analysts identify suspicious programs, investigate malware execution, and understand potentially malicious system activity.

## 8. Key Learning

Process information is an important source of evidence during Windows security investigations.
