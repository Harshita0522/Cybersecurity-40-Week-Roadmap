# Day 4 – Cybersecurity Fundamentals

## Overview
Day 4 focused on foundational cybersecurity concepts, file integrity, security monitoring, attack types and incident response.

## Topics Covered
1. CIA Triad
2. Threats, Vulnerabilities and Risks
3. Malware Fundamentals
4. Defence in Depth
5. File Integrity Monitoring
6. Common Cyberattacks
7. Indicators of Compromise (IOCs)
8. Linux Network Monitoring
9. Linux Log Analysis
10. Incident Response Lifecycle
11. SOC Analyst Responsibilities

## Practical Exercises
- Generated SHA-256 file hashes.
- Modified files and compared hash values.
- Checked Linux file permissions.
- Inspected network connections.
- Explored Linux system logs.
- Investigated simulated SSH login activity.

## Important Commands

```bash
sha256sum evidence.txt
ls -l evidence.txt
chmod 600 evidence.txt
ip addr
ip route
ss -tulnp
ss -ant
ps aux
last
journalctl -u ssh
```

## Key Learning Outcomes
- Understand the CIA Triad.
- Identify common malware and cyberattacks.
- Understand security vulnerabilities and risks.
- Recognize common IOCs.
- Perform basic Linux network and log inspection.
- Understand the SOC incident investigation process.

## SOC Relevance
These concepts help SOC analysts monitor security events, investigate suspicious activity, identify possible compromises and support incident response.

## Completion Status
**Day 4: Completed**
**Roadmap:** 7-Week Intensive Cybersecurity & SOC Analyst Program
