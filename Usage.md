# FormAgent Usage Guide

This guide covers basic usage via CLI, script, Makefile, and Python API.

## Command Line Interface

```bash
# Run with default browser (Firefox)
python formagent.py
# Specify browser
python formagent.py --browser chrome --debug --interval 1.5
```

## Shell Script

```bash
./start_formagent.sh     # default options
./start_formagent.sh --chrome --firefox --safari
```

## Makefile

```bash
make run               # default browser
make run-chrome        # Chrome
make run-firefox       # Firefox
make run-safari        # Safari
make test              # run tests
```

## Python API

```python
from formagent import FormAgent
agent = FormAgent(browser='chrome', scan_interval=2.0, fill_hidden=False)
agent.start()
```

### Key Methods
- `configure(options: dict)` – runtime and browser settings
- `register_generator(name, func)` – add custom data
- `fill_form(selector_or_url)` – detect and fill forms
- `start()` / `stop()` – control the agent

For detailed examples and advanced features, see the [Examples] and [API Reference] pages.