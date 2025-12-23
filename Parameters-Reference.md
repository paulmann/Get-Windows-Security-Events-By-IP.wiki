# Complete Parameters Reference

## Parameter Index

All parameters are optional. When no parameters are specified, script displays help information.

---

## Core Parameters

### -IpAddress

**Type**: String  
**Default**: None  
**Required**: No

Specifies one or more IP addresses to analyze. Supports multiple formats:

**Single IP Address**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

**Multiple IP Addresses (comma-separated)**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100,192.168.1.101,192.168.1.102"
```

**CIDR Range**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.0/24"
```

**Wildcard Pattern**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.*"
```

### -OutputPath

**Type**: String
**Default**: None (console output)
**Required**: No

Specifies output file and auto-detects format from extension:

```powershell
# Text output
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "results.txt"

# CSV format
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "results.csv"

# JSON format
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "results.json"

# HTML report
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.html"
```

### -LastHours

**Type**: Int32
**Default**: None (all events)
**Required**: No

Searches security events from last N hours.

```powershell
# Last 24 hours
.\Get-SecurityEventsByIP.ps1 -LastHours 24

# Last 7 days (168 hours)
.\Get-SecurityEventsByIP.ps1 -LastHours 168
```

### -LastDays

**Type**: Int32
**Default**: None (all events)
**Required**: No

Searches security events from last N days.

```powershell
# Last 7 days
.\Get-SecurityEventsByIP.ps1 -LastDays 7

# Last 30 days
.\Get-SecurityEventsByIP.ps1 -LastDays 30
```

### -Category

**Type**: String
**Default**: AllEvents
**Required**: No
**Valid Values**: RDP, FileShare, Authentication, AllEvents

Filters events by authentication type.

```powershell
# Remote Desktop events only
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Category RDP

# File share access
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Category FileShare
```

### -ShowColumns

**Type**: String Array
**Default**: All columns
**Required**: No

Customizes displayed columns (comma-separated).

```powershell
# Show specific columns only
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" `
  -ShowColumns TimeCreated,Account,SourceIP,Result
```

## Utility Parameters

### -Help

**Type**: Switch
**Default**: False
**Required**: No

Displays comprehensive help.

```powershell
.\Get-SecurityEventsByIP.ps1 -Help
```

### -Version

**Type**: Switch
**Default**: False
**Required**: No

Shows current script version.

```powershell
.\Get-SecurityEventsByIP.ps1 -Version
```

### -Update

**Type**: Switch
**Default**: False
**Required**: No

Automatic update from GitHub.

```powershell
.\Get-SecurityEventsByIP.ps1 -Update
```

---

## Parameter Combinations

See [[Usage Examples]] for real-world scenarios.