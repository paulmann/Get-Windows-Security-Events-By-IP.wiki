# Contributing Guide

Thank you for your interest in contributing to **Get-SecurityEventsByIP**! We welcome contributions from the community.

---

## Code of Conduct

All contributors are expected to follow our code of conduct, which emphasizes:
- **Respect** - Treat all community members with respect
- **Professionalism** - Maintain a professional and constructive tone
- **Inclusivity** - Welcome contributors of all skill levels and backgrounds

---

## Getting Started

### Prerequisites
Before contributing, ensure you have:
- Windows 10/11 or Windows Server 2012 R2+
- PowerShell 5.1 or later
- Git installed and configured
- Basic knowledge of PowerShell scripting

### Fork and Clone
```
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/YOUR-USERNAME/Get-Windows-Security-Events-By-IP.git
cd Get-Windows-Security-Events-By-IP

# Add upstream remote
git remote add upstream https://github.com/paulmann/Get-Windows-Security-Events-By-IP.git
```

---

## Code Standards

### PowerShell Style Guide
Follow these conventions for consistency:

```powershell
# Function naming: Use Verb-Noun pattern
function Get-SecurityEventsByIP {

# Parameter naming: Use PascalCase
param(
    [Parameter(Mandatory=$true)]
    [string]$IpAddress
)

# Use comments to explain complex logic
# Avoid inline comments unless necessary

# Use proper error handling
try {
    # Code here
} catch {
    Write-Error "Error message: $_"
    exit 1
}
}
```

### Code Quality Requirements
- **No trailing whitespace**
- **Use UTF-8 encoding**
- **Line length**: Aim for 120 characters maximum
- **Indentation**: 4 spaces (not tabs)
- **Comments**: Use `#` for single-line, `<# #>` for multi-line

---

## Making Changes

### Feature Development
1. Create a feature branch from `main`:
   ```
   git checkout -b feature/your-feature-name
   ```

2. Make your changes with meaningful commits:
   ```
   git commit -m "Add feature: brief description"
   ```

3. Push to your fork:
   ```
   git push origin feature/your-feature-name
   ```

### Bug Fixes
Follow the same process but use:
```
git checkout -b bugfix/issue-description
```

### Commit Message Guidelines
- Use imperative mood: "Add feature" not "Added feature"
- Capitalize the first letter
- Do not end with a period
- Keep the first line to 50 characters
- Add detailed description if necessary

**Example:**
```
Add CIDR range support for IP filtering

- Implement CIDR notation parsing
- Add validation for IP ranges
- Update documentation with examples
```

---

## Testing

### Manual Testing
Before submitting, test your changes:

```powershell
# Test basic functionality
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100"

# Test with different output formats
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "test.csv"
.\Get-SecurityEventsByIP.ps1 -IpAddress "192.168.1.100" -OutputPath "test.json"

# Test edge cases
.\Get-SecurityEventsByIP.ps1  # Without IP (should collect all)
.\Get-SecurityEventsByIP.ps1 -LastDays 30  # Historical data
```

### Test Checklist
- [ ] Code runs without errors
- [ ] No new warnings or notices
- [ ] Output formatting is correct
- [ ] File exports work properly
- [ ] Help documentation is accurate
- [ ] Backwards compatibility maintained

---

## Documentation Updates

Whenever you add or modify features, update:
- **README.md** - Feature overview
- **Wiki pages** - Detailed documentation
- **Inline comments** - Code explanations
- **Help text** - PowerShell help documentation

### Adding Help
```powershell
<#
.SYNOPSIS
Brief description of function

.DESCRIPTION
Detailed description of functionality

.PARAMETER IpAddress
Description of parameter

.EXAMPLE
Get-SecurityEventsByIP -IpAddress "192.168.1.100"

.NOTES
Author: Your Name
Version: 1.0
#>
```

---

## Pull Request Process

### Before Submitting
1. Sync with upstream:
   ```
   git fetch upstream
   git rebase upstream/main
   ```

2. Verify all tests pass
3. Update CHANGELOG if applicable
4. Squash commits if needed (interactive rebase)

### PR Template
Use this format for your pull request description:

```markdown
## Description
Brief description of changes

## Related Issues
Closes #issue-number

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement

## Testing Done
Describe testing performed

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-reviewed changes
- [ ] Comments added for clarity
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] No breaking changes
```

---

## Review Process

After submitting a pull request:
1. Automated checks run (if configured)
2. Maintainers review your code
3. Address feedback and make updates
4. Once approved, your PR will be merged

### Review Criteria
- Code quality and style compliance
- Feature completeness
- Documentation accuracy
- No breaking changes
- Performance impact

---

## Reporting Issues

### Bug Reports
Include:
- **PowerShell version**: `$PSVersionTable.PSVersion`
- **Windows version**: OS build information
- **Reproduction steps**: How to reproduce the issue
- **Expected behavior**: What should happen
- **Actual behavior**: What actually happens
- **Screenshots/logs**: Error messages or output

### Feature Requests
Provide:
- **Use case**: Why this feature is needed
- **Proposed solution**: How it should work
- **Alternatives considered**: Other approaches

---

## Questions & Support

- **Discussions**: Use GitHub Discussions for questions
- **Issues**: Report bugs via GitHub Issues
- **Email**: mid1977@gmail.com

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for contributing to Get-SecurityEventsByIP!**