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
# Export detailed backups
.\Get-SecurityEventsByIP.ps1 -IpAddress "*" -OutputPath "C:\Archives\SecurityEvents-$(Get-Date -Format 'yyyy-MM-dd').csv"

# Store in cloud (OneDrive, Azure, etc.)
# Retain for compliance requirements (typically 1-3 years)
```

### Organize Output Files

Maintain clear directory structure for easy retrieval.

```
C:\SecurityReports\
├── Daily\           # Daily runs
├── Weekly\          # Weekly summaries
├── Monthly\         # Monthly reports
├── Archive\         # Historical data (older than 90 days)
└── by-IP\           # Organized by IP address
```

### Data Retention Policy

- **Real-time analysis**: Keep local (30 days)
- **Compliance Archive**: (1-3 years)
- **Trend analysis**: Keep summary reports (6-12 months)

---

## Security & Privacy

### Protect Sensitive Output

Security reports contain sensitive authentication data.

**Best Practice: File Permissions**
```powershell
# Run script and set restrictive permissions
.\Get-SecurityEventsByIP.ps1 "192.168.1.100" -OutputPath "C:\Reports\report.csv"

# Restrict access
$Acl = Get-Acl "C:\Reports\report.csv"
# Remove inheritance
$Acl.SetAccessRuleProtection($true, $true)
# Keep only admin access
$Access = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "BUILTIN\Administrators",
    "FullControl",
    "Allow"
)
$Acl.SetAccessRule($Access)
Set-Acl "C:\Reports\report.csv" -AclObject $Acl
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

### Use Time Filters for Speed

Limit data range to improve query performance.

```powershell
# Fast: Recent data only
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastHours 24

# Better than: Entire event log
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

### Run During Off-Peak Hours

Schedule intensive queries during low-activity periods to avoid impact on production systems.

### Optimal Parameter Combinations

```powershell
# Most efficient
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -LastHours 24 -Category RDP

# Less efficient (large time range, all categories)
.\Get-SecurityEventsByIP.ps1 -IpAddress "IP" -LastDays 30
```

---

## Reporting & Documentation

### Generate Professional Reports

Use HTML output for executive summaries.

```powershell
# Create professional report
.\Get-SecurityEventsByIP.ps1 -IpAddress "203.0.113.42" -OutputPath "report.html" -LastDays 7
```

### Document Findings

Include:
- IP address analyzed
- Date range covered
- Number of events found
- Severity assessment
- Recommended actions

### Schedule Automated Reports

Create daily/weekly summaries using Windows Task Scheduler or automation tools.

---

## Automation & Scheduling

### Daily Security Scans

```powershell
# Task Scheduler script
$scriptPath = "C:\Scripts\Get-SecurityEventsByIP.ps1"
$outputPath = "C:\Reports\daily_$(Get-Date -Format 'yyyy-MM-dd').html"

# Run daily analysis
& $scriptPath -LastHours 24 -OutputPath $outputPath

# Alert on suspicious activity
if ((Get-Item $outputPath).Length -gt 1MB) {
    # Large number of events - potential incident
    Send-Alert "High security event volume detected"
}
```

### Windows Task Scheduler Setup

1. Create batch file: `security_scan.bat`
2. Schedule daily execution (e.g., 2 AM)
3. Capture output to central repository
4. Email reports to security team

### Alert on Suspicious Activity

```powershell
# Monitor for brute force attempts
.\Get-SecurityEventsByIP.ps1 -Category Authentication -LastHours 1 | 
Where-Object { $_.FailureCount -gt 10 } |
ForEach-Object { Send-MailMessage -To "Security@company.com" -Subject "Brute Force Detected: $_" }
```

---

## Compliance & Audit

### Maintain Audit Trail

Document all security analysis activities for compliance requirements.

```powershell
# Log all script execution
Start-Transcript -Path "C:\Logs\SecurityEventsByIP_$(Get-Date -Format 'yyyy-MM-dd-HHmmss').txt"

.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.csv"

Stop-Transcript
```

### Compliance Requirements

- **PCI-DSS**: Maintain security logs for 1 year
- **HIPAA**: Archive access logs per retention policy
- **SOX**: Document IT general controls
- **GDPR**: Anonymize personal data in reports

### Document Access

Track who accessed what and when:
```powershell
# Before running analysis
Add-Content -Path "C:\Logs\security_analysis.log" -Value "$(Get-Date): Analysis by $([System.Security.Principal.WindowsIdentity]::GetCurrent().Name)"

# Run analysis
.\Get-SecurityEventsByIP.ps1 ...
```

### Quick Reference: Best Practices Summary

| Category | Best Practice | Frequency |
|----------|---------------|----------|
| Data Management | Archive historical data | Monthly |
| Security | Restrict file access | Every analysis |
| Performance | Use time filters | Always |
| Reporting | Generate HTML reports | Daily |
| Automation | Schedule daily scans | Daily |
| Compliance | Maintain audit logs | Continuous |

---

## Security Event Analysis Workflow

### Incident Investigation Workflow

1. **Identify Suspicious IP**
   ```powershell
   .\Get-SecurityEventsByIP.ps1 -IpAddress "203.0.113.42"
   ```

2. **Analyze Last 24 Hours**
   ```powershell
   .\Get-SecurityEventsByIP.ps1 -IpAddress "203.0.113.42" -LastHours 24 -OutputPath "incident.csv"
   ```

3. **Generate Report**
   ```powershell
   .\Get-SecurityEventsByIP.ps1 -IpAddress "203.0.113.42" -OutputPath "report.html" -LastDays 7
   ```

4. **Document Findings**
   - Copy report to centralized archive
   - Notify security team
   - Open ticket if needed

---

**Author**: Mikhail Deynekin  
**Version**: 1.0  
**Last Updated**: December 2024