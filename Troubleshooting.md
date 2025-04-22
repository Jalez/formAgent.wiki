# Troubleshooting Guide

[[Home]] > Troubleshooting

Use this guide to diagnose and fix common issues with FormAgent.

## Quick Diagnosis

```mermaid
graph TD
    A[Issue Start] --> B{Browser Starts?}
    B -->|No| C[Browser Issues]
    B -->|Yes| D{Forms Detected?}
    D -->|No| E[Form Detection Issues]
    D -->|Yes| F{Forms Fill Correctly?}
    F -->|No| G[Form Filling Issues]
    F -->|Yes| H[Success]
```

## Common Issues

### Browser Issues

#### Browser Won't Start

**Symptoms:**
- Error message about WebDriver
- Browser doesn't open
- Permission errors

**Solutions:**

1. Clear WebDriver Cache:
   ```bash
   # On macOS/Linux
   rm -rf ~/.wdm/drivers/
   # On Windows
   rd /s /q "%USERPROFILE%\.wdm\drivers\"
   ```

2. Run FormAgent again to download fresh drivers

3. Check [[Browser-Setup]] guide for your specific browser

#### Port Already in Use

**Symptoms:**
- "Address already in use" error
- Browser fails to start with debugging port

**Solutions:**
1. Check for existing browser instances
2. Try different debugging port:
   ```python
   agent = FormAgent(debug_port=9223)  # Default is 9222
   ```

### Form Detection Issues

#### Forms Not Found

**Symptoms:**
- Browser starts but no forms detected
- "No forms found" in logs

**Solutions:**
1. Enable debug mode:
   ```python
   agent = FormAgent(debug=True)
   ```
2. Check if form is in iframe
3. Try with hidden forms:
   ```python
   agent = FormAgent(fill_hidden=True)
   ```

#### Dynamic Content Issues

**Symptoms:**
- Forms appear but aren't detected
- Inconsistent detection

**Solutions:**
1. Increase scan interval:
   ```python
   agent = FormAgent(scan_interval=0.5)  # Default is 2
   ```
2. Enable mutation observer:
   ```python
   agent.configure({'observe_changes': True})
   ```

### Form Filling Issues

#### Wrong Data Types

**Symptoms:**
- Invalid data in fields
- Form validation errors

**Solutions:**
1. Check field type detection:
   ```python
   agent.configure({
       'field_type_hints': {
           'phone': r'\+?\d{10,}',
           'email': r'.+@.+'
       }
   })
   ```

2. Use custom data generators:
   ```python
   agent.register_generator('phone', lambda: '+1-555-0123')
   ```

#### Required Fields Missing

**Solutions:**
1. Enable required field detection:
   ```python
   agent.configure({'detect_required': True})
   ```
2. Set custom required markers:
   ```python
   agent.configure({
       'required_markers': ['*', 'required']
   })
   ```

## Browser-Specific Issues

### Firefox

#### Extension Issues
1. Run extension debugger:
   ```bash
   python src/browsers/firefox_extension_debug.py
   ```
2. Check [[Browser-Setup#Firefox]] for setup steps

#### Profile Issues
1. Create new profile:
   ```python
   agent = FirefoxAgent(new_profile=True)
   ```
2. Reset existing profile:
   ```bash
   python src/browsers/firefox_extension_installer.py --reset
   ```

### Chrome

#### Extension Mode
1. Verify extension in chrome://extensions
2. Check permissions:
   ```python
   agent = ChromeAgent(permissions=['tabs', 'activeTab'])
   ```

#### WebDriver Issues
1. Update ChromeDriver:
   ```python
   from webdriver_manager.chrome import ChromeDriverManager
   ChromeDriverManager().install()
   ```

### Safari

#### Permission Issues
1. Enable automation:
   ```bash
   sudo safaridriver --enable
   ```
2. Check Develop menu settings

#### WebDriver Connection
1. Verify connection:
   ```python
   agent = SafariAgent(verify_connection=True)
   ```

## Advanced Troubleshooting

### Logging

Enable detailed logging:
```python
agent = FormAgent(
    debug=True,
    log_level='DEBUG',
    log_file='formfiller.log'
)
```

Log files are stored in:
- Browser logs: `logs/browser_*.log`
- Agent logs: `logs/agent_*.log`
- Extension logs: `logs/extension_*.log`

### Performance Issues

1. **Slow Form Filling**
   ```python
   agent.configure({
       'batch_size': 10,
       'concurrent_fills': 3
   })
   ```

2. **High CPU Usage**
   ```python
   agent.configure({
       'throttle': True,
       'scan_interval': 5
   })
   ```

3. **Memory Leaks**
   ```python
   agent.configure({
       'cleanup_interval': 300,
       'max_forms': 100
   })
   ```

### Network Issues

1. Configure proxy:
   ```python
   agent.configure({
       'proxy': {
           'http': 'http://proxy:8080',
           'https': 'https://proxy:8080'
       }
   })
   ```

2. Handle SSL errors:
   ```python
   agent.configure({
       'ignore_ssl': True,
       'cert_path': '/path/to/cert'
   })
   ```

## Recovery Steps

### Complete Reset

1. Uninstall FormAgent:
   ```bash
   pip uninstall formagent
   rm -rf ~/.formagent/
   ```

2. Remove configurations:
   - Delete profiles
   - Remove extensions
   - Clear cached data

3. Fresh installation:
   ```bash
   pip install formagent
   python -m formagent --setup
   ```

### Diagnostic Tools

1. Run diagnostics:
   ```bash
   python -m formagent --diagnostic
   ```

2. Generate report:
   ```bash
   python -m formagent --report
   ```

## Getting Help

1. Check for known issues:
   - Search issues on GitHub
   - Check [[Examples]]
   - Review [[Browser-Setup]]

2. Gather information:
   ```bash
   python -m formagent --info > system_info.txt
   ```

3. Create an issue with:
   - Debug logs
   - System information
   - Steps to reproduce
   - Expected behavior

## See Also

* [[Browser-Setup]] - Browser configuration
* [[Examples]] - Common usage examples
* [[API]] - API documentation