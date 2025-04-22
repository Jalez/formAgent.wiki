# API Reference

[[Home]] > API

## Core API

### Browser Module Base Class

```python
class BrowserAutoFiller:
    """Base class for browser automation and form filling."""

    def __init__(self, scan_interval=2, debug=False, fill_hidden=False):
        """
        Initialize browser auto-filler.
        
        Args:
            scan_interval (float): Interval between form scans in seconds
            debug (bool): Enable debug mode with verbose logging
            fill_hidden (bool): Whether to fill hidden form fields
        """
```

[[API-Browser-Module]] - Full browser module documentation

### Data Generation API

```javascript
class DataGenerator {
    /**
     * Generate data for form fields
     * @param {string} fieldType - Type of form field
     * @param {Object} constraints - Field constraints
     * @returns {string} Generated value
     */
    generate(fieldType, constraints = {}) {}
}
```

[[API-Data-Generation]] - Full data generation documentation

### Form Analysis API

```javascript
class FormAnalyzer {
    /**
     * Analyze form structure
     * @param {HTMLFormElement} form - Form to analyze
     * @returns {Object} Form analysis results
     */
    analyzeForm(form) {}
}
```

[[API-Form-Analysis]] - Full form analysis documentation

## Browser-Specific APIs

### Chrome Integration

```python
class ChromeAutoFiller(BrowserAutoFiller):
    """Chrome-specific implementation."""
```

[[API-Chrome]] - Chrome-specific API documentation

### Firefox Integration

```python
class FirefoxAutoFiller(BrowserAutoFiller):
    """Firefox-specific implementation."""
```

[[API-Firefox]] - Firefox-specific API documentation

### Safari Integration

```python
class SafariAutoFiller(BrowserAutoFiller):
    """Safari-specific implementation."""
```

[[API-Safari]] - Safari-specific API documentation

## Extension API

[[API-Extension]] - Full extension API documentation

## Configuration API

[[API-Configuration]] - Configuration system documentation

## Event System

[[API-Events]] - Event system documentation

## Error Handling

[[API-Errors]] - Error handling documentation

## Utility Functions

[[API-Utils]] - Utility functions documentation

## Plugin System

[[API-Plugins]] - Plugin system documentation

## Test Utilities

[[API-Testing]] - Test utilities documentation

## Future APIs

### MCP Integration
[[API-MCP]] - Model Context Protocol integration

### RAG System
[[API-RAG]] - Retrieval-Augmented Generation system

### Local LLM Integration
[[API-LLM]] - Local Language Model integration

## See Also

* [[Examples]] - Code examples using these APIs
* [[Architecture]] - System architecture documentation
* [[Contributing]] - Development guide