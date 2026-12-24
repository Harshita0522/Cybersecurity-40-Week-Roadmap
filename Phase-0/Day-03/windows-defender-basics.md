# Windows Defender Basics

## 1. What is Windows Defender?
Microsoft Defender Antivirus is a built-in security solution in Windows that helps protect systems against malware, viruses, spyware, and other threats.

## 2. Important Features
- Real-time protection
- Virus and threat protection
- Firewall integration
- Threat detection
- Security updates

## 3. Important PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-MpComputerStatus` | Displays Defender security status |
| `Get-MpThreat` | Displays detected threats |
| `Get-MpPreference` | Displays Defender configuration |
| `Start-MpScan -ScanType QuickScan` | Starts a quick scan |
| `Start-MpScan -ScanType FullScan` | Starts a full scan |

## 4. Understanding Defender Status

Important properties include:
- **AntivirusEnabled:** Indicates whether antivirus protection is enabled.
- **RealTimeProtectionEnabled:** Indicates whether real-time protection is enabled.
- **QuickScanAge:** Shows how long ago the last quick scan occurred.
- **FullScanAge:** Shows how long ago the last full scan occurred.

## 5. Practical Exercises
Run PowerShell as Administrator if required.

```powershell
Get-MpComputerStatus
Get-MpThreat
Get-MpPreference
```

Optional: Start a quick scan.

```powershell
Start-MpScan -ScanType QuickScan
```

## 6. SOC Analyst Relevance

Microsoft Defender helps SOC analysts:
- Investigate malware detections.
- Check antivirus protection status.
- Identify disabled security features.
- Investigate suspicious threats.
- Understand endpoint security.

## 7. Key Learning

Microsoft Defender provides endpoint protection and useful security information for investigating Windows systems.
