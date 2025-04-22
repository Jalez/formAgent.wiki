# Browser Setup Guide

[[Home]] > [[Installation]] > Browser Setup

This guide provides detailed setup instructions for each supported browser.

## Chrome Setup

### Standard Mode
No additional setup required. ChromeDriver will be automatically installed when needed.

### Extension Mode

1. Enable Developer Mode:
   - Open Chrome and go to `chrome://extensions`
   - Toggle "Developer mode" in the top right
   - Click "Load unpacked" and select the extension directory

2. Configure Remote Debugging (optional):
   ```bash
   # Start Chrome with remote debugging enabled
   google-chrome --remote-debugging-port=9222
   ```

## Firefox Setup

### Standard Mode

Firefox WebDriver (GeckoDriver) will be automatically installed when needed.

### Extension Mode

1. Install Firefox Developer Edition or Firefox Nightly (recommended)
   - [Download Firefox Developer Edition](https://www.mozilla.org/firefox/developer/)
   - [Download Firefox Nightly](https://www.mozilla.org/firefox/nightly/)

2. Disable signature verification:
   ```bash
   python disable_firefox_signing.py
   ```

3. Install the extension:
   ```bash
   python src/browsers/firefox_extension_installer.py
   ```

### Troubleshooting Firefox

If you encounter issues, run the Firefox extension debugger:
```bash
python src/browsers/firefox_extension_debug.py
```

## Safari Setup (macOS only)

1. Enable the Develop menu:
   - Open Safari
   - Go to Safari > Preferences > Advanced
   - Check "Show Develop menu in menu bar"

2. Enable Remote Automation:
   - From the Develop menu, select "Allow Remote Automation"

3. Enable the WebDriver:
   ```bash
   safaridriver --enable
   ```

4. For development (optional):
   - Install [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/)
   - Follow steps 1-3 for Safari Technology Preview

## Debugging Browser Setup

### Chrome Debugging

1. Check extension installation:
   ```bash
   python src/browsers/chrome_auto_filler.py --debug
   ```

2. Verify in chrome://extensions
3. Check Chrome version compatibility

### Firefox Debugging

1. Run troubleshooter:
   ```bash
   python src/browsers/firefox_extension_debug.py
   ```

2. Check about:debugging page
3. Verify signature settings

### Safari Debugging

1. Verify WebDriver:
   ```bash
   safaridriver --version
   ```

2. Check permissions:
   ```bash
   sudo safaridriver --enable
   ```

## See Also

* [[Installation]] - Main installation guide
* [[Troubleshooting]] - Common issues and solutions
* [[Examples]] - Browser-specific examples