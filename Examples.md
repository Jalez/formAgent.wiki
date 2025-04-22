# Usage Examples

[[Home]] > Examples

This page provides practical examples of using FormAgent in various scenarios.

## Quick Start Examples

### Basic Form Filling

```python
from formagent import FormAgent

# Fill a login form
agent = FormAgent()
agent.fill_form("https://example.com/login")
```

[[Examples-Basic]] - More basic examples

## Common Scenarios

### Login Forms

```python
# Configure custom login values
agent.configure({
    'username': 'custom_user',
    'password': 'custom_pass123'
})
```

[[Examples-Login]] - More login form examples

### Registration Forms

```python
# Configure validation patterns
agent.configure({
    'patterns': {
        'username': r'^[a-zA-Z0-9_]{5,20}$',
        'email': r'^[a-zA-Z0-9._%+-]+@example\.com$'
    }
})
```

[[Examples-Registration]] - More registration examples

### Address Forms

```python
# Use realistic address data
agent.configure({
    'data_generators': {
        'street': lambda: fake.street_address(),
        'city': lambda: fake.city(),
        'state': lambda: fake.state()
    }
})
```

[[Examples-Address]] - More address form examples

## Advanced Usage

### Multi-Step Forms

```python
async def handle_multi_step():
    await agent.fill_form("#step1")
    await agent.click("#next-button")
    await agent.fill_form("#step2")
```

[[Examples-Multi-Step]] - Multi-step form examples

### Dynamic Forms

```python
# Handle dynamic content
agent.configure({
    'scan_interval': 0.5,
    'observe_changes': True
})
```

[[Examples-Dynamic]] - Dynamic form examples

### Conditional Fields

```python
agent.configure({
    'field_rules': {
        'shipping_address': {
            'depends_on': 'same_as_billing',
            'condition': lambda v: not v
        }
    }
})
```

[[Examples-Conditional]] - Conditional field examples

## Browser-Specific Examples

### Firefox Extension Mode

```python
from formagent.browsers import FirefoxAgent

agent = FirefoxAgent(mode='extension')
agent.install_extension()
```

[[Examples-Firefox]] - More Firefox examples

### Chrome Headless Mode

```python
from formagent.browsers import ChromeAgent

agent = ChromeAgent(headless=True)
```

[[Examples-Chrome]] - More Chrome examples

### Safari on macOS

```python
from formagent.browsers import SafariAgent

agent = SafariAgent()
agent.enable_automation()
```

[[Examples-Safari]] - More Safari examples

## Complex Scenarios

### E-commerce Checkout

[[Examples-Ecommerce]] - E-commerce examples

### Job Application Forms

[[Examples-Job-Application]] - Job application examples

### Healthcare Forms

[[Examples-Healthcare]] - Healthcare form examples

## Integration Examples

### Test Automation

```python
@pytest.fixture
def form_agent():
    agent = FormAgent(test_mode=True)
    yield agent
    agent.cleanup()
```

[[Examples-Testing]] - Testing integration examples

### CI/CD Pipeline

```python
agent = FormAgent(ci_mode=True)
agent.configure({
    'screenshots': True,
    'artifacts_dir': './test-results'
})
```

[[Examples-CI-CD]] - CI/CD integration examples

### Custom Data Generators

```python
class CustomGenerator(DataGenerator):
    def generate_product_id(self):
        return f"PROD-{self.random_string(6)}"
```

[[Examples-Custom-Generators]] - Custom generator examples

## Error Handling Examples

[[Examples-Error-Handling]] - Error handling examples

## Performance Examples

[[Examples-Performance]] - Performance optimization examples

## See Also

* [[API]] - API documentation
* [[Usage]] - Usage guide
* [[Troubleshooting]] - Common issues and solutions