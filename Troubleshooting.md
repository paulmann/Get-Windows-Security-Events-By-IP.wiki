# Troubleshooting Guide

Common issues and solutions for Get-SecurityEventsByIP.

---

## No Results Returned

### Problem
Script runs but returns empty results.

### Solutions

1. **Verify IP address format**
   - Single IP: 192.168.1.100 (no quotes required)
   - CIDR: 192.168.1.0/24
   - Wildcard: 192.168.1.*

2. **Check if events exist**
   ```
   # See all security events in log
   Get-WinEvent -LogName Security | Select-Object -First 10
   ```

3. **Verify event log is enabled**
   ```
   # Check event log status
   Get-EventLog -List
   ```

4. **Extend time range**
   ```
   # Try looking back further
   .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastDays 30
   ```

---

## Access Denied Errors

### Problem
Error: "Access to the security event log is denied."

### Solutions

1. **Run as Administrator**
   - Right-click PowerShell → Run as Administrator
   - Re-run the script

2. **Check user permissions**
   ```
   # Verify Administrator status
   [Security.Principal.WindowsIdentity]::GetCurrent() | Select-Object -ExpandProperty Groups
   ```

3. **Grant permissions (if needed)**
   - Add user to Event Log Readers group
   - Or run script with service account with appropriate rights

---

## Script Execution Policy Issues

### Problem
Error: "cannot be loaded because running scripts is disabled."

### Solutions

1. **Bypass for current session**
   ```
   Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
   .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
   ```

2. **Permanently change policy (requires admin)**
   ```
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

3. **Run script with bypass**
   ```
   powershell -ExecutionPolicy Bypass -File Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"
   ```

---

## Performance Issues

### Problem
Script is running very slowly or consuming excessive memory.

### Solutions

1. **Reduce time range**
   ```
   # Instead of all events
   .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -LastHours 24
   ```

2. **Use specific category**
   ```
   # Only RDP events
   .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -Category RDP
   ```

3. **Export to text (faster)**
   ```
   # Text export is more efficient
   .\Get-SecurityEventsByIP.ps1 -IpAddress "*" -OutputPath "output.txt"
   ```

4. **Limit columns**
   ```
   # Show only essential columns
   .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -ShowColumns TimeCreated,Account,Result
   ```

---

## Output File Issues

### Problem
Cannot write output file.

### Solutions

1. **Check file path permissions**
   - Ensure folder exists and is writable
   - Try with full path: C:\\Users\\YourName\\Documents\\report.csv

2. **Close existing file**
   - If file is open in Excel, close it
   - Windows won't allow overwriting open files

3. **Use different format**
   ```
   # Try different format
   .\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "output.txt"
   ```

---

## Getting More Help

- Run `.\Get-SecurityEventsByIP.ps1 -Help` for built-in help
- Check [[Parameters Reference]] for detailed parameter information
- See [[Usage Examples]] for common scenarios
- Visit GitHub Issues for bug reports: [Issues](https://github.com/paulmann/Get-Windows-Security-Events-By-IP/issues)