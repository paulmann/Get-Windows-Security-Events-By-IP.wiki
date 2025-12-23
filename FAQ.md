# Frequently Asked Questions (FAQ)

Common questions about Get-SecurityEventsByIP and their answers.

## Table of Contents
- Installation & Setup
- Usage & Features
- Output & Formats
- Performance & Optimization
- Advanced Usage
- Support & Troubleshooting

---

## Installation & Setup

### Q: Do I need to install the script?
**A:** No. Download the script and run it directly with `.\Get-SecurityEventsByIP.ps1`. No installation required.

### Q: Can I run this on a non-English Windows?
**A:** Yes, but security event descriptions will be in the system language. The script works on any Windows with PowerShell 5.1+.

### Q: Can I schedule this script to run automatically?
**A:** Yes. Use Windows Task Scheduler to run the script at regular intervals:
```powershell
$action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-File "C:\Path\Get-SecurityEventsByIP.ps1" -OutputPath "C:\Reports\report.html"'
$trigger = New-ScheduledTaskTrigger -Daily -At 2AM
Register-ScheduledTask -Action $action -Trigger $trigger -TaskName "SecurityAnalysis"
```

### Q: Do I need admin rights to run it?
**A:** Yes. You must run PowerShell as Administrator to read security event logs.

---

## Usage & Features

### Q: What's the difference between IP address and Source IP?
**A:** IP address = IP you're searching for. Source IP = IP attempting the authentication (shown in results).

### Q: Can I search for multiple IPs at once?
**A:** Search one IP per command, but you can use wildcards:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.*"
```

### Q: What CIDR ranges are supported?
**A:** All standard CIDR notations are supported:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "10.0.0.0/8"    # Class A
.\Get-SecurityEventsByIP.ps1 -IpAddress "172.16.0.0/12"  # Class B
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.0.0/16" # Class C
```

### Q: What happens if I don't specify an IP address?
**A:** Script will collect ALL failed authentication attempts from the event log without IP filtering.

### Q: How far back does the script search?
**A:** By default, it searches all events in the security log. Use `-LastHours` or `-LastDays` to limit the range.

### Q: Can I search by date range?
**A:** Use `-LastHours` or `-LastDays` parameters:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastDays 7  # Last 7 days
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastHours 24 # Last 24 hours
```

---

## Output & Formats

### Q: What output formats are supported?
**A:** Text, CSV, JSON, HTML, Markdown, and MySQL. Auto-detected from file extension:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.txt"   # Text
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.csv"   # CSV
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.json"  # JSON
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.html"  # HTML
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.md"    # Markdown
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.sql"   # MySQL
```

### Q: Can I view output without saving to file?
**A:** Yes, just omit `-OutputPath`:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

### Q: Can I export to MySQL database?
**A:** Yes. Use SQL output format:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "queries.sql"
```
Then import SQL file into your database.

### Q: What columns are included in the output?
**A:** By default: TimeCreated, Account, SourceIP, LogonType, Status, Result, Computer. Use `-ShowColumns` to customize.

---

## Performance & Optimization

### Q: Why is the script running slowly?
**A:** Large event logs slow down processing. Solutions:
1. Limit time range: `-LastHours 24`
2. Use specific category: `-Category RDP`
3. Clear old events (if possible): `wevtutil cl Security`
4. Run on local computer (not remote)

### Q: How much data can it process?
**A:** Depends on event log size. 100,000 events typically processes in seconds. Very large logs (millions of events) may take minutes.

### Q: Can I analyze remote computers?
**A:** No, script analyzes local security log only. For remote analysis, run the script on the remote computer.

---

## Advanced Usage

### Q: How do I filter by specific logon types?
**A:** Use the `-Category` parameter:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -Category RDP        # RDP attempts
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -Category FileShare   # Network shares
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -Category Authentication # All auth
```

### Q: Can I get custom columns in output?
**A:** Yes, use `-ShowColumns`:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -ShowColumns TimeCreated,Account,SourceIP,Result
```

### Q: What's the difference between Status and Result?
**A:** Status = Windows status code (0xC00002EE). Result = Human-readable description ("The specified account password has expired").

---

## Support & Troubleshooting

### Q: Where can I report bugs?
**A:** Report on GitHub Issues: https://github.com/paulmann/Get-Windows-Security-Events-By-IP/issues

### Q: Is there a version history?
**A:** Yes, use `-Version` to check current version. Update with `-Update` parameter.

### Q: Can I contribute to the project?
**A:** Yes! Check GitHub repository for contribution guidelines.

### Q: Why am I not seeing any results?
**A:** See [[Troubleshooting]] page for "No Results Returned" section.

### Q: How do I get verbose output?
**A:** Use `-Verbose` parameter:
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Verbose
```

---

**Last Updated**: December 2024  
**Version**: 5.0.2