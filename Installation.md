# Installation Guide

## System Requirements

### Operating Systems
- **Windows 10** 21H2 or later
- **Windows 11** (all versions)
- **Windows Server 2012 R2** or later
  - Server 2012 R2
  - Server 2016
  - Server 2019
  - Server 2022

### Software Prerequisites
- **PowerShell 5.1** or later (minimum)
  - Recommended: PowerShell 7.0+
  - Windows 10/11 comes with PowerShell 5.1 pre-installed
  - Server versions may require PowerShell update
- **.NET Framework 4.5+** (usually pre-installed)

### Permissions
- **Administrator privileges** required to:
  - Execute the script
  - Access Security event log
  - Read event properties
- Run PowerShell as Administrator

### Event Log Configuration
- Security event log must be enabled
- Event log size: minimum 512 MB (recommended 2 GB+)
- Log retention: minimum 7 days (recommended 30+ days)

---

## Installation Methods

### Method 1: Direct Download from GitHub

This is the fastest and most straightforward method.

**Step 1: Download the Script**
```powershell
# Using Invoke-WebRequest (PowerShell 3.0+)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/paulmann/Get-Windows-Security-Events-By-IP/main/Get-SecurityEventsByIP.ps1" `
  -OutFile "$env:USERPROFILE\Downloads\Get-SecurityEventsByIP.ps1" `
  -UseBasicParsing

# Or using curl (Windows 10/11 and Server 2019+)
curl -o "$env:USERPROFILE\Downloads\Get-SecurityEventsByIP.ps1" `
  "https://raw.githubusercontent.com/paulmann/Get-Windows-Security-Events-By-IP/main/Get-SecurityEventsByIP.ps1"
```

**Step 2: Verify the Download**
```powershell
# Check file properties
Get-Item "$env:USERPROFILE\Downloads\Get-SecurityEventsByIP.ps1" | Select-Object FullName, Length

# Verify it's readable
Get-Content "$env:USERPROFILE\Downloads\Get-SecurityEventsByIP.ps1" -TotalCount 5
```

**Step 3: Run the Script**
```powershell
# Navigate to script location
cd "$env:USERPROFILE\Downloads"

# Run for help
.\Get-SecurityEventsByIP.ps1 -Help

# Run with example
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

### Method 2: Self-Update Feature

Once installed, you can automatically update to the latest version.

```powershell
# Update to latest version
.\Get-SecurityEventsByIP.ps1 -Update

# Check current version
.\Get-SecurityEventsByIP.ps1 -Version
```

---

## Post-Installation Setup

### Enable Execution Policy (if needed)

If you get "cannot be loaded because running scripts is disabled" error:

```powershell
# Check current policy
Get-ExecutionPolicy

# Set policy for current user
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# Or set for process only (temporary)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

### Verify Installation

```powershell
# Test script execution
.\Get-SecurityEventsByIP.ps1 -Help

# Should display help information
```

### Common Issues & Solutions

**Issue**: "Access Denied" when running script
- **Solution**: Run PowerShell as Administrator

**Issue**: "File not found" error
- **Solution**: Ensure script is in current directory or provide full path

**Issue**: Script takes too long to execute
- **Solution**: Event log is large; use `-LastHours 24` to limit search

---

## Next Steps

1. Review [[Parameters Reference]] for available options
2. Check [[Usage Examples]] for common scenarios
3. Explore [[Output Formats]] for report generation