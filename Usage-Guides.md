# Usage Guides

Comprehensive guide for using RedCortex in penetration testing operations.

## Basic Scanning

### Quick Start
```bash
python main.py --target https://example.com --scan-type basic
```

### Scan Options

#### Target Specification
- `--target URL` - Single target URL
- `--target-list FILE` - File containing multiple targets
- `--scope DOMAIN` - Restrict scanning to specific domain

#### Scan Types
- `basic` - Quick reconnaissance scan
- `full` - Comprehensive vulnerability assessment
- `stealth` - Low-profile scanning with randomized delays
- `aggressive` - Maximum speed and coverage

#### Module Selection
```bash
python main.py --target URL --modules sqli,xss,lfi
```

Available modules:
- `sqli` - SQL injection detection
- `xss` - Cross-site scripting
- `lfi` - Local file inclusion
- `ssrf` - Server-side request forgery
- `idor` - Insecure direct object references
- `directory` - Directory enumeration
- `parameter` - Parameter fuzzing

## Advanced Features

### Exploit Chaining
Enable automatic escalation from vulnerability discovery to exploitation:
```bash
python main.py --target URL --chain-exploits --max-depth 3
```

### Custom Wordlists
```bash
python main.py --target URL --wordlist /path/to/wordlist.txt
```

### Authentication
Provide credentials for authenticated scanning:
```bash
python main.py --target URL --auth-user admin --auth-pass password
```

### Rate Limiting
```bash
python main.py --target URL --rate-limit 10 --delay 2
```
- `--rate-limit N` - Maximum requests per second
- `--delay N` - Delay between requests (seconds)

## Reporting

### Real-time Dashboard
Access the web dashboard at `http://localhost:5000` during scan execution.

### Export Formats

#### JSON Output
```bash
python main.py --target URL --output report.json
```

#### CSV Export
```bash
python main.py --target URL --output report.csv --format csv
```

#### HTML Report
```bash
python main.py --target URL --output report.html --format html
```

### Telegram Notifications
Configure Telegram alerts in `config.yaml`:
```yaml
telegram:
  enabled: true
  bot_token: YOUR_BOT_TOKEN
  chat_id: YOUR_CHAT_ID
  alert_level: high  # low, medium, high, critical
```

## Example Workflows

### Standard Web Application Assessment
```bash
python main.py \
  --target https://example.com \
  --scan-type full \
  --modules sqli,xss,lfi,ssrf,idor \
  --output report.json \
  --rate-limit 10
```

### Stealth Reconnaissance
```bash
python main.py \
  --target https://example.com \
  --scan-type stealth \
  --modules directory,parameter \
  --delay 5 \
  --user-agent "Mozilla/5.0" \
  --output recon.json
```

### Authenticated Scan with Exploitation
```bash
python main.py \
  --target https://example.com \
  --auth-user testuser \
  --auth-pass testpass \
  --chain-exploits \
  --max-depth 2 \
  --output full-assessment.json
```

## Troubleshooting

### Common Issues

**Connection Timeouts**
- Increase timeout: `--timeout 60`
- Reduce rate limit: `--rate-limit 5`

**False Positives**
- Enable verification: `--verify-findings`
- Use conservative mode: `--scan-type basic`

**Missing Dependencies**
```bash
pip install -r requirements.txt
```

### Debug Mode
Enable verbose logging:
```bash
python main.py --target URL --debug --log-file debug.log
```

## Next Steps
- [Plugin Development](Plugin-Development) - Create custom modules
- [Scan Result Interpretation](Scan-Result-Interpretation) - Understand findings
- [API Documentation](API-Documentation) - Programmatic access