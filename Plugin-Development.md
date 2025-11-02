# Plugin Development

Learn how to create custom modules and extensions for RedCortex.

## Plugin Architecture

RedCortex uses a modular plugin system that allows you to extend functionality without modifying core code.

### Plugin Structure
```
plugins/
├── __init__.py
├── base_plugin.py
└── custom_scanner/
    ├── __init__.py
    ├── scanner.py
    └── config.yaml
```

## Creating a Basic Plugin

### Step 1: Create Plugin Directory
```bash
mkdir -p plugins/my_scanner
touch plugins/my_scanner/__init__.py
touch plugins/my_scanner/scanner.py
```

### Step 2: Implement Base Class
```python
from plugins.base_plugin import BasePlugin

class MyScanner(BasePlugin):
    """
    Custom vulnerability scanner plugin.
    """
    
    def __init__(self):
        super().__init__()
        self.name = "My Scanner"
        self.version = "1.0.0"
        self.author = "Your Name"
        self.description = "Custom vulnerability scanner"
        
    def initialize(self, config):
        """
        Initialize plugin with configuration.
        """
        self.config = config
        self.enabled = config.get('enabled', True)
        
    def scan(self, target):
        """
        Main scanning logic.
        """
        results = []
        
        # Your scanning logic here
        vulnerability = self.check_vulnerability(target)
        
        if vulnerability:
            results.append({
                'type': 'custom_vuln',
                'severity': 'high',
                'target': target,
                'details': vulnerability
            })
            
        return results
        
    def check_vulnerability(self, target):
        """
        Implement your vulnerability detection logic.
        """
        # Example: Check for specific pattern
        response = self.http_request(target)
        
        if 'vulnerable_pattern' in response.text:
            return {
                'url': target,
                'pattern': 'vulnerable_pattern',
                'evidence': response.text[:200]
            }
        
        return None
```

## Plugin Configuration

Create `config.yaml` for your plugin:

```yaml
name: my_scanner
version: 1.0.0
enabled: true

settings:
  timeout: 30
  max_retries: 3
  rate_limit: 10
  
payloads:
  - "test_payload_1"
  - "test_payload_2"
  
patterns:
  - regex: "error_pattern.*"
    severity: high
  - regex: "info_leak.*"
    severity: medium
```

## Available Helper Methods

### HTTP Requests
```python
self.http_request(url, method='GET', data=None, headers=None)
self.http_post(url, data)
self.http_get(url, params=None)
```

### Logging
```python
self.log_info("Information message")
self.log_warning("Warning message")
self.log_error("Error message")
self.log_debug("Debug message")
```

### Evidence Collection
```python
self.save_evidence(filename, content)
self.save_screenshot(url, filename)
self.save_request_response(request, response)
```

### Reporting
```python
self.report_finding({
    'type': 'vulnerability_type',
    'severity': 'high|medium|low',
    'title': 'Finding Title',
    'description': 'Detailed description',
    'evidence': 'Evidence data',
    'remediation': 'Fix recommendations'
})
```

## Advanced Features

### Exploit Chaining
Implement multi-stage attacks:

```python
def chain_exploit(self, initial_finding):
    """
    Chain exploits based on initial finding.
    """
    stage1 = self.exploit_stage1(initial_finding)
    
    if stage1.success:
        stage2 = self.exploit_stage2(stage1.data)
        
        if stage2.success:
            return self.privilege_escalation(stage2.data)
    
    return None
```

### Async Scanning
```python
import asyncio

class AsyncScanner(BasePlugin):
    async def scan_async(self, targets):
        tasks = [self.scan_target(t) for t in targets]
        results = await asyncio.gather(*tasks)
        return results
```

### Custom Payloads
```python
class PayloadGenerator:
    def generate_sqli_payloads(self):
        return [
            "' OR '1'='1",
            "1' UNION SELECT NULL--",
            "1' AND SLEEP(5)--"
        ]
    
    def generate_xss_payloads(self):
        return [
            "<script>alert(1)</script>",
            "<img src=x onerror=alert(1)>",
            "javascript:alert(1)"
        ]
```

## Testing Your Plugin

### Unit Tests
```python
import unittest
from plugins.my_scanner.scanner import MyScanner

class TestMyScanner(unittest.TestCase):
    def setUp(self):
        self.scanner = MyScanner()
        self.scanner.initialize({'enabled': True})
    
    def test_vulnerability_detection(self):
        result = self.scanner.check_vulnerability('http://test.com')
        self.assertIsNotNone(result)
    
    def test_scan_execution(self):
        results = self.scanner.scan('http://test.com')
        self.assertIsInstance(results, list)
```

### Integration Testing
```bash
python main.py --target http://testsite.com --modules my_scanner --debug
```

## Plugin Registration

Register your plugin in `plugins/__init__.py`:

```python
from .my_scanner.scanner import MyScanner

AVAILABLE_PLUGINS = {
    'my_scanner': MyScanner,
    # ... other plugins
}
```

## Best Practices

### Error Handling
```python
try:
    result = self.scan_target(target)
except Exception as e:
    self.log_error(f"Scan failed: {str(e)}")
    return None
```

### Rate Limiting
```python
import time

def scan_with_rate_limit(self, targets):
    for target in targets:
        self.scan_target(target)
        time.sleep(self.config.get('delay', 1))
```

### Resource Cleanup
```python
def cleanup(self):
    """
    Clean up resources after scanning.
    """
    self.close_connections()
    self.clear_cache()
```

## Example Plugins

See the following reference implementations:
- [SQLi Scanner](SQLi-Scanner-Plugin)
- [XSS Detector](XSS-Detector-Plugin)
- [Directory Bruteforcer](Directory-Plugin)

## API Reference

Full API documentation: [Plugin API Reference](Plugin-API-Reference)

## Community Plugins

Share your plugins in the [Discussions](https://github.com/Jadexzc/RedCortex/discussions) section.