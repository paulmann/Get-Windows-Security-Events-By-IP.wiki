# Best Practices Guide

Recommended approaches and strategies for optimal use of Get-SecurityEventsByIP.

## Table of Contents
- Data Management
- Security & Privacy
- Performance Optimization
- Reporting & Documentation
- Automation & Scheduling
- Compliance & Audit

---

## Data Management

### Regular Backups
Always preserve historical security data for long-term analysis.

**Best Practice: Archive Reports**
```powershell
# Create dated backups
$Date = Get-Date -Format "yyyy-MM-dd"
.\Get-SecurityEventsByIP.ps1 -IpAddress "*" -OutputPath "C:\Archives\SecurityEvents_$Date.csv"

# Store in cloud (OneDrive, Azure, etc.)
# Retain for compliance requirements (typically 1-3 years)
```

### Organize Output Files
Maintain clear directory structure for easy retrieval.

```
C:\SecurityReports\
├── Daily\            # Daily runs
├── Weekly\           # Weekly summaries
├── Monthly\          # Monthly reports
├── Archive\          # Historical data (older than 90 days)
└── By-IP\            # Organized by IP address
```

### Data Retention Policy
- **Real-time analysis**: Keep local (30 days)
- **Compliance**: Archive (1-3 years)
- **Trend analysis**: Keep summary reports (6-12 months)

---

## Security & Privacy

### Protect Sensitive Output
Security reports contain sensitive authentication data.

**Best Practice: File Permissions**
```powershell
# Run script and set restrictive permissions
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "C:\Reports\report.csv"

# Restrict access
$ACL = Get-Acl "C:\Reports\report.csv"
$AccessRule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "Domain\SecurityTeam", 
    "FullControl", 
    "Allow"
)
$ACL.SetAccessRule($AccessRule)
Set-Acl -Path "C:\Reports\report.csv" -AclObject $ACL
```

### Limit Distribution
- Share reports only with authorized personnel
- Use encrypted email or secure file transfer
- Redact sensitive columns when sharing

### Secure Report Access
```powershell
# Generate HTML report with password protection
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -OutputPath "report.html"

# Store in encrypted container or SharePoint with access controls
```

---

## Performance Optimization

### Optimal Parameter Combinations

**For Large Networks (many events)**
```powershell
# Most efficient: time + category filtering
.\Get-SecurityEventsByIP.ps1 `
  -IpAddress "192.168.1.*" `
  -Category RDP `
  -LastHours 24 `
  -OutputPath "report.csv"
```

**For Historical Analysis**
```powershell
# Use monthly runs instead of querying entire log
.\Get-SecurityEventsByIP.ps1 `
  -IpAddress "IP" `
  -LastDays 30 `
  -OutputPath "monthly_report.csv"
```

### Index by Frequency
```powershell
# Most important IPs first
$IPs = @(
    "192.168.1.100",  # Known attacker
    "10.0.0.50",      # Problem account
    "172.16.*"        # Monitored subnet
)

foreach ($IP in $IPs) {
    .\Get-SecurityEventsByIP.ps1 -IpAddress $IP -OutputPath "C:\Reports\$IP.csv"
}
```

### Local vs Remote
- **Local execution**: Always preferred (5-10x faster)
- **Remote execution**: Run script on remote system, retrieve results
- **Avoid**: Querying remote event logs directly

---

## Reporting & Documentation

### Generate Professional Reports

**HTML Reports for Management**
```powershell
# Beautiful, interactive HTML output
.\Get-SecurityEventsByIP.ps1 `
  -IpAddress "192.168.1.100" `
  -OutputPath "C:\Reports\Executive_Summary.html"
```

**CSV for Data Analysis**
```powershell
# Import into Excel or Power BI
.\Get-SecurityEventsByIP.ps1 `
  -IpAddress "192.168.1.*" `
  -OutputPath "C:\Data\security_events.csv"

# Import into Power BI
# Create dashboard from the CSV data
```

### Document Findings

**Best Practice: Create Investigation Reports**
```
Security Investigation Report
=============================
Date: 2024-12-23
IP Address: 192.168.1.100
Investigator: [Name]

Summary:
- 247 failed RDP attempts in last 7 days
- Likely brute force attack
- Recommend: Block IP, Reset affected passwords

