# Installation Guide

[[Home]] > Installation

This guide provides detailed instructions for installing FormAgent across different operating systems and environments.

## Prerequisites

### System Requirements
- Python 3.6 or higher
- pip (Python package manager)
- One of the supported browsers:
  - Google Chrome
  - Mozilla Firefox
  - Safari (macOS only)
- Git (for cloning the repository)

### Browser-Specific Requirements

#### Chrome
- Chrome browser installed
- ChromeDriver (automatically installed by webdriver-manager)

#### Firefox
- Firefox browser installed
- GeckoDriver (automatically installed by webdriver-manager)
- For extension mode:
  - Firefox Developer Edition or Firefox Nightly (recommended)
  - Or Firefox ESR with signature verification disabled

#### Safari (macOS only)
- Safari browser with WebDriver support enabled
- Safari Technology Preview (optional, recommended for development)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/jalez/formAgent.git
cd formAgent
```

### 2. Create a Virtual Environment (Recommended)

```bash
# On macOS/Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
.\venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Browser-Specific Setup

See [[Browser-Setup]] for detailed browser-specific configuration instructions.

## Verification

To verify your installation:

1. Run the test suite:
   ```bash
   make test
   ```

2. Try the sample form:
   ```bash
   make run
   ```
   This will start FormAgent with the default browser and open a test form.

## Next Steps

- Read the [[Usage]] guide to get started
- Check out some [[Examples]]
- Review the [[Architecture]] if you're interested in the technical details
- See [[Troubleshooting]] if you encounter any issues

## See Also

* [[Browser-Setup]] - Detailed browser configuration
* [[Troubleshooting]] - Common installation issues
* [[Contributing]] - Setting up a development environment