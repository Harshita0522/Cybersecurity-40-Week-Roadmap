# Linux Services and systemd

## 1. What is a Linux Service?
A Linux service is a background program that performs specific tasks without requiring continuous user interaction.
Examples:
- SSH
- Cron
- Apache
- NetworkManager

## 2. What is systemd?
systemd is a system and service manager used by many Linux distributions.
It manages system services and controls their startup and shutdown.

## 3. What is systemctl?
systemctl is a command-line utility used to manage systemd services.

## 4. Important Commands

| Command | Purpose |
|---|---|
| `systemctl status ssh` | Checks SSH service status |
| `systemctl start ssh` | Starts SSH |
| `systemctl stop ssh` | Stops SSH |
| `systemctl restart ssh` | Restarts SSH |
| `systemctl is-active ssh` | Checks whether SSH is running |
| `systemctl is-enabled ssh` | Checks automatic startup |
| `systemctl enable ssh` | Enables startup at boot |
| `systemctl disable ssh` | Disables startup at boot |

## 5. Service States
- **Active (running):** Service is currently running.
- **Inactive (dead):** Service is stopped.
- **Failed:** Service encountered an error.
- **Enabled:** Service is configured to start automatically.
- **Disabled:** Service is not configured for automatic startup.

## 6. Practical Exercises
```bash
systemctl list-units --type=service --state=running
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
```

## 7. SOC Analyst Relevance

Monitoring Linux services helps analysts identify:
- Unexpected services.
- Suspicious service activity.
- Failed services.
- Unauthorized startup configurations.

## 8. Key Learning
Active and enabled are different:
- Active means running now.
- Enabled means configured to start automatically at boot.
