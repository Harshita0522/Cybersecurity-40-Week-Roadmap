# Network Security and Tools

## 1. What is Network Security?
Network security refers to protecting computer networks, connected devices, and data from unauthorized access, misuse, modification, and attacks.

Its main purpose is to maintain:
- **Confidentiality:** Only authorized users can access information.
- **Integrity:** Information remains accurate and unchanged.
- **Availability:** Systems and services remain accessible.

These three principles are known as the CIA Triad.

## 2. Common Network Attacks

### 1. DoS Attack (Denial of Service)
A DoS attack attempts to make a system or service unavailable by overwhelming it with traffic or requests.

### 2. DDoS Attack (Distributed Denial of Service)
A DDoS attack uses multiple compromised devices to overwhelm a target system.

### 3. ARP Spoofing
ARP spoofing occurs when an attacker sends fake ARP messages to associate their MAC address with another device's IP address.
It can allow an attacker on a local network to intercept or redirect traffic.

### 4. DNS Spoofing
DNS spoofing involves providing false DNS information to redirect users toward incorrect or malicious destinations.

### 5. Man-in-the-Middle (MITM)
A MITM attack occurs when an attacker secretly intercepts or modifies communication between two parties.

### 6. Port Scanning
Port scanning is the process of checking a system for open ports and available network services.
Attackers may use it to identify potential entry points.

## 3. What is a Firewall?
A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on security rules.

### Types of Firewalls
- Network-based firewall.
- Host-based firewall.
- Next-Generation Firewall (NGFW).

**Example:**
A firewall can block unauthorized incoming connections while allowing legitimate HTTPS traffic.

## 4. What is IDS and IPS?

### IDS (Intrusion Detection System)
An IDS monitors network or system activities and generates alerts when suspicious behavior is detected.

### IPS (Intrusion Prevention System)
An IPS monitors traffic and can automatically block or prevent detected malicious activity.

| IDS | IPS |
|---|---|
| Detects suspicious activity | Detects and blocks suspicious activity |
| Generates alerts | Can take preventive action |
| Usually passive | Usually inline |

## 5. Important Network Security Tools

### 1. Wireshark
Wireshark is a network protocol analyzer used to capture and inspect network packets.

**Uses:**
- Analyze network traffic.
- Investigate suspicious communication.
- Understand network protocols.
- Troubleshoot network problems.

### 2. Nmap
Nmap stands for Network Mapper.
It is used to discover hosts and services on a network.

**Uses:**
- Network discovery.
- Port scanning.
- Service identification.
- Security auditing.

Example:
```bash
nmap 192.168.1.10
```

Only scan systems you own or have permission to test.

### 3. tcpdump
tcpdump is a command-line packet analyzer.

It helps capture and inspect network traffic.

Example:
```bash
sudo tcpdump -i eth0
```

Here, `-i` specifies the network interface.

### 4. Netcat
Netcat is a networking utility used to read and write data across network connections.

**Uses:**
- Testing network connectivity.
- Checking services.
- Troubleshooting connections.

### 5. Snort
Snort is an open-source network intrusion detection and prevention system.

**Uses:**
- Monitor network traffic.
- Detect suspicious activities.
- Generate security alerts.
- Analyze network attacks.

### 6. Suricata
Suricata is an open-source network threat detection engine.

**Uses:**
- Network intrusion detection.
- Network intrusion prevention.
- Protocol analysis.
- Network security monitoring.

## 6. Common Networking Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Displays Windows IP configuration |
| `ip addr` | Displays Linux IP addresses |
| `ping` | Tests network connectivity |
| `tracert` | Traces network route on Windows |
| `traceroute` | Traces network route on Linux |
| `nslookup` | Queries DNS information |
| `netstat` | Displays network connections |
| `ss -tulnp` | Displays listening ports and processes on Linux |

### Examples

Check network connectivity:
```bash
ping google.com
```

Display Linux IP addresses:
```bash
ip addr
```

Check listening ports:
```bash
sudo ss -tulnp
```

Check DNS resolution:
```bash
nslookup google.com
```

## 7. Importance for SOC Analysts
Network security knowledge helps SOC analysts:
- Detect suspicious network connections.
- Investigate unusual traffic patterns.
- Identify unauthorized access attempts.
- Analyze firewall and IDS/IPS alerts.
- Investigate possible data exfiltration.
- Understand network-based attacks.

### Practical SOC Example
Suppose a monitoring system generates an alert indicating multiple connection attempts to different ports on a server.

A SOC analyst can:
1. Identify the source IP address.
2. Examine the destination IP address.
3. Investigate the targeted ports.
4. Analyze network traffic using Wireshark.
5. Check IDS alerts from Suricata or Snort.
6. Determine whether the activity is suspicious.

## 8. Interview Questions

**Q1. What is network security?**
Network security protects networks and connected devices from unauthorized access and cyberattacks.

**Q2. What is the difference between IDS and IPS?**
IDS detects suspicious activities and generates alerts, while IPS can detect and block malicious traffic.

**Q3. What is Wireshark?**
Wireshark is a network protocol analyzer used to capture and inspect packets.

**Q4. What is Nmap?**
Nmap is a network discovery and port-scanning tool.

**Q5. What is a firewall?**
A firewall monitors and filters network traffic based on predefined security rules.

**Q6. What is ARP spoofing?**
ARP spoofing is an attack in which an attacker sends fake ARP messages to redirect local network traffic.

**Q7. What is Suricata?**
Suricata is an open-source network threat detection engine used for intrusion detection, prevention, and network monitoring.

## Conclusion
Network security is an important part of cybersecurity. Understanding network attacks, security devices, and monitoring tools helps SOC analysts detect, investigate, and respond to network-based threats.
