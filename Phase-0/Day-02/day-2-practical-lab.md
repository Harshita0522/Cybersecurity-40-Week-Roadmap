Day 2 – Practical Lab

1. Linux User and Group Management
sudo adduser socuser
sudo groupadd security
sudo usermod -aG security socuser
id socuser
groups socuser
getent passwd socuser
getent group security

2. Linux File Permissions
touch test.txt
chmod 755 test.txt
chmod 700 test.txt
chmod o+r test.txt
sudo chown socuser:security test.txt
sudo chgrp security test.txt
ls -l test.txt
umask

3. Process Management
ps aux
top
pgrep -a sleep
sleep 300 &
kill PID

4. Service Management
systemctl status ssh
sudo systemctl start ssh
systemctl is-active ssh

5. Privilege Escalation Awareness
whoami
sudo -l
find / -perm -4000 -type f 2>/dev/null
ls -l /etc/passwd /etc/shadow

6. Security Concepts Learned
- Vertical privilege escalation
- Horizontal privilege escalation
- SUID permissions
- Least privilege principle
- Secure file permissions
- Process and service monitoring

7. Hands-on Achievement
- Created a Linux user and group.
- Added a user to a supplementary group.
- Changed file permissions and ownership.
- Inspected Linux processes.
- Started and verified the SSH service.
- Inspected SUID files and sensitive account files.
- Completed OverTheWire Bandit Levels 6–10.

Environment: Kali Linux / Ubuntu Linux lab

Learning focus: Linux administration and SOC fundamentals.
