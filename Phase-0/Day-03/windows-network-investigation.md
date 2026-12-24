# Windows Network Investigation

## 1. What is Network Investigation?
Network investigation involves examining network configurations, connectivity, and active connections to identify unusual activity or potential security issues.

## 2. Important Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration |
| `ipconfig /all` | Displays detailed network information |
| `ping 8.8.8.8` | Tests connectivity to an IP address |
| `netstat -ano` | Displays network connections, listening ports, and PIDs |

## 3. Understanding IP Configuration
An IP address identifies a device on a network.
Important network information:
- IPv4 address
- Subnet mask
- Default gateway
- DNS server
- Physical (MAC) address

## 4. Understanding Ping
Ping tests whether a destination can be reached using ICMP echo requests.
Example:

```powershell
ping 8.8.8.8
```
A successful response indicates that the destination responded to the request. A failed response does not always mean the destination is unavailable because ICMP may be blocked.

## 5. Understanding Netstat
The command:
```powershell
netstat -ano
```
Displays:
- Protocol
- Local address and port
- Foreign address and port
- Connection state
- Process ID (PID)

Common connection states:
- LISTENING
- ESTABLISHED
- TIME_WAIT
- CLOSE_WAIT

## 6. SOC Analyst Relevance
Network investigation helps analysts:
- Identify active network connections.
- Investigate unusual ports.
- Identify processes associated with connections.
- Troubleshoot connectivity problems.
- Investigate potentially suspicious network activity.

## 7. Practical Exercises
```powershell
ipconfig
ipconfig /all
ping 8.8.8.8
netstat -ano
```

## 8. Key Learning
Network commands provide useful information about system connectivity and active communications.
