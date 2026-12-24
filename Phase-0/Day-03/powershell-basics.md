# Windows PowerShell Basics

## 1. What is PowerShell?
PowerShell is a command-line shell and scripting language developed by Microsoft.
It is used for:
- System administration
- Task automation
- Process management
- Service management
- Security investigation

## 2. Important PowerShell Commands

| Command | Purpose |
|---|---|
| `$PSVersionTable` | Displays PowerShell version information |
| `whoami` | Displays current username |
| `Get-ComputerInfo` | Displays system information |
| `Get-Process` | Lists running processes |
| `Get-Service` | Lists Windows services |
| `Get-Date` | Displays current date and time |
| `Get-Location` | Displays current directory |

## 3. Practical Exercises
```powershell
$PSVersionTable
whoami
Get-ComputerInfo
Get-Process
Get-Service
Get-Date
Get-Location
```

## 4. Understanding Processes
A process is a running instance of a program.
Examples:
- Browser
- Notepad
- PowerShell
`Get-Process` displays information about running processes.

## 5. Understanding Services
Windows services are background programs that provide operating system or application functionality.
`Get-Service` displays installed Windows services and their status.
Common states:
- Running
- Stopped

## 6. SOC Analyst Relevance
PowerShell helps SOC analysts:
- Investigate running processes.
- Examine system information.
- Monitor Windows services.
- Automate repetitive investigation tasks.

## 7. Key Learning
PowerShell is an important tool for Windows administration and cybersecurity investigations.
