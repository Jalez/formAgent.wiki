# Browser Setup

[[Home]] > Installation > Browser Setup

## Chrome
- No additional setup; ChromeDriver installs automatically
- For extension mode: enable Developer Mode in `chrome://extensions` and "Load unpacked" the extension directory

## Firefox
- Standard mode: GeckoDriver installs automatically
- Extension mode:
  - Disable signature verification: `python disable_firefox_signing.py`
  - Install extension: `python src/browsers/firefox_extension_installer.py`

## Safari (macOS)
- Enable Develop menu & Allow Remote Automation in Safari Preferences
- Enable WebDriver: `safaridriver --enable`

---
Refer to [Troubleshooting] for setup and environment issues.