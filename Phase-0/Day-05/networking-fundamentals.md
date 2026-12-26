# Networking Fundamentals

## 1. What is Computer Networking?
Computer networking is the process of connecting two or more devices to communicate and share resources.

**Examples:**
- Computers connected through Wi-Fi.
- Sharing files between computers.
- Accessing websites through the internet.

## 2. What is an IP Address?
An IP (Internet Protocol) address is a logical address assigned to a device on a network.
It helps identify devices and enables communication between them.

**Example:**
```text
192.168.1.10
```

### Types of IP Addresses

**1. Public IP Address**
- Used to identify a network on the internet.
- Assigned by an Internet Service Provider (ISP).
- Can be reachable from the internet, subject to network configuration.

**2. Private IP Address**
- Used inside private networks.
- Generally not directly reachable from the public internet.
- Common private IPv4 ranges:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

## 3. IPv4 and IPv6

### IPv4
- Uses 32-bit addresses.
- Contains four octets.
- Uses decimal notation.
- Example: `192.168.1.1`

### IPv6
- Uses 128-bit addresses.
- Contains eight groups of hexadecimal digits.
- Uses colons as separators.
- Example: `2001:db8::1`

## 4. What is a Subnet Mask?
A subnet mask separates the network portion and host portion of an IPv4 address.

**Example:**
```text
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
CIDR: /24
```

Here:
- First 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.
- Total addresses = 256.
- Traditionally usable host addresses = 254.

## 5. What is CIDR?
CIDR stands for Classless Inter-Domain Routing.
It represents the network portion of an IP address using a slash followed by a number.

**Example:**
```text
192.168.1.0/24
```

Here, `/24` means that 24 bits are used for the network portion.

### Important CIDR Examples

| CIDR | Total IPv4 Addresses | Traditional Usable Hosts |
|---|---:|---:|
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /30 | 4 | 2 |

*Note: Traditional usable-host calculations exclude the network and broadcast addresses. Special cases such as /31 and /32 work differently.*

## 6. What is a MAC Address?
MAC stands for Media Access Control.
It is a hardware address associated with a network interface.

**Example:**
```text
00:1A:2B:3C:4D:5E
```

It is mainly used for communication within a local network.

## 7. What is ARP?
ARP stands for Address Resolution Protocol.
It helps find the MAC address associated with an IPv4 address on a local network.

**Example:**
If a computer wants to communicate with `192.168.1.20`, it uses ARP to discover the corresponding MAC address.

## 8. What is a Default Gateway?
A default gateway is a device, usually a router, that forwards traffic from a local network to other networks.

**Example:**
```text
192.168.1.1
```

## 9. What is DNS?
DNS stands for Domain Name System.
It translates domain names into IP addresses.

**Example:**

```text
google.com → IP Address
```

Without DNS, users would need to remember IP addresses instead of domain names.

## 10. Common Networking Protocols

| Protocol | Purpose | Default Port |
|---|---|---|
| HTTP | Web communication | 80 |
| HTTPS | Secure web communication | 443 |
| FTP | File transfer | 21 |
| SSH | Secure remote access | 22 |
| DNS | Domain name resolution | 53 |
| DHCP | Automatic IP configuration | 67/68 |
| SMTP | Sending emails | 25 |
| RDP | Remote desktop access | 3389 |

## 11. TCP vs UDP

### TCP (Transmission Control Protocol)
- Connection-oriented.
- Provides reliable data delivery.
- Uses acknowledgements and retransmissions.
- Example: HTTPS communication.

### UDP (User Datagram Protocol)
- Connectionless.
- Does not guarantee delivery.
- Generally has lower communication overhead.
- Example: DNS queries and online gaming.

## 12. Important Networking Devices

| Device | Function |
|---|---|
| Router | Connects different networks |
| Switch | Connects devices within a LAN |
| Hub | Sends received data to all connected ports |
| Firewall | Filters network traffic |
| Modem | Connects a network to an ISP |

## 13. Why Networking Matters in Cybersecurity?
A SOC analyst needs networking knowledge to:
- Investigate suspicious IP addresses.
- Analyze network traffic.
- Identify unusual connections.
- Investigate port scanning.
- Understand firewall alerts.
- Detect possible network attacks.

## 14. Interview Questions

**Q1. What is an IP address?**
A logical address used to identify a device on a network.

**Q2. What is the difference between TCP and UDP?**
TCP provides reliable, connection-oriented communication, while UDP provides connectionless communication without guaranteed delivery.

**Q3. What is DNS?**
DNS translates domain names into IP addresses.

**Q4. What is ARP?**
ARP discovers the MAC address associated with an IPv4 address on a local network.

**Q5. What is CIDR?**
CIDR is a method of representing IP network ranges using prefix notation.

**Q6. What is a default gateway?**
It forwards traffic from a local network to other networks.

## Conclusion
Networking fundamentals are essential for understanding how devices communicate. They also help cybersecurity professionals investigate attacks, analyze network traffic, and monitor suspicious activities.
