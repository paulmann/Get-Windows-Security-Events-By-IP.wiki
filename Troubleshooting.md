# Troubleshooting Guide

Common issues and solutions for Get-SecurityEventsByIP.

## Table of Contents
- No Results Returned
- Access Denied Errors
- Script Execution Policy Issues
- Performance Issues
- Output File Issues
- Getting More Help

---

## No Results Returned

### Problem
Script runs but returns empty results or no data.

### Solutions

**1. Verify IP address format**
```powershell
# Single IP format
.\Get-SecurityEventsByIP.ps1 -IpAddress 192.168.1.100

# CIDR format
.\Get-SecurityEventsByIP.ps1 -IpAddress "10.0.0.0/24"

# Wildcard format
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.*"
```

**2. Check if events exist**
```powershell
# See all security events in log
Get-WinEvent -LogName Security | Select-Object -First 10
```

**3. Verify event log is enabled**
```powershell
# Check event log status
Get-EventLog -List
```

**4. Extend time range**
```powershell
# Try looking back further
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastDays 30
```

---

## Access Denied Errors

### Problem
Error: "Access to the security event log is denied"

### Solutions

**1. Run as Administrator**
- Right-click PowerShell → Run as Administrator
- Re-run the script

**2. Check user permissions**
```powershell
# Verify Administrator status
[Security.Principal.WindowsIdentity]::GetCurrent() | Select-Object -ExpandProperty Groups
```

**3. Grant permission (if needed)**
- Add user to Event Log Readers group
- Or run script with service account with appropriate rights

**4. Check remote access permissions** (if accessing remote systems)
```powershell
# Test WMI access to remote computer
Test-WSMan -ComputerName "<remote-hostname>"
```

---

## Script Execution Policy Issues

### Problem
Error: "cannot be loaded because running scripts is disabled"

### Solutions

**1. Bypass for current session**
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

**2. Permanently change policy (requires admin)**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**3. Run script with bypass**
```powershell
PowerShell -ExecutionPolicy Bypass -File "Get-SecurityEventsByIP.ps1" -IpAddress "192.168.1.100"
```

---

## Performance Issues

### Problem
Script runs very slowly or times out.

### Solutions

**1. Reduce time range**
```powershell
# Instead of all events, limit to recent
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastHours 24
```

**2. Target specific logon type** (faster filtering)
```powershell
# RDP attempts only
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Category RDP
```

**3. Clear old event logs** (if possible)
```powershell
# Archive and clear old entries
Wevtutil cl Security
```

**4. Run on local computer**
- Remote queries are slower
- Run script directly on target system if possible

---

## Output File Issues

### Problem
Output file not created or cannot be written.

### Solutions

**1. Verify output path**
```powershell
# Use absolute path
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "C:\Temp\report.html"

# Or relative path with verification
$Path = Join-Path -Path $PSScriptRoot -ChildPath "output.csv"
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath $Path
```

**2. Check folder permissions**
```powershell
# Verify write access
Test-Path -Path "C:\Temp" -PathType Container
```

**3. Create output folder if needed**
```powershell
New-Item -ItemType Directory -Path "C:\Temp\SecurityReports" -Force
```

**4. Check disk space**
```powershell
Get-PSDrive -Name C | Select-Object -Property Name, Used, Free
```

---

## Getting More Help

### Additional Resources
- **GitHub Issues**: https://github.com/paulmann/Get-Windows-Security-Events-By-IP/issues
- **GitHub Discussions**: https://github.com/paulmann/Get-Windows-Security-Events-By-IP/discussions
- **Script Help**: `.\Get-SecurityEventsByIP.ps1 -Help`
- **PowerShell Help**: `Get-Help Get-WinEvent -Full`

### Before Reporting Issues
1. Check this troubleshooting guide first
2. Run script with verbose output: `-Verbose`
3. Provide PowerShell version: `$PSVersionTable`
4. Include error message in full
5. Describe your environment (OS, account type, event log state)

### Debugging Tips
```powershell
# Run with verbose output
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Verbose

# Test individual components
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} | Measure-Object

# Check script syntax
Test-Path "Get-SecurityEventsByIP.ps1"
```

---

**Last Updated**: December 2024  
**Version**: 5.0.2