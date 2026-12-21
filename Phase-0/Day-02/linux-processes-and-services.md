Linux Processes and Services

1. What is a Process?
A process is a program currently running on a computer.

Every process has a unique Process ID (PID).
Examples:
- Terminal
- Firefox
- SSH

2. Important Process Commands
Command| Purpose
"ps aux"| Displays running processes
"top"| Monitors processes in real time
"pidof"| Finds process IDs by program name
"pgrep"| Searches for process IDs
"kill"| Sends a signal to a process

3. Practical Commands
ps aux
top
pidof bash
pgrep -a sleep
sleep 300 &
kill PID

Replace PID with the actual process ID.

4. Understanding Services

A service is a background program that provides functionality to the system or other programs.
Examples:
- SSH
- Networking
- Cron

Ubuntu commonly uses systemd to manage services.

5. Important systemctl Commands
Command| Purpose
"systemctl status ssh"| Checks SSH status
"sudo systemctl start ssh"| Starts SSH
"sudo systemctl stop ssh"| Stops SSH
"sudo systemctl restart ssh"| Restarts SSH
"systemctl is-active ssh"| Checks whether SSH is running
"systemctl list-units --type=service"| Lists active services

6. Practical Learning
- Monitored running processes using "ps aux" and "top".
- Identified process IDs.
- Created and terminated a test process.
- Checked SSH service status.
- Started SSH and verified that it was active.

7. SOC Analyst Relevance

Process and service monitoring helps security analysts identify:
- Suspicious processes.
- Unauthorized services.
- Unusual system activity.
- Potential malicious programs.