Attachments:
- detailed_events.csv
- timeline_analysis.html
```

---

## Automation & Scheduling

### Daily Security Scans

**Automated Daily Analysis**
```powershell
# PowerShell script: Daily-SecurityScan.ps1
$Date = Get-Date -Format "yyyy-MM-dd"
$ReportPath = "C:\Reports\Daily\$Date"

New-Item -ItemType Directory -Path $ReportPath -Force

# Known problem IPs
$ProblematicIPs = @(
    "203.0.113.50",   # Known attacker
    "198.51.100.100"
)

foreach ($IP in $ProblematicIPs) {
    .\Get-SecurityEventsByIP.ps1 `
        -IpAddress $IP `
        -LastHours 24 `
        -OutputPath "$ReportPath\$IP.csv"
}

# Report all failed attempts
.\Get-SecurityEventsByIP.ps1 `
    -LastHours 24 `
    -OutputPath "$ReportPath\all_failed_auth.csv"
```

### Windows Task Scheduler Setup

```powershell
# Create scheduled task
$ScriptPath = "C:\SecurityTools\DailyAnalysis.ps1"
$TaskName = "Daily Security Analysis"

$Action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-NoProfile -ExecutionPolicy Bypass -File '$ScriptPath'"

$Trigger = New-ScheduledTaskTrigger `
    -Daily `
    -At "02:00 AM"

$Settings = New-ScheduledTaskSettingsSet `
    -RunOnlyIfNetworkAvailable `
    -RestartIfEnabled

Register-ScheduledTask `
    -TaskName $TaskName `
    -Action $Action `
    -Trigger $Trigger `
    -Settings $Settings `
    -RunLevel Highest `
    -Force
```

### Alert on Suspicious Activity

```powershell
# Send alert if threshold exceeded
$Results = .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastHours 1

if ($Results.Count -gt 10) {
    # Send alert email
    Send-MailMessage `
        -From "security@company.com" `
        -To "securityteam@company.com" `
        -Subject "ALERT: Suspicious activity detected" `
        -Body "IP 192.168.1.100 has $($Results.Count) failed attempts in last hour" `
        -SmtpServer "smtp.company.com"
}
```

---

## Compliance & Audit

### Maintain Audit Trail

**Best Practice: Log All Analysis**
```powershell
# Create audit log
$LogFile = "C:\Logs\SecurityAnalysis.log"
$Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
$User = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name

Add-Content -Path $LogFile -Value "$Timestamp | $User | Analysis of 192.168.1.100 | Results: 247 events found"
```

### Compliance Requirements

**For Different Standards:**
- **PCI-DSS**: Retain logs 1 year, accessible within 1 month
- **HIPAA**: Retain access logs 6 years
- **GDPR**: Document all access, obtain consent
- **SOX**: Retain 7+ years, audit trail required

### Document Access

```powershell
# Track who accessed reports
Get-Acl "C:\Reports\report.csv" | Format-List

# Enable audit logging
auditpol /set /subcategory:"File System" /success:enable /failure:enable
auditpol /set /subcategory:"Logon/Logoff" /success:enable /failure:enable
```

---

## Security Analysis Workflow

### Incident Investigation Workflow

1. **Initial Analysis**
   ```powershell
   .\Get-SecurityEventsByIP.ps1 -IpAddress "<suspected-ip>" -LastDays 7
   ```

2. **Detailed Review**
   - Identify attack patterns
   - Determine accounts targeted
   - Note timeframe and frequency

3. **Threat Assessment**
   - Brute force (100+ attempts)
   - Targeted (few high-value accounts)
   - Automated (consistent timing)

4. **Response**
   - Block IP/range if malicious
   - Reset passwords
   - Monitor for similar patterns

5. **Documentation**
   - Save analysis and reports
   - Document decisions
   - Update security policies

---

## Quick Reference: Best Practices Summary

| Practice | Recommendation | Benefit |
|----------|---------------|---------|
| Backups | Daily/Weekly | Data preservation |
| Retention | 1+ years | Compliance, trends |
| Automation | Daily/Weekly | Consistency |
| Performance | Limit time range | Faster results |
| Security | Restrict access | Protect sensitive data |
| Documentation | Track all activity | Audit trail, compliance |
| Alerts | Set thresholds | Quick response |
| Testing | Before production | Avoid mistakes |

---

**Last Updated**: December 2024  
**Version**: 5.0.2