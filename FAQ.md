# Frequently Asked Questions (FAQ)

Common questions about Get-SecurityEventsByIP and their answers.

## Table of Contents
- [Installation & Setup](#installation--setup)
- [Usage & Features](#usage--features)
- [Output & Formats](#output--formats)
- [Performance & Optimization](#performance--optimization)
- [Advanced Usage](#advanced-usage)
- [Support & Troubleshooting](#support--troubleshooting)

---

## Installation & Setup

### Q: Do I need to install the script?
**A:** No. Download the script and run it directly with `.\Get-SecurityEventsByIP.ps1`. No installation required.

### Q: Can I run this on a non-English Windows?
**A:** Yes, but security event descriptions will be in the system language. The script works on any Windows with PowerShell 5.1+.

### Q: Can I schedule this script to run automatically?
**A:** Yes. Use Windows Task Scheduler to run the script at regular intervals:
```powershell
$Action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-File C:\Scripts\Get-SecurityEventsByIP.ps1'
Register-ScheduledTask -Action $Action -Trigger (New-ScheduledTaskTrigger -Daily -At 2AM)
```

### Q: Do I need admin rights to run it?
**A:** Yes. You must run PowerShell as Administrator to read security event logs.

---

## Usage & Features

### Q: What's the difference between IP address and Source IP?
**A:** 
- **IP address** = IP you're searching for
- **Source IP** = IP attempting the authentication (shown in results)

### Q: Can I search for multiple IPs at once?
**A:** Search one IP per command, but you can use wildcards:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.*"
```

### Q: What CIDR ranges are supported?
**A:** All standard CIDR notations are supported:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "10.0.0.0/8"      # Class A
.\Get-SecurityEventsByIP.ps1 -IpAddress "172.16.0.0/12"    # Class B
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.0.0/16"   # Class C
```

### Q: What happens if I don't specify an IP address?
**A:** Script will collect ALL failed authentication attempts from the event log without IP filtering.

### Q: How far back does the script search?
**A:** By default, searches the entire Security event log. Use `-LastHours` or `-LastDays` to limit the range:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastHours 24
```

### Q: Can I search by date range?
**A:** Use `-LastHours` or `-LastDays` parameters for relative dates.

---

## Output & Formats

### Q: What output formats are supported?
**A:** The script supports multiple formats:
- **Text** (.txt) - Human-readable format
- **CSV** (.csv) - Spreadsheet-friendly format
- **JSON** (.json) - Machine-readable format
- **HTML** (.html) - Interactive report with charts
- **Markdown** (.md) - Git-friendly format
- **MySQL** (.sql) - Database import format

### Q: Can I view output without saving to file?
**A:** Yes. Omit the `-OutputPath` parameter to display results in console.

### Q: Can I export to MySQL database?
**A:** Yes. Use `-OutputPath "file.sql"` to generate SQL INSERT statements.

### Q: What columns are included in the output?
**A:** By default: TimeCreated, Account, SourceIP, LogonType, Result, Status

### Q: Can I customize output columns?
**A:** Yes. Use `-ShowColumns` parameter:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -ShowColumns TimeCreated,Account,SourceIP,Result
```

---

## Performance & Optimization

### Q: Why is the script running slowly?
**A:** Large event logs take time to search. Use `-LastHours` or `-LastDays` to limit the search range:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastDays 7
```

### Q: How long does the script typically run?
**A:** Depends on event log size:
- Last 24 hours: < 10 seconds
- Last 7 days: 15-30 seconds
- Full event log: 1-5 minutes

### Q: Can I run it on remote computers?
**A:** Yes. Modify the script to include `-ComputerName` parameter with remote server name.

---

## Advanced Usage

### Q: How do I filter by specific logon types?
**A:** Use the `-Category` parameter:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Category RDP
```

### Q: Can I get custom columns in output?
**A:** Yes, use `-ShowColumns` with comma-separated property names.

### Q: How do I exclude specific accounts from results?
**A:** Modify the script or filter the CSV output afterward using PowerShell:
```powershell
Import-Csv result.csv | Where-Object {$_.Account -notlike "SYSTEM" -and $_.Account -notlike "LOCAL SERVICE"}
```

### Q: Can I run the script in a batch job?
**A:** Yes, use Windows Task Scheduler or create a batch file:
```batch
powershell.exe -ExecutionPolicy Bypass -File "C:\Scripts\Get-SecurityEventsByIP.ps1" -IpAddress "192.168.1.100" -OutputPath "C:\Reports\report.csv"
```

---

## Support & Troubleshooting

### Q: Where can I report bugs?
**A:** [GitHub Issues](https://github.com/paulmann/Get-Windows-Security-Events-By-IP/issues)

### Q: Is there a version history?
**A:** Yes. Check the [GitHub Releases](https://github.com/paulmann/Get-Windows-Security-Events-By-IP/releases) page.

### Q: Can I contribute to the project?
**A:** Yes! Submit pull requests with improvements. See [[Contributing Guide]] for details.

### Q: Why am I not seeing any results?
**A:** 
1. Verify the IP address is correct
2. Check that security logging is enabled
3. Ensure you have admin privileges
4. Try expanding the date range with `-LastDays` parameter

### Q: How do I get technical support?
**A:** 
- Open an issue on GitHub
- Check [[Troubleshooting]] page
- Email: mid1977@gmail.com

---

**Last Updated:** December 2024