# Windows Firewall Basics

## 1. What is Windows Firewall?
Windows Defender Firewall is a Windows security feature that monitors and controls incoming and outgoing network traffic based on predefined security rules.

## 2. Main Functions
- Blocks unauthorized network connections.
- Controls incoming and outgoing traffic.
- Allows trusted applications and services.
- Helps protect systems from network-based threats.

## 3. Important PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-NetFirewallProfile` | Displays firewall profiles |
| `Get-NetFirewallRule` | Lists firewall rules |
| `Get-NetFirewallProfile \| Select-Object Name, Enabled` | Displays firewall profile status |
| `Get-NetFirewallRule -Enabled True` | Lists enabled firewall rules |

## 4. Firewall Profiles
Windows Firewall has three main profiles:
- **Domain:** Used when connected to an authenticated domain network.
- **Private:** Used for trusted private networks.
- **Public:** Used for public networks such as public Wi-Fi.

## 5. Practical Exercises

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-NetFirewallRule -Enabled True
```

## 6. SOC Analyst Relevance
Firewall investigation helps SOC analysts:
- Identify suspicious firewall rules.
- Investigate unauthorized network access.
- Detect unexpected open communication paths.
- Review blocked and allowed network traffic.
- Understand endpoint network protection.

## 7. Key Learning

Windows Firewall helps control network communication and plays an important role in endpoint security.
