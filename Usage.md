# FormAgent Usage Guide

[[Home]] > Usage

This guide covers the basic and advanced usage of FormAgent.

## Quick Start

### Command Line Interface

```bash
# Run with default browser (Firefox)
python formagent.py

# Run with specific browser
python formagent.py --browser chrome
python formagent.py --browser firefox
python formagent.py --browser safari

# Enable debug mode
python formagent.py --debug

# Set custom scanning interval
python formagent.py --interval 1.5
```

### Shell Script

```bash
# Run with default options
./start_formagent.sh

# Choose browser
./start_formagent.sh --chrome
./start_formagent.sh --firefox
./start_formagent.sh --safari
```

### Make Commands

```bash
# Run with default browser
make run

# Run with specific browser
make run-chrome
make run-firefox
make run-safari
```

## Basic Usage

### Starting FormAgent

```python
from formagent import FormAgent

# Create agent with default settings
agent = FormAgent()

# Create agent with custom settings
agent = FormAgent(
    browser='chrome',
    debug=True,
    scan_interval=1.5,
    fill_hidden=False
)

# Start the agent
agent.start()
```

### Browser Selection

```python
# Firefox
from formagent.browsers import FirefoxAgent
agent = FirefoxAgent()

# Chrome
from formagent.browsers import ChromeAgent
agent = ChromeAgent()

# Safari
from formagent.browsers import SafariAgent
agent = SafariAgent()
```

## Advanced Usage

### Configuration

```python
agent.configure({
    # Browser settings
    'browser_settings': {
        'headless': True,
        'user_profile': '~/custom-profile',
        'extensions': ['form-helper.xpi']
    },
    
    # Form filling settings
    'form_settings': {
        'fill_hidden': False,
        'ignore_readonly': True,
        'submit_forms': False
    },
    
    # Data generation
    'data_generation': {
        'locale': 'en_US',
        'seed': 12345,
        'custom_patterns': {
            'email': r'^test\.[0-9]+@example\.com$'
        }
    }
})
```

### Custom Data Generators

```python
# Register custom generator
agent.register_generator('product_id', lambda: f"PROD-{random.randint(1000, 9999)}")

# Register generator with constraints
def generate_username(min_length=5, max_length=15):
    length = random.randint(min_length, max_length)
    return ''.join(random.choices(string.ascii_lowercase, k=length))

agent.register_generator('username', generate_username)
```

### Form Rules

```python
# Define form filling rules
agent.set_rules({
    # Field type rules
    'field_types': {
        'email': r'.*@.*',
        'phone': r'\+?[\d\s-]{10,}',
        'zip': r'\d{5}'
    },
    
    # Required fields
    'required': ['email', 'name', 'password'],
    
    # Field dependencies
    'dependencies': {
        'shipping_address': {
            'depends_on': 'same_as_billing',
            'condition': lambda v: not v
        }
    }
})
```

## Browser-Specific Features

### Firefox Extension Mode

```python
agent = FirefoxAgent(
    mode='extension',
    profile='dev-edition-default',
    disable_signing=True
)
agent.install_extension()
```

### Chrome Debugging

```python
agent = ChromeAgent(
    debug_port=9222,
    headless=False,
    user_data_dir='~/chrome-debug'
)
```

### Safari Automation

```python
agent = SafariAgent(
    technology_preview=True,
    enable_automation=True
)
```

## Integration Examples

### Test Automation

```python
def test_form_submission():
    agent = FormAgent(test_mode=True)
    agent.navigate_to("http://example.com/form")
    agent.fill_form("#registration-form")
    assert agent.get_form_status() == "submitted"
```

### CI/CD Pipeline

```python
agent = FormAgent(
    ci_mode=True,
    screenshots=True,
    report_dir='./test-results'
)
```

## Common Tasks

### Form Navigation

```python
# Navigate to form
agent.navigate_to("http://example.com/form")

# Switch to frame containing form
agent.switch_to_frame("#form-frame")

# Wait for form to be ready
agent.wait_for_form("#myform", timeout=10)
```

### Form Interaction

```python
# Fill specific form
agent.fill_form("#registration-form")

# Fill multiple forms
agent.fill_forms("form.application")

# Submit form after filling
agent.fill_and_submit("#contact-form")
```

### Data Management

```python
# Use specific data
agent.fill_form("#login-form", {
    'username': 'testuser',
    'password': 'testpass123'
})

# Save form data
agent.save_form_data("#form", "saved_data.json")

# Load saved data
agent.load_form_data("saved_data.json")
```

## Performance Optimization

### Batch Processing

```python
# Process multiple forms efficiently
agent.configure({
    'batch_processing': {
        'enabled': True,
        'size': 10,
        'concurrent': 3
    }
})
```

### Resource Management

```python
# Optimize resource usage
agent.configure({
    'performance': {
        'memory_limit': '1GB',
        'cleanup_interval': 300,
        'cache_forms': True
    }
})
```

## See Also

* [[Examples]] - Code examples
* [[API]] - API documentation
* [[Troubleshooting]] - Common issues
* [[Browser-Setup]] - Browser configuration