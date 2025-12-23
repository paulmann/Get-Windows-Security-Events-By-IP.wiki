# API Reference - Technical Implementation Guide

## Overview

This page provides comprehensive technical documentation for developers integrating Get-SecurityEventsByIP into PowerShell scripts and applications.

---

## Script Structure

### Function: Get-SecurityEventsByIP

**Purpose**: Main function that retrieves and filters Windows Security Events

**Syntax**:
```powershell
Get-SecurityEventsByIP [-IpAddress <string>] [-Category <string>] [-LastHours <int>] [-LastDays <int>] [-OutputPath <string>] [-ShowColumns <string[]>] [-Version] [-Update] [-Help]
```

### Parameters

#### IpAddress (String)
- **Type**: String
- **Position**: Named
- **Required**: False
- **Default**: $null (returns all events)
- **Accepted Formats**:
  - Single IP: "192.168.1.100"
  - CIDR Range: "10.0.0.0/24"
  - Wildcard: "192.168.1.*"

**Example**:
```powershell
Get-SecurityEventsByIP -IpAddress "192.168.1.100"
```

#### Category (String)
- **Type**: String
- **Position**: Named
- **Required**: False
- **Default**: "Authentication"
- **Valid Values**:
  - "RDP" - Remote Desktop Protocol events
  - "FileShare" - Network file share access
  - "Authentication" - All authentication events
  - "AllEvents" - All security events with IP addresses

**Example**:
```powershell
Get-SecurityEventsByIP -Category "RDP"
```

#### LastHours (Int)
- **Type**: Integer
- **Position**: Named
- **Required**: False
- **Default**: $null (all records)
- **Valid Range**: 1-8760 (hours)
- **Description**: Returns events from the last N hours

**Example**:
```powershell
Get-SecurityEventsByIP -LastHours 24
```

#### LastDays (Int)
- **Type**: Integer
- **Position**: Named
- **Required**: False
- **Default**: $null (all records)
- **Valid Range**: 1-365 (days)
- **Description**: Returns events from the last N days

**Example**:
```powershell
Get-SecurityEventsByIP -LastDays 7
```

#### OutputPath (String)
- **Type**: String (file path)
- **Position**: Named
- **Required**: False
- **Default**: Console output only
- **Supported Formats** (auto-detected from extension):
  - `.txt` - Plain text format
  - `.csv` - Comma-separated values
  - `.json` - JavaScript Object Notation
  - `.html` - HTML report with styling
  - `.md` - Markdown format
  - `.sql` - MySQL insert statements

**Example**:
```powershell
Get-SecurityEventsByIP -IpAddress "192.168.1.100" -OutputPath "C:\Reports\report.html"
```

#### ShowColumns (String[])
- **Type**: String array
- **Position**: Named
- **Required**: False
- **Default**: All columns
- **Available Columns**:
  - TimeCreated
  - Account
  - SourceIP
  - SourceHostname
  - LogonType
  - Result
  - ResultStatus
  - EventID
  - ComputerName
  - FailureReason

**Example**:
```powershell
Get-SecurityEventsByIP -ShowColumns TimeCreated,Account,SourceIP,Result
```

#### Version (Switch)
- **Type**: Boolean switch
- **Position**: Named
- **Purpose**: Display script version and exit

**Example**:
```powershell
Get-SecurityEventsByIP -Version
```

#### Update (Switch)
- **Type**: Boolean switch
- **Position**: Named
- **Purpose**: Download and update script from GitHub

**Example**:
```powershell
Get-SecurityEventsByIP -Update
```

#### Help (Switch)
- **Type**: Boolean switch
- **Position**: Named
- **Purpose**: Display interactive help menu

**Example**:
```powershell
Get-SecurityEventsByIP -Help
```

---

## Return Values

### Console Output Object
When no OutputPath is specified, returns PSObject array with properties:

```powershell
[PSCustomObject]@{
    TimeCreated      = [datetime]
    Account          = [string]
    SourceIP         = [string]
    SourceHostname   = [string]
    LogonType        = [int]
    Result           = [string]
    EventID          = [int]
    ComputerName     = [string]
    FailureReason    = [string]
}
```

---

## Error Handling

### Common Errors

#### 1. Access Denied
```
Error: Access denied while reading Security Event Log
Solution: Run PowerShell as Administrator
```

#### 2. No Events Found
```
Warning: No events matching criteria found
Solution: Verify IP address format and date range parameters
```

#### 3. Invalid CIDR Notation
```
Error: Invalid CIDR range format
Solution: Use format: 10.0.0.0/24
```

---

## Performance Considerations

### Event Log Size
- Large event logs (>10 GB) may require significant processing time
- Consider using `-LastDays` or `-LastHours` to limit query scope
- Running on domain-joined computers may increase query time

### Output Performance
- CSV export: ~1000 events/second
- HTML export: ~500 events/second  
- JSON export: ~800 events/second
- MySQL export: ~600 events/second

---

## Integration Examples

### PowerShell Array Processing
```powershell
$events = Get-SecurityEventsByIP -IpAddress "192.168.1.*" -LastDays 7
$events | Where-Object { $_.Result -eq "Failure" } | Measure-Object
```

### Exporting to SIEM
```powershell
Get-SecurityEventsByIP -Category RDP -LastHours 24 -OutputPath "C:\siem\events.json"
```

### Scheduled Automation
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\Get-SecurityEventsByIP.ps1 -IpAddress "0.0.0.0/0" -OutputPath "\\share\logs\$(Get-Date -Format yyyy-MM-dd).csv"
```

---

## Event Log Filtering Logic

### LogonType Values

| LogonType | Type | Description |
|-----------|------|-------------|
| 2 | Interactive | User logged in locally |
| 3 | Network | Network logon (file share, print) |
| 4 | Batch | Batch process |
| 5 | Service | Service logon |
| 7 | Unlock | Screen unlock |
| 8 | NetworkCleartext | Network login with clear password |
| 9 | NewCredentials | Cached credentials |
| 10 | RemoteInteractive | Remote Desktop Protocol (RDP) |
| 11 | CachedInteractive | Cached interactive |

### Event ID Mapping

| Event ID | Event Name | Description |
|----------|------------|-------------|
| 4624 | Successful Logon | Account logged in successfully |
| 4625 | Failed Logon | Failed login attempt |
| 4768 | Kerberos Auth Ticket | TGT request |
| 4769 | Kerberos Service Ticket | Service ticket request |
| 4776 | Domain Controller Auth | DC authentication |

---

## Thread Safety

The script is **not inherently thread-safe**. When calling from multiple runspaces:

```powershell
# NOT RECOMMENDED - May cause race conditions
1..10 | ForEach-Object -Parallel {
    Get-SecurityEventsByIP -IpAddress "192.168.1.$_"
}

# RECOMMENDED - Sequential processing
1..10 | ForEach-Object {
    Get-SecurityEventsByIP -IpAddress "192.168.1.$_" |
        Export-Csv "report_$_.csv" -NoTypeInformation
}
```

---

## Dependencies

- **PowerShell**: 5.1 or higher
- **Windows OS**: Windows 10 / Windows Server 2012 R2+
- **Permissions**: Administrator or Local System
- **Event Log**: Security log must be enabled
- **Optional**: .NET Framework 4.5+ for advanced features

---

## Version History

### v5.0.2 (December 2024)
- Fixed array handling in CIDR processing
- Enhanced error reporting
- Improved performance for large datasets
- Added auto-format detection

### v5.0.1 (November 2024)
- Initial self-update mechanism
- Interactive help system

### v5.0.0 (October 2024)
- Complete rewrite with multiple output formats
- CIDR range support
- Category filtering

---

## Support & Resources

- **GitHub**: https://github.com/paulmann/Get-Windows-Security-Events-By-IP
- **Issues**: https://github.com/paulmann/Get-Windows-Security-Events-By-IP/issues
- **Author**: Mikhail Deynekin
- **Email**: mid1977@gmail.com