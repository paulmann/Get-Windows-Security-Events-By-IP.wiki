# Integration

**Enterprise Integration and Automation Guide**

This page covers integration scenarios with enterprise systems, SIEM platforms, and automation frameworks.

---

## Table of Contents

- [SIEM Integration](#siem-integration)
- [PowerShell Automation](#powershell-automation)
- [Scheduled Tasks](#scheduled-tasks)
- [Third-Party Tools](#third-party-tools)
- [API Integration](#api-integration)
- [Enterprise Deployment](#enterprise-deployment)

---

## SIEM Integration

### Splunk Integration

**Export to Splunk HTTP Event Collector (HEC)**

```powershell
# Configuration
$splunkHEC = @{
    Token = "your-hec-token"
    URI = "https://splunk.yourdomain.com:8088"
    Index = "windows_security"
    Source = "windows_events"
    SourceType = "_json"
}

# Export failed authentications to JSON for Splunk ingestion
.\Get-SecurityEventsByIP.ps1 `
    -IpAddress "192.168.1.100" `
    -OutputPath "splunk_events.json" `
    -Category Authentication
```

### Elasticsearch/ELK Stack

**Export to ELK Stack**

```powershell
# Export to JSON format compatible with Elasticsearch
.\Get-SecurityEventsByIP.ps1 `
    -IpAddress "10.0.0.0/24" `
    -OutputPath "elk_events.json" `
    -Category RDP
```

### Sentinel Integration

**Microsoft Sentinel Integration**

```powershell
# Export data for Azure Sentinel ingestion
.\Get-SecurityEventsByIP.ps1 `
    -OutputPath "sentinel_data.csv" `
    -LastDays 30 `
    -Category AllEvents
```

---

## PowerShell Automation

### Scheduled Daily Reports

```powershell
# Daily failed authentication report
$scriptPath = "C:\Scripts\Get-SecurityEventsByIP.ps1"
$reportPath = "C:\Reports\DailySecurityReport_$(Get-Date -Format 'yyyyMMdd').html"

& $scriptPath `
    -LastHours 24 `
    -Category Authentication `
    -OutputPath $reportPath
```

### Real-Time Monitoring Script

```powershell
# Monitor for suspicious activity every 5 minutes
$monitoringScript = {
    # Get events from last 5 minutes
    $events = & 'C:\Scripts\Get-SecurityEventsByIP.ps1' -LastHours 0.083
    
    # Count failed attempts per IP
    $ips = $events | Group-Object -Property SourceIP | Where-Object {$_.Count -gt 10}
    
    if ($ips) {
        Write-EventLog -LogName Application -Source "SecurityMonitor" `
            -EventId 1000 -EntryType Warning `
            -Message "Suspicious activity detected from IPs: $($ips.Name -join ', ')"
    }
}
```

---

## Scheduled Tasks

### Create Scheduled Task for Daily Reports

```powershell
# Define task action
$taskAction = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument "-NoProfile -File C:\Scripts\DailySecurityReport.ps1"

# Define trigger (daily at 2 AM)
$taskTrigger = New-ScheduledTaskTrigger `
    -Daily -At 2:00AM

# Create scheduled task
Register-ScheduledTask `
    -TaskName "DailySecurityEventReport" `
    -Action $taskAction `
    -Trigger $taskTrigger `
    -RunLevel Highest `
    -User "SYSTEM"
```

---

## Third-Party Tools

### Integration with Other Security Tools

**ArcSight Integration**

```powershell
# Export in CEF (Common Event Format) for ArcSight
.\Get-SecurityEventsByIP.ps1 `
    -OutputPath "arcsight_events.cef" `
    -Category RDP
```

**Rapid7 InsightIDR**

```powershell
# Export data for Rapid7 integration
.\Get-SecurityEventsByIP.ps1 `
    -OutputPath "rapid7_data.json" `
    -LastDays 7
```

---

## API Integration

### RESTful API Integration

```powershell
# Push events to custom REST API
$apiEndpoint = "https://api.yourdomain.com/security-events"
$apiKey = "your-api-key"

$headers = @{
    "Authorization" = "Bearer $apiKey"
    "Content-Type" = "application/json"
}

$events = & '.\Get-SecurityEventsByIP.ps1' | ConvertTo-Json
Invoke-RestMethod -Uri $apiEndpoint -Method POST -Headers $headers -Body $events
```

### Webhook Integration

```powershell
# Send alerts to Slack/Teams via webhook
$webhookUrl = "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

$events = & '.\Get-SecurityEventsByIP.ps1' -LastHours 1

if ($events) {
    $slackMessage = @{
        text = "Security Alert: Multiple failed authentication attempts detected"
        attachments = @(
            @{
                color = "danger"
                fields = @(
                    @{title = "Count"; value = $events.Count; short = $true}
                    @{title = "Time Range"; value = "Last Hour"; short = $true}
                )
            }
        )
    }
    
    Invoke-WebRequest -Uri $webhookUrl `
        -Method POST `
        -Body ($slackMessage | ConvertTo-Json) `
        -ContentType "application/json"
}
```

---

## Enterprise Deployment

### Centralized Distribution

**Deploy via Group Policy**

```
# SYSVOL path: \domain.com\sysvol\domain.com\Policies\Scripts
C:\Windows\System32\config\systemprofile\Documents\Get-SecurityEventsByIP.ps1
```

### Monitoring at Scale

```powershell
# Monitor multiple servers in domain
$servers = Get-ADComputer -Filter 'OperatingSystem -like "*Server*"'

foreach ($server in $servers) {
    $reportPath = "\\fileshare\Reports\$($server.Name)_SecurityEvents.html"
    
    Invoke-Command -ComputerName $server.DNSHostName -ScriptBlock {
        param($scriptPath, $outputPath)
        & $scriptPath -LastDays 1 -OutputPath $outputPath
    } -ArgumentList "C:\Scripts\Get-SecurityEventsByIP.ps1", $reportPath
}
```

---

## Best Practices

1. **Sensitive Data Handling**
   - Always encrypt exported files containing event logs
   - Use secure channels for data transmission
   - Implement access controls on report files

2. **Performance Optimization**
   - Schedule reports during off-peak hours
   - Use incremental exports for large datasets
   - Implement data retention policies

3. **Monitoring and Alerting**
   - Set up alerts for script execution failures
   - Monitor integration endpoints for availability
   - Track performance metrics

4. **Compliance and Auditing**
   - Maintain logs of all integration activities
   - Document integration configurations
   - Regular security audits of integrated systems

---

**Author**: Mikhail Deynekin  
**Last Updated**: December 2024