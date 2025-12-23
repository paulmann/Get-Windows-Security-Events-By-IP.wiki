# Frequently Asked Questions (FAQ)

Common questions about Get-SecurityEventsByIP and their answers.

---

## Installation & Setup

### Q: Do I need to install the script?
A: No. Download the script and run it directly with `.\ Get-SecurityEventsByIP.ps1`. No installation required.

### Q: Can I run this on a non-English Windows?
A: Yes, but security event descriptions will be in the system language. The script works on any Windows with PowerShell 5.1+.

### Q: Can I schedule this script to run automatically?
A: Yes. Use Windows Task Scheduler to run the script at regular intervals. Example:
```
Powershell.exe -ExecutionPolicy Bypass -File "C:\path\Get-SecurityEventsByIP.ps1" -IpAddress "192.168.1.100" -OutputPath "C:\Reports\daily_report.html"
```

---

## Usage & Features

### Q: How do I analyze multiple IP addresses?
A: Comma-separate them:
```
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100,192.168.1.101,192.168.1.102"
```

### Q: Can I analyze entire networks?
A: Yes, use CIDR notation:
```
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.0/24"
```

### Q: Which is faster - CSV or HTML output?
A: Text format is fastest. CSV is second. HTML and JSON are slower for large datasets.

### Q: Can I create custom reports?
A: Export to CSV or JSON and process with Excel, PowerBI, or other tools.

---

## Data & Events

### Q: How far back does the security event log keep data?
A: Default is 1-3 weeks depending on system. Check Event Viewer for your log size and retention settings.

### Q: What if my event log is too small?
A: Increase the event log size in Event Viewer:
1. Open Event Viewer
2. Right-click Security log
3. Properties → Change Maximum Log Size

### Q: Can this detect RDP brute force attacks?
A: Yes. Use `-Category RDP -LastHours 24` to see recent RDP attempts.

### Q: What event IDs does this script monitor?
A: Primarily 4624 (success) and 4625 (failure). See [[Parameters Reference]] for details.

---

## Advanced Questions

### Q: Can I export directly to a database?
A: Yes, use `-OutputPath "file.sql"` for MySQL/MariaDB format.

### Q: How do I filter by specific time range?
A: Use `-LastHours` or `-LastDays` for relative times. For absolute times, manually filter the CSV output.

### Q: Can I exclude certain users?
A: Filter the output manually in Excel or use PowerShell to process the CSV:
```
Import-Csv results.csv | Where-Object {$_.Account -ne 'SYSTEM'} | Export-Csv filtered.csv
```

### Q: Is the script case-sensitive?
A: No for IPs and parameters. Yes for column names in `-ShowColumns`.

---

## Support

### Q: Where can I report bugs?
A: GitHub Issues: https://github.com/paulmann/Get-Windows-Security-Events-By-IP/issues

### Q: How do I get the latest version?
A: Use the `-Update` parameter:
```
.\Get-SecurityEventsByIP.ps1 -Update
```

### Q: Is this script free?
A: Yes, MIT License. Free for personal and commercial use.