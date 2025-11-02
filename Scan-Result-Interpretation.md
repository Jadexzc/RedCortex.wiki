# Scan Result Interpretation

Understand and analyze RedCortex scan outputs and findings.

## Output Formats

### JSON Report Structure
```json
{
  "scan_info": {
    "target": "https://example.com",
    "start_time": "2025-11-03T10:00:00Z",
    "end_time": "2025-11-03T11:30:00Z",
    "duration": "1h 30m",
    "modules": ["sqli", "xss", "lfi"]
  },
  "findings": [
    {
      "id": "SQLI-001",
      "type": "SQL Injection",
      "severity": "critical",
      "url": "https://example.com/login.php",
      "parameter": "username",
      "payload": "' OR '1'='1",
      "evidence": "MySQL error in response",
      "confidence": "high"
    }
  ],
  "statistics": {
    "total_requests": 15000,
    "vulnerabilities_found": 12,
    "endpoints_discovered": 450
  }
}
```

## Severity Levels

### Critical
- **Impact**: Immediate exploitation possible, system compromise likely
- **Examples**: SQL injection, RCE, authentication bypass
- **Action**: Immediate remediation required

### High
- **Impact**: Significant security risk, data exposure possible
- **Examples**: XSS, LFI, SSRF
- **Action**: Remediate within 24-48 hours

### Medium
- **Impact**: Moderate risk, requires additional exploitation steps
- **Examples**: Information disclosure, IDOR
- **Action**: Remediate within 1-2 weeks

### Low
- **Impact**: Minimal immediate risk
- **Examples**: Directory listing, verbose errors
- **Action**: Address in next maintenance cycle

## Finding Types

### SQL Injection (SQLi)
```json
{
  "type": "SQL Injection",
  "subtype": "error-based",
  "parameter": "id",
  "payload": "1' AND 1=1--",
  "evidence": {
    "error_message": "You have an error in your SQL syntax",
    "database_type": "MySQL 5.7"
  },
  "exploitation": {
    "possible": true,
    "chain": ["data_extraction", "file_read", "shell_upload"]
  }
}
```

**Indicators**:
- Database error messages in response
- Timing differences (blind SQLi)
- Boolean-based response variations

### Cross-Site Scripting (XSS)
```json
{
  "type": "XSS",
  "subtype": "reflected",
  "parameter": "search",
  "payload": "<script>alert(1)</script>",
  "context": "HTML body",
  "evidence": {
    "reflection_point": "<div>Search: <script>alert(1)</script></div>",
    "encoding": "none"
  }
}
```

**Indicators**:
- User input reflected in HTML without sanitization
- JavaScript execution in browser context
- DOM manipulation possible

### Local File Inclusion (LFI)
```json
{
  "type": "Local File Inclusion",
  "parameter": "file",
  "payload": "../../../../etc/passwd",
  "evidence": {
    "file_content": "root:x:0:0:root:/root:/bin/bash\n...",
    "files_extracted": ["/etc/passwd", "/etc/hosts"]
  },
  "credentials_found": [
    {
      "source": "/var/www/config.php",
      "type": "database",
      "username": "db_user"
    }
  ]
}
```

**Indicators**:
- File contents visible in response
- Directory traversal successful
- Configuration files readable

### Server-Side Request Forgery (SSRF)
```json
{
  "type": "SSRF",
  "parameter": "url",
  "payload": "http://169.254.169.254/latest/meta-data/",
  "evidence": {
    "response": "ami-id\nami-launch-index\n...",
    "internal_access": true,
    "cloud_metadata": "AWS EC2"
  }
}
```

**Indicators**:
- Internal network access via external parameter
- Cloud metadata accessible
- Port scanning via application

## Confidence Levels

### High Confidence
- Multiple verification methods confirm vulnerability
- Direct evidence (error messages, file contents)
- Successful exploitation demonstrated

### Medium Confidence
- Behavioral indicators present
- Pattern matching successful
- Requires manual verification

### Low Confidence
- Potential vulnerability detected
- Anomalous behavior observed
- Further investigation needed

## Evidence Types

### Request/Response Pairs
```python
{
  "request": {
    "method": "POST",
    "url": "https://example.com/api/user",
    "headers": {"Content-Type": "application/json"},
    "body": {"id": "1' OR '1'='1"}
  },
  "response": {
    "status": 200,
    "headers": {"Content-Type": "application/json"},
    "body": {"users": [...]},
    "time": 0.52
  }
}
```

### Screenshots
- Visual proof of XSS execution
- Dashboard evidence
- Error message captures

### Extracted Credentials
```json
{
  "credentials": [
    {
      "source": "config.php",
      "type": "database",
      "username": "admin",
      "password": "P@ssw0rd123",
      "validated": true
    }
  ]
}
```

## Exploit Chains

### Example Chain: SQLi to Shell
```
1. SQL Injection detected (error-based)
   ↓
2. Database enumeration (UNION-based)
   ↓
3. File write capability (INTO OUTFILE)
   ↓
4. Web shell uploaded
   ↓
5. System compromise
```

**JSON Representation**:
```json
{
  "chain_id": "CHAIN-001",
  "stages": [
    {"step": 1, "type": "sqli", "success": true},
    {"step": 2, "type": "db_enum", "success": true},
    {"step": 3, "type": "file_write", "success": true},
    {"step": 4, "type": "shell_upload", "success": true}
  ],
  "final_access": "system_shell"
}
```

## Dashboard Interpretation

### Real-time Metrics
- **Progress Bar**: Current scan completion percentage
- **Requests/Second**: Current scanning rate
- **Findings Counter**: Real-time vulnerability count by severity
- **Active Module**: Currently executing scan module

### Alerts
- 🔴 **Critical**: Immediate attention required
- 🟡 **High**: Priority remediation
- 🔵 **Medium**: Standard review
- ⚪ **Low**: Informational

## False Positive Analysis

### Common False Positives

**SQL Injection**:
- Generic error messages (not SQL-specific)
- Timeout variations (network issues)
- Rate limiting responses

**XSS**:
- Encoded/sanitized reflection
- Content Security Policy blocks execution
- Input length limitations

**Verification Steps**:
1. Manual reproduction
2. Alternative payload testing
3. Context analysis
4. Defense mechanism identification

## Report Filtering

### Command-Line Filtering
```bash
# Filter by severity
jq '.findings[] | select(.severity=="critical")' report.json

# Filter by type
jq '.findings[] | select(.type=="SQL Injection")' report.json

# High confidence only
jq '.findings[] | select(.confidence=="high")' report.json
```

### Dashboard Filters
- Severity level
- Finding type
- Confidence level
- Time range
- Module source

## Remediation Priorities

### Priority Matrix
| Severity | Confidence | Priority |
|----------|------------|----------|
| Critical | High | P0 (Immediate) |
| Critical | Medium | P1 (24h) |
| High | High | P1 (24h) |
| High | Medium | P2 (1 week) |
| Medium | High | P2 (1 week) |
| Medium | Medium | P3 (2 weeks) |
| Low | Any | P4 (Backlog) |

## Compliance Mapping

### OWASP Top 10
- **A01**: Broken Access Control → IDOR findings
- **A02**: Cryptographic Failures → Info disclosure
- **A03**: Injection → SQLi, XSS, LFI
- **A07**: SSRF → SSRF findings

### CWE References
Each finding includes CWE mapping:
```json
{
  "type": "SQL Injection",
  "cwe": "CWE-89",
  "owasp": "A03:2021"
}
```

## Next Steps
- [Remediation Guide](Remediation-Guide)
- [Re-testing Procedures](Retesting-Guide)
- [Report Generation](Report-Generation)