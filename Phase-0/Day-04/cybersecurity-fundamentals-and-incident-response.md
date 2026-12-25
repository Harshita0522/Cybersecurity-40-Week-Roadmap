# Day 4 – Cybersecurity Fundamentals & Incident Response

## 1. CIA Triad
The CIA Triad represents three fundamental principles of information security.

### Confidentiality
Ensures that information is accessible only to authorized individuals.

Examples:
- Password protection
- Encryption
- Access control

### Integrity
Ensures that information remains accurate and is not modified without authorization.

Examples:
- File hashing
- Digital signatures
- File integrity monitoring

### Availability
Ensures that systems and information remain accessible when required.

Examples:
- Backups
- Redundant servers
- Disaster recovery

## 2. Threats, Vulnerabilities and Risks

| Term | Definition | Example |
|---|---|---|
| Threat | Potential danger to a system | Hacker |
| Vulnerability | Weakness that can be exploited | Outdated software |
| Risk | Potential loss resulting from a threat exploiting a vulnerability | Data breach |

## 3. Malware Fundamentals
Malware is malicious software designed to damage systems, steal information or gain unauthorized access.

| Malware | Description |
|---|---|
| Virus | Attaches itself to files and spreads when executed |
| Worm | Self-replicates and spreads across systems |
| Trojan | Disguises itself as legitimate software |
| Ransomware | Encrypts files and demands payment |
| Spyware | Secretly collects user information |
| Keylogger | Records keyboard input |

## 4. Defence in Depth
Defence in Depth is a cybersecurity strategy that uses multiple security layers to protect an organization.

Important security layers:
1. Physical security
2. Network security
3. Endpoint security
4. Application security
5. Data security
6. Identity and access management
7. Monitoring and incident response

## 5. File Integrity Monitoring
File Integrity Monitoring (FIM) helps identify unauthorized modifications to files.

### Generate a SHA-256 hash

```bash
echo "SOC Security Training" > evidence.txt
sha256sum evidence.txt
```

### Modify the file

```bash
echo "Unauthorized modification" >> evidence.txt
sha256sum evidence.txt
```

The hash changes when file contents change.

### Check file permissions

```bash
ls -l evidence.txt
chmod 600 evidence.txt
ls -l evidence.txt
```

Permission 600 means:
- Owner: Read and write
- Group: No permissions
- Others: No permissions

### Verify file integrity

```bash
sha256sum evidence.txt > evidence.sha256
sha256sum -c evidence.sha256
```

Expected output:

`evidence.txt: OK`

## 6. Common Cyberattacks

| Attack | Description |
|---|---|
| Phishing | Fake messages used to steal information |
| Brute Force | Repeated password guessing |
| DoS | Overwhelms a service to make it unavailable |
| DDoS | Uses multiple systems to overwhelm a service |
| MITM | Intercepts communication between parties |
| SQL Injection | Injects malicious SQL into application inputs |
| XSS | Injects malicious scripts into web pages |
| Password Spraying | Tries common passwords against multiple accounts |
| Privilege Escalation | Gains higher permissions |
| Insider Threat | Security risk originating from an insider |

## 7. Indicators of Compromise (IOCs)
Indicators of Compromise are observable signs that a system may have been compromised.

Common IOCs:
- Suspicious IP addresses
- Malicious domain names
- Suspicious URLs
- File hashes
- Unusual file paths
- Suspicious processes
- Unexpected registry modifications
- Unusual login activity

## 8. Linux Network Monitoring
Important commands used to inspect network activity:

```bash
ip addr
ip route
ss -tulnp
ss -ant
sudo lsof -i -P -n
```

### Process monitoring

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

These commands help identify processes consuming significant CPU and memory resources.

## 9. Linux Log Analysis
Logs record activities performed by the operating system, applications and users.

### Important Linux log files

| Log file | Purpose |
|---|---|
| /var/log/auth.log | Authentication events on Ubuntu/Debian |
| /var/log/syslog | General system events |
| /var/log/kern.log | Kernel-related events |
| /var/log/wtmp | Login history |
| /var/log/btmp | Failed login records |

### Useful log analysis commands

```bash
sudo ls -lah /var/log/
sudo tail -n 20 /var/log/auth.log
sudo grep -i "failed" /var/log/auth.log
last
sudo lastb
sudo journalctl -p err -n 20
journalctl -u ssh
journalctl --since "1 hour ago"
```

Note: Log locations and availability depend on the Linux distribution and logging configuration.

## 10. Incident Response Lifecycle
Incident Response is the process of identifying, investigating and managing security incidents.

Main stages:
1. Preparation – Prepare tools, policies and response teams.
2. Detection and Analysis – Identify and investigate suspicious activity.
3. Containment – Limit the impact of an incident.
4. Eradication – Remove malware and the root cause.
5. Recovery – Restore affected systems safely.
6. Lessons Learned – Document findings and improve security.

## 11. Important SOC Terminology

| Term | Full Form |
|---|---|
| SOC | Security Operations Center |
| SIEM | Security Information and Event Management |
| EDR | Endpoint Detection and Response |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| IR | Incident Response |
| IOC | Indicator of Compromise |
| TTP | Tactics, Techniques and Procedures |

### Additional terms
- False Positive: Benign activity incorrectly identified as malicious.
- False Negative: Malicious activity that is not detected.

## 12. Practical SOC Investigation

### Scenario: Suspicious SSH Login Activity

Sample log:

```text
Dec 25 10:10:01 server sshd: Failed password for admin from 192.168.1.50
Dec 25 10:10:05 server sshd: Failed password for admin from 192.168.1.50
Dec 25 10:10:09 server sshd: Failed password for admin from 192.168.1.50
Dec 25 10:11:15 server sshd: Accepted password for admin from 192.168.1.50
```

### Analyst observations
- Multiple failed login attempts.
- Repeated attempts from the same IP address.
- A successful login followed the failures.
- Possible brute-force activity or compromised credentials.

### Investigation steps
1. Verify whether the login was authorized.
2. Check the affected account's activity.
3. Investigate the source IP address.
4. Preserve relevant logs.
5. Escalate and contain the incident if compromise is confirmed.

## 13. SOC Analyst Responsibilities
- Monitor security alerts.
- Investigate suspicious activities.
- Analyze authentication and system logs.
- Identify indicators of compromise.
- Monitor network connections.
- Preserve investigation evidence.
- Escalate security incidents.
- Document investigation findings.

## 14. Practical Learning Completed
- Generated and compared SHA-256 hashes.
- Modified a test file and observed hash changes.
- Checked Linux file permissions.
- Inspected network connections.
- Examined Linux system and authentication logs.
- Studied common cyberattacks and IOCs.
- Practised a simulated SSH login investigation.
- Learned the Incident Response Lifecycle.

---

## Day 4 – Key Takeaways
- Understand the CIA Triad.
- Differentiate threats, vulnerabilities and risks.
- Recognize common malware and cyberattacks.
- Understand Defence in Depth.
- Use SHA-256 for file integrity verification.
- Identify common Indicators of Compromise.
- Inspect Linux network activity.
- Analyze Linux logs.
- Understand the Incident Response Lifecycle.

**Status: Day 4 Completed**
