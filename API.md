# API Reference

FormAgent exposes the following APIs:

## Core API
- **BrowserAutoFiller** (base class): initialize, start, stop, scan, and fill forms
- **DataGenerator**: register and invoke type-specific data generators
- **FormAnalyzer**: inspect form structure and extract metadata

## Browser Integrations
- **ChromeAutoFiller**: Chrome-specific implementation
- **FirefoxAutoFiller**: Firefox standalone implementation
- **SafariAutoFiller**: Safari-specific implementation

## Extension API
- Methods and scripts to create, install, and communicate with the Firefox extension (content/background scripts)

## Configuration API
- `configure(options: dict)`: set runtime and browser options
- `register_generator(name: str, func: callable)`: add custom data generators
- `set_rules(rules: dict)`: define field validation and dependencies

## Event System
- `on_event(event_name: str, handler: callable)`: subscribe to lifecycle events (e.g., `formFilled`)

For complete method signatures and examples, see the detailed API pages in this wiki.