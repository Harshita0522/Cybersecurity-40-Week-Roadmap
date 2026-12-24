# Windows Task Scheduler

## 1. What is Task Scheduler?

Windows Task Scheduler is a built-in utility that automatically executes programs or scripts at predefined times or when specific events occur.

## 2. Common Uses

- Running scheduled maintenance tasks.
- Automatically executing scripts.
- Performing system backups.
- Starting applications at login.
- Running tasks at specific intervals.

## 3. Important PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-ScheduledTask` | Lists scheduled tasks |
| `Get-ScheduledTaskInfo` | Displays task execution information |
| `Get-ScheduledTask -TaskName "TaskName"` | Retrieves a specific task |
| `Get-ScheduledTask \| Select-Object TaskName, State` | Displays task names and states |

## 4. Understanding Scheduled Tasks

Important properties:

- **Task Name:** Name of the scheduled task.
- **Trigger:** Condition that starts the task.
- **Action:** Program or script executed.
- **State:** Current task status.
- **Run As:** Account used to execute the task.

## 5. Identifying Suspicious Scheduled Tasks

SOC analysts should investigate:

- Unknown scheduled tasks.
- Tasks executing scripts from unusual locations.
- Unexpected PowerShell execution.
- Tasks running with administrator privileges.
- Tasks configured to execute at unusual intervals.

Scheduled tasks can be abused by attackers to maintain persistence.

## 6. Practical Exercises

```powershell
Get-ScheduledTask
Get-ScheduledTaskInfo -TaskName "TaskName"
Get-ScheduledTask | Select-Object TaskName, State
```

Replace `TaskName` with an actual task name from your system.

## 7. SOC Analyst Relevance
Task Scheduler investigation helps SOC analysts identify suspicious automation, unauthorized persistence mechanisms, and unexpected script execution.

## 8. Key Learning

Scheduled tasks are useful for automation but can also be abused by attackers to maintain access to compromised systems.
