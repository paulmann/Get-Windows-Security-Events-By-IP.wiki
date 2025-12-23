# Installation Guide

Detailed installation and setup instructions for Get-SecurityEventsByIP.

## Table of Contents
- System Requirements
- Installation Methods
- Quick Setup
- Verification
- Troubleshooting

---

## System Requirements

### Operating Systems
- **Windows 10** (build 2190 or later)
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

- **Administrator Privileges**
  - Required to read security event logs
  - Run PowerShell as Administrator

- **Security Event Log Access**
  - Event log must be enabled and accessible
  - User must be in "Event Log Readers" group (or equivalent permissions)

---

## Installation Methods

### Method 1: Direct Download (Recommended)

**Step 1: Download the script**
```powershell
# Download to current directory
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/paulmann/Get-Windows-Security-Events-By-IP/main/Get-SecurityEventsByIP.ps1" `
  -OutFile "Get-SecurityEventsByIP.ps1"
```

**Step 2: Verify download**
```powershell
# Check if file exists
Test-Path "Get-SecurityEventsByIP.ps1"

# Check file size
Get-Item "Get-SecurityEventsByIP.ps1" | Select-Object Length
```

**Step 3: Check version**
```powershell
.\Get-SecurityEventsByIP.ps1 -Version
```

### Method 2: Clone from GitHub

**Step 1: Install Git** (if not already installed)
```powershell
# On Windows with Chocolatey
choco install git

# Or download from: https://git-scm.com
```

**Step 2: Clone repository**
```powershell
git clone https://github.com/paulmann/Get-Windows-Security-Events-By-IP.git
cd Get-Windows-Security-Events-By-IP
```

**Step 3: Run script**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

### Method 3: Manual Download

1. Open browser and navigate to: https://github.com/paulmann/Get-Windows-Security-Events-By-IP/blob/main/Get-SecurityEventsByIP.ps1
2. Click "Raw" button
3. Right-click and select "Save as"
4. Save as `Get-SecurityEventsByIP.ps1`
5. Place in desired directory

---

## Quick Setup

### Initial Configuration

**Step 1: Open PowerShell as Administrator**
- Right-click PowerShell icon
- Select "Run as Administrator"

**Step 2: Navigate to script directory**
```powershell
cd "C:\Path\To\Script"
```

**Step 3: (Optional) Set Execution Policy**
```powershell
# For current session only
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process

# Or permanently for current user
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

**Step 4: Run script**
```powershell
.\Get-SecurityEventsByIP.ps1 -Help
```

### First Usage Examples

**Example 1: Analyze single IP**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
```

**Example 2: Generate HTML report**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "10.0.0.50" -OutputPath "C:\Reports\IP_10.0.0.50.html"
```

**Example 3: Analyze last 24 hours**
```powershell
.\Get-SecurityEventsByIP.ps1 -LastHours 24 -OutputPath "report_24h.csv"
```

**Example 4: CIDR range analysis**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.0/24" -OutputPath "network_report.html"
```

---

## Verification

### Check Installation

**Verify script integrity**
```powershell
# Check script exists and is readable
Test-Path "Get-SecurityEventsByIP.ps1" -PathType Leaf

# Display file properties
Get-Item "Get-SecurityEventsByIP.ps1" | Format-List Name, Length, LastWriteTime
```

**Test script syntax**
```powershell
# Validate PowerShell syntax
Test-Path "Get-SecurityEventsByIP.ps1"
Get-Command .\Get-SecurityEventsByIP.ps1 -ErrorAction SilentlyContinue
```

**Check version**
```powershell
.\Get-SecurityEventsByIP.ps1 -Version
```

### Test Functionality

**Run basic test**
```powershell
# Test with loopback IP (may return no results, but no errors)
.\Get-SecurityEventsByIP.ps1 -IpAddress "127.0.0.1" -LastHours 1
```

**Verify event log access**
```powershell
# Check security log exists and has events
Get-WinEvent -LogName Security -MaxEvents 1
```

---

## Troubleshooting

### Common Installation Issues

**Issue: "File cannot be loaded because running scripts is disabled"**
```powershell
# Solution: Bypass execution policy
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```

**Issue: "Access to the security event log is denied"**
- Right-click PowerShell → Run as Administrator
- Add user to "Event Log Readers" group

**Issue: "No such file or directory"**
- Verify script is in correct path
- Use absolute path: `C:\Full\Path\Get-SecurityEventsByIP.ps1`

**Issue: Download incomplete or corrupted**
```powershell
# Re-download with verification
Remove-Item "Get-SecurityEventsByIP.ps1" -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/paulmann/Get-Windows-Security-Events-By-IP/main/Get-SecurityEventsByIP.ps1" `
  -OutFile "Get-SecurityEventsByIP.ps1" -UseBasicParsing
```

---

## Auto-Update Feature

### Keep Script Updated

**Check for updates**
```powershell
.\Get-SecurityEventsByIP.ps1 -Version
```

**Update to latest version**
```powershell
.\Get-SecurityEventsByIP.ps1 -Update
```

The script can automatically download and install the latest version from GitHub.

---

## Getting Help

**View built-in help**
```powershell
.\Get-SecurityEventsByIP.ps1 -Help
```

**View detailed parameter help**
```powershell
Get-Help .\Get-SecurityEventsByIP.ps1 -Detailed
```

**View all examples**
```powershell
Get-Help .\Get-SecurityEventsByIP.ps1 -Examples
```

---

**Last Updated**: December 2024  
**Version**: 5.0.2