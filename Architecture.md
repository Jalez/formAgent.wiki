# FormAgent Architecture

FormAgent is organized into clear, focused layers to support maintainability, extensibility, and clarity. Below is a high-level overview:

## 1. User Interface Layer
- entry point: `formagent.py` and `start_formagent.sh`
- Handles command-line flags, environment configuration, and logging
- Delegates setup to core components and browser adapters

## 2. Core Library Layer
- Located under `src/core/` (shared across browsers)
- Responsibilities:
  - Central configuration and settings management
  - Form detection and analysis logic
  - Data generation orchestrator (registers and invokes generators)
  - Event handling and mutation observation

## 3. Browser Abstraction Layer
- In `src/browsers/`, each browser has its own implementation:
  - Chrome (`chrome_auto_filler.py`)
  - Firefox standalone (`firefox_auto_filler.py`)
  - Firefox extension mode (`firefox_extension_installer.py` + extension files)
  - Safari (`safari_auto_filler.py`)
- Responsibilities:
  - Launch or attach to browser sessions (Selenium WebDriver or browser extension)
  - Inject or install content scripts and manage extension lifecycle
  - Translate core API calls into browser-specific actions (e.g., locating elements, filling inputs)

## 4. Data Generation Layer
- Provides type-specific random data generators
- Default generators for text, email, password, number, phone, URL, select, checkbox, radio, textarea
- Supports registration of custom generators via public API

## 5. Utility & Support Modules
- Logging utilities, error handling helpers, and file operations
- Test harness under `test/` with `test_formagent.py` and sample HTML
- Scripts folder for browser setup and CI tasks (e.g., `disable_firefox_signing.py`)

## 6. Startup Methods and Hierarchy

FormAgent provides multiple startup methods that form a convenience hierarchy:

```
Makefile → start_formagent.sh → formagent.py → browser-specific implementations
```

### Essential Components

- **Browser-specific implementations** (`src/browsers/[browser]_auto_filler.py`): These files contain the actual browser automation logic and are essential for the plugin to work.
- **Main Python script** (`formagent.py`): The unified interface that routes commands to the appropriate browser implementation.

### Convenience Wrappers

- **Shell script** (`start_formagent.sh`): A bash wrapper around `formagent.py` that provides the same functionality with shell-friendly options.
- **Makefile commands** (`make run-[browser]`): Further simplify common operations by providing predefined shell script invocations.

### Startup Flow

When you run the project using any of these methods, the execution follows this path:

1. **Makefile command** (e.g., `make run-firefox`) calls the shell script with appropriate flags
2. **Shell script** (`start_formagent.sh`) parses arguments and calls `formagent.py`
3. **Main Python script** (`formagent.py`) determines which browser is being used and calls the browser-specific implementation
4. **Browser-specific script** launches or attaches to the browser and injects the form auto-filling code

Each layer adds convenience while delegating to the layer below it, with the browser-specific implementations being the actual workhorses.

---

By organizing FormAgent into these layers, we achieve:
- **Separation of Concerns**: UI, core logic, browser integration, and data generation are decoupled
- **Extensibility**: Adding new browsers or custom data patterns requires minimal changes
- **Testability**: Core logic can be tested independently from browser code
- **Clarity**: Each layer has a focused responsibility and clear boundaries