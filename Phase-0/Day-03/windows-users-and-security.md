# Windows Users and Security

## 1. Windows User Accounts
A user account allows a person or service to access a Windows computer.

Common account types:

- **Administrator:** Has elevated permissions to manage the system.
- **Standard User:** Has limited permissions for everyday activities.
- **Guest:** A restricted account type, where available.

## 2. Windows Groups
Groups allow administrators to manage permissions for multiple users.
Examples:
- Administrators
- Users
- Remote Desktop Users

## 3. Important PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-LocalUser` | Lists local user accounts |
| `Get-LocalGroup` | Lists local groups |
| `whoami` | Displays current username |
| `whoami /priv` | Displays current user's privileges |
| `Get-ExecutionPolicy` | Displays PowerShell execution policy |

## 4. Practical Exercises
```powershell
Get-LocalUser
Get-LocalGroup
whoami
whoami /priv
Get-ExecutionPolicy
```

## 5. What is PowerShell Execution Policy?
Execution Policy is a PowerShell safety feature that controls the conditions under which scripts can run.
Common policies:
- Restricted
- AllSigned
- RemoteSigned
- Unrestricted
- Bypass
Execution Policy is not a complete security boundary.

## 6. SOC Analyst Relevance

Windows account and privilege investigation helps analysts:
- Identify unexpected user accounts.
- Review user group memberships.
- Investigate excessive privileges.
- Understand script execution settings.
- Detect potentially unauthorized access.

## 7. Key Learning
User accounts, group memberships, privileges, and script execution settings are important areas of Windows security investigation.
