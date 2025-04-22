# Contributing to FormAgent

[[Home]] > Contributing

Thank you for your interest in contributing to FormAgent! This guide will help you get started.

## Quick Links

- [[Development-Setup]] - Setting up your development environment
- [[Coding-Standards]] - Our coding standards and guidelines
- [[Pull-Request-Process]] - How to submit changes
- [[Testing]] - How to write and run tests

## Getting Started

### Prerequisites

1. Python 3.6+
2. Node.js (for browser extensions)
3. Development browsers:
   - Firefox Developer Edition/Nightly
   - Chrome
   - Safari Technology Preview (macOS)

### Initial Setup

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/formAgent.git
   cd formAgent
   ```
3. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # or `venv\Scripts\activate` on Windows
   ```
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt
   ```

## Development Workflow

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

Follow our [[Coding-Standards]]:
- Python: Follow PEP 8
- JavaScript: Follow ESLint config
- Use type hints
- Document with docstrings/JSDoc

### 3. Write Tests

```python
def test_feature():
    """Test your new feature."""
    agent = FormAgent()
    result = agent.your_feature()
    assert result == expected
```

### 4. Run Tests

```bash
make test
```

### 5. Check Code Style

```bash
make lint
```

### 6. Commit Changes

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git commit -m "feat: add new feature"
```

### 7. Create Pull Request

Follow our [[Pull-Request-Process]]

## Project Structure

```
formAgent/
├── src/                 # Source code
│   ├── browsers/       # Browser implementations
│   ├── core/           # Core functionality
│   └── utils/          # Utility functions
├── docs/               # Documentation
├── test/               # Test files
├── examples/           # Example implementations
└── scripts/            # Development scripts
```

## Documentation

### Code Documentation

- Document all public APIs
- Include examples in docstrings
- Update API.md for new features
- Add TypeScript type definitions

### User Documentation

- Update relevant .md files in /docs
- Include examples for new features
- Update troubleshooting guide if needed
- Keep README.md current

## Testing Guidelines

### Unit Tests

- Write tests for new code
- Maintain test coverage > 80%
- Test edge cases
- Mock external dependencies

### Integration Tests

- Test browser interactions
- Verify form detection
- Check data generation
- Test error handling

### Browser Testing

Test across all supported browsers:
- Firefox (normal + Developer Edition)
- Chrome (normal + Canary)
- Safari (normal + Technology Preview)

## Advanced Topics

### Browser Extension Development

1. Setup:
   ```bash
   cd src/browsers/extensions
   npm install
   ```

2. Build:
   ```bash
   npm run build
   ```

3. Test in browsers:
   - Firefox: about:debugging
   - Chrome: chrome://extensions
   - Safari: Develop menu

### Debugging

1. Enable debug logging:
   ```python
   agent = FormAgent(debug=True)
   ```

2. Use browser dev tools:
   - Network requests
   - Console logs
   - DOM inspection

3. Extension debugging:
   - Background script
   - Content script
   - Message monitoring

### Performance Testing

1. Profile code:
   ```bash
   python -m cProfile -o profile.stats formagent.py
   ```

2. Monitor memory:
   ```bash
   python scripts/memory_monitor.py
   ```

3. Resource usage:
   - Task Manager
   - about:performance
   - Activity Monitor

## Release Process

1. Version Update:
   - Update version in setup.py
   - Update CHANGELOG.md
   - Create version commit

2. Testing:
   - Run full test suite
   - Test all browsers
   - Verify documentation

3. Release:
   - Create GitHub release
   - Tag version
   - Upload to PyPI

## Getting Help

- Join our Discord server
- Follow our blog
- Participate in discussions
- Help other contributors

## See Also

* [[Development-Setup]] - Detailed setup instructions
* [[Coding-Standards]] - Code style guide
* [[Testing]] - Testing documentation
* [[API]] - API reference