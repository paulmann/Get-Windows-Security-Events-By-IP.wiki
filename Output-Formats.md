# Output Formats

## Supported Export Formats

All available output formats for security event analysis reports.

## Format Comparison

| Format | Extension | Human Readable | Excel | API | Database |
|--------|-----------|---|---|---|---|
| Text | .txt | Yes | No | No | No |
| CSV | .csv | Yes | Yes | No | Import |
| JSON | .json | Yes | No | Yes | No |
| HTML | .html | Yes | No | No | No |
| Markdown | .md | Yes | No | No | No |
| MySQL | .sql | No | No | No | Yes |

## Text Format (.txt)

Simple, human-readable plain text output.

**Usage:**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.txt"
```

**Best for:** Logs, archives, rapid analysis

## CSV Format (.csv)

Spreadsheet-optimized format for data analysis.

**Usage:**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.csv"
```

**Best for:** Excel analysis, SIEM integration, data filtering

## JSON Format (.json)

Machine-readable format for API integration and automation.

**Usage:**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.json"
```

**Best for:** REST APIs, automation, cloud platforms

## HTML Format (.html)

Web-based interactive reports with visual formatting.

**Usage:**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.html"
```

**Best for:** Executive reports, dashboards, interactive analysis

## Markdown Format (.md)

GitHub-friendly documentation format.

**Usage:**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.md"
```

**Best for:** GitHub documentation, version control, README files

## MySQL Format (.sql)

Direct SQL format for database import and storage.

**Usage:**
```powershell
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "report.sql"
```

**Best for:** Database archival, long-term storage, SQL queries

## Format Selection Guide

- **Quick investigation** -> Use TXT
- **Data analysis** -> Use CSV
- **API integration** -> Use JSON  
- **Executive report** -> Use HTML
- **GitHub docs** -> Use Markdown
- **Database storage** -> Use MySQL

See [[Parameters Reference]] for detailed usage.