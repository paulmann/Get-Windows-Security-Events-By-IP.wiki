# Real-World Usage Examples

Practical examples for common security investigation scenarios.

## Basic Scenarios

### Investigate Failed Login Attempts

**Scenario**: User reports suspicious login attempts from external IP

```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "203.0.113.42"
```

Output: All security events from this IP address

### Generate Daily Report

**Scenario**: Daily security audit

```powershell
.\Get-SecurityEventsByIP.ps1 -LastHours 24 -OutputPath "daily_report.html"
```

Output: HTML report with last 24 hours of events

### RDP Activity Analysis

**Scenario**: Review RDP authentication attempts

```powershell
.\Get-SecurityEventsByIP.ps1 -Category RDP -LastDays 7 -OutputPath "rdp_analysis.csv"
```

Output: CSV file for Excel analysis, last 7 days of RDP events

## Advanced Scenarios

### Subnet-wide Investigation

**Scenario**: Analyze all traffic from network segment

```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.0/24" -OutputPath "subnet_report.json"
```

Output: JSON data for API processing

### Brute Force Detection

**Scenario**: Identify password attack attempts

```powershell
.\Get-SecurityEventsByIP.ps1 -Category Authentication -LastDays 1 -OutputPath "brute_force.txt"
```

Output: Text log of all failed authentication attempts

### File Share Access Audit

**Scenario**: Monitor unauthorized file access

```powershell
.\Get-SecurityEventsByIP.ps1 -Category FileShare -LastDays 30 -OutputPath "file_share_audit.csv"
```

Output: CSV spreadsheet of file share access

## Compliance Scenarios

### PCI-DSS Report

**Scenario**: Generate compliance documentation

```powershell
.\Get-SecurityEventsByIP.ps1 -LastDays 90 -OutputPath "pci_compliance.html"
```

Output: Professional HTML report for auditors

### Database Archival

**Scenario**: Long-term storage in database

```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "10.0.0.0/8" -OutputPath "security_events.sql"
```

Output: SQL script for database import

## Pro Tips

1. **Use time filters for speed**: Always include -LastHours or -LastDays
2. **Auto-format detection**: File extension determines output format
3. **CIDR ranges**: Analyze entire subnets with one command
4. **Custom columns**: Show only data you need with -ShowColumns

For parameter details, see [[Parameters Reference]].