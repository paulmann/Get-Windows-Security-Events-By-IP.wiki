# Best Practices Guide

Recommended approaches and strategies for optimal use of Get-SecurityEventsByIP.

---

## Data Management

### Regular Backups
- **Export reports regularly** to avoid losing historical data
- Store exports in cloud storage (OneDrive, Azure, etc.)
- Archive old reports monthly

### Example Backup Script
```
$Date = Get-Date -Format "yyyy-MM-dd"
.\Get-SecurityEventsByIP.ps1 -IpAddress "*" -OutputPath "C:\Backups\security_events_$Date.csv"
```

---

## Security Monitoring

### Real-Time Monitoring
```
# Run every hour via Task Scheduler
.\Get-SecurityEventsByIP.ps1 -LastHours 1 -OutputPath "C:\Reports\latest.html"
```

### Suspicious Activity Patterns
Look for:
- Multiple failed authentication attempts from same IP
- Authentication attempts at unusual times
- Rapid login attempts (brute force indicators)
- Multiple user accounts from single IP

### Create Incident Response Templates
```
# When suspicious activity is detected:
.\Get-SecurityEventsByIP.ps1 -IpAddress "<suspicious_ip>" -LastDays 7 -OutputPath "incident_report.html"
```

---

## Performance Optimization

### Optimize Event Log Size
- Windows Security event log grows quickly
- Increase size to 2 GB minimum (recommended)
- Set retention to 30+ days for historical analysis

### Query Optimization
For large environments, use:
1. **Time filters first** - Narrow the dataset
2. **Specific categories** - RDP, FileShare, etc.
3. **CIDR ranges** - Focus on network segments
4. **Column limiting** - Show only needed data

### Example Optimized Command
```
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.0.0/24" -LastHours 6 -Category RDP -ShowColumns TimeCreated,Account,Result -OutputPath "report.csv"
```

---

## Compliance & Auditing

### HIPAA Compliance
```
# Monthly access log export
.\Get-SecurityEventsByIP.ps1 -LastDays 30 -OutputPath "compliance_audit_$(Get-Date -f yyyy-MM).csv"
```

### PCI-DSS Requirements
- Maintain 90+ days of audit logs
- Export weekly reports
- Monitor failed access attempts

### SOX IT Controls
- Document all security event analysis
- Maintain audit trail of investigations
- Export reports with timestamps

---

## Automation

### Scheduled Daily Reports
```
# Task Scheduler: Run daily at 6 AM
Powershell.exe -ExecutionPolicy Bypass -File "C:\Scripts\Get-SecurityEventsByIP.ps1" -LastDays 1 -OutputPath "C:\Reports\daily_$(Get-Date -f yyyy-MM-dd).html"
```

### Automated Alert System
```
# If script detects suspicious activity, send alert
$Report = .\Get-SecurityEventsByIP.ps1 -IpAddress "*" -LastHours 1
if ($Report.Count -gt 100) {
    Send-AlertEmail -Severity High -Message "Unusual authentication activity detected"
}
```

### Archive Old Reports
```
# Delete reports older than 90 days
Get-ChildItem "C:\Reports\*.csv" -OlderThan 90 | Remove-Item
```

---

## Report Distribution

### Executive Reporting
- Export to HTML for easy viewing
- Include summary statistics
- Focus on high-level trends

### Technical Analysis
- Export to CSV for detailed investigation
- Use Excel pivot tables for analysis
- Create custom dashboards in PowerBI

### Database Integration
```
# Export to MySQL/MariaDB for long-term storage
.\Get-SecurityEventsByIP.ps1 -IpAddress "*" -OutputPath "events.sql"
# Then import into database
```

---

## Documentation

### Maintain Investigation Log
- Document each security incident
- Record IP addresses, timestamps, findings
- Store in central location for audit trail

### Create Runbooks
- Document standard procedures
- Example: "RDP Brute Force Detection Playbook"
- Include commands and analysis steps

---

## Troubleshooting Performance

### If Reports Run Too Slowly
1. Reduce time range
2. Filter by specific category
3. Use text output instead of HTML
4. Analyze specific subnets instead of whole network

### If Event Log is Filling Up
1. Increase log size
2. Archive events monthly
3. Clear old events if necessary

---

**See Also**: [[Advanced Features]] | [[Troubleshooting]] | [[Usage Examples]]