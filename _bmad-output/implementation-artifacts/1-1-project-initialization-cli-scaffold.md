# Story 1.1: Project Initialization & CLI Scaffold

Status: ready-for-dev

## Story

As a Developer,
I want a configured project structure with necessary dependencies,
So that I can start building features on a solid foundation.

## Acceptance Criteria

1. **Given** the developer has Poetry installed **When** they run the initialization sequence **Then** a new `oxide` directory structure is created following the Architecture pattern
2. **And** `pyproject.toml` includes Typer, Rich, Boto3, SQLModel
3. **And** the `oxide` command is executable via `poetry run oxide --help`

## Tasks / Subtasks

- [ ] Task 1: Create project using Poetry (AC: #1)
  - [ ] 1.1: Run `poetry new oxide --src` in project root
  - [ ] 1.2: Navigate into oxide directory
- [ ] Task 2: Configure pyproject.toml (AC: #2)
  - [ ] 2.1: Set Python version to `>=3.12,<4.0`
  - [ ] 2.2: Add production dependencies (typer, rich, boto3, sqlmodel)
  - [ ] 2.3: Add dev dependencies (pytest, pytest-cov, ruff, mypy)
  - [ ] 2.4: Configure Ruff settings
  - [ ] 2.5: Configure Mypy strict mode
  - [ ] 2.6: Configure script entry point for `oxide` command
- [ ] Task 3: Create directory structure (AC: #1)
  - [ ] 3.1: Create `src/oxide/cli/` directory with `__init__.py`
  - [ ] 3.2: Create `src/oxide/cli/commands/` directory with `__init__.py`
  - [ ] 3.3: Create `src/oxide/cli/console.py` (shared Rich Console)
  - [ ] 3.4: Create `src/oxide/core/` directory with `__init__.py`
  - [ ] 3.5: Create `src/oxide/adapters/` directory with `__init__.py`
  - [ ] 3.6: Create `src/oxide/db/` directory with `__init__.py`
  - [ ] 3.7: Create `src/oxide/config.py` (placeholder)
  - [ ] 3.8: Create `src/oxide/core/types.py` (placeholder)
- [ ] Task 4: Implement CLI entry point (AC: #3)
  - [ ] 4.1: Create `src/oxide/main.py` with Typer app
  - [ ] 4.2: Implement `--version` callback
  - [ ] 4.3: Implement `--help` with proper description
  - [ ] 4.4: Update `src/oxide/__init__.py` with version info
- [ ] Task 5: Create test structure
  - [ ] 5.1: Create `tests/unit/` directory
  - [ ] 5.2: Create `tests/integration/` directory
  - [ ] 5.3: Create `tests/e2e/` directory
  - [ ] 5.4: Create `tests/conftest.py` (shared fixtures placeholder)
- [ ] Task 6: Verify setup (AC: #3)
  - [ ] 6.1: Run `poetry install`
  - [ ] 6.2: Run `poetry run oxide --help` and verify output
  - [ ] 6.3: Run `poetry run ruff check .` (should pass)
  - [ ] 6.4: Run `poetry run mypy .` (should pass)

## Dev Notes

### Critical Architecture Constraints

**From Architecture Document ([Source: _bmad-output/planning-artifacts/architecture.md]):**

1. **Pattern**: Service-Based Architecture (Clean Architecture variant)
   - Structure: `CLI` -> `Service` -> `Adapter/Repo`
   - `cli/` interacts ONLY with `core/` (Services)
   - `core/` contains pure business logic, depends on `adapters` interfaces (Protocols)
   - `adapters/` is the ONLY place `boto3` is imported
   - `db/` encapsulates all SQLModel access

2. **Source Layout**: `src/oxide/` is the root package (src-layout pattern)

3. **Entry Point**: `src/oxide/main.py` contains the Typer app instance

### Project Structure Notes

**MANDATORY Directory Structure:**
```
oxide/
├── pyproject.toml
├── README.md
├── .gitignore
├── src/
│   └── oxide/
│       ├── __init__.py         # Version info
│       ├── main.py             # CLI Entrypoint (Typer App)
│       ├── config.py           # Configuration loading
│       ├── cli/
│       │   ├── __init__.py
│       │   ├── console.py      # Shared Rich Console instance
│       │   └── commands/
│       │       └── __init__.py
│       ├── core/
│       │   ├── __init__.py
│       │   └── types.py        # Domain models
│       ├── adapters/
│       │   └── __init__.py
│       └── db/
│           └── __init__.py
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── unit/
    ├── integration/
    └── e2e/
```

### Technical Requirements

**Library Versions (Verified 2026-01-21):**
- **Python**: `>=3.12,<4.0`
- **Typer**: `0.21.1` (latest stable)
- **Rich**: `14.2.0` (latest stable)
- **Boto3**: `1.42.31` (latest stable)
- **SQLModel**: `0.0.31` (latest stable)
- **Ruff**: `0.14.13` (dev, latest stable)
- **Mypy**: latest stable (dev)
- **Pytest**: latest stable (dev)
- **Pytest-cov**: latest stable (dev)

**pyproject.toml Configuration:**

```toml
[tool.poetry]
name = "oxide"
version = "0.1.0"
description = "AWS cost optimization CLI with Shadow Cloud detection"
authors = ["Your Name <your.email@example.com>"]
readme = "README.md"
packages = [{include = "oxide", from = "src"}]

[tool.poetry.dependencies]
python = ">=3.12,<4.0"
typer = "^0.21.1"
rich = "^14.2.0"
boto3 = "^1.42.31"
sqlmodel = "^0.0.31"

[tool.poetry.group.dev.dependencies]
pytest = "^8.0"
pytest-cov = "^4.0"
ruff = "^0.14.13"
mypy = "^1.0"
boto3-stubs = {extras = ["essential"], version = "^1.42"}

[tool.poetry.scripts]
oxide = "oxide.main:app"

[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "ANN", "B", "C4", "SIM"]
ignore = ["ANN101", "ANN102"]

[tool.mypy]
python_version = "3.12"
strict = true
warn_return_any = true
warn_unused_configs = true

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

### Console Setup Pattern

**src/oxide/cli/console.py:**
```python
"""Shared Rich Console instance for all CLI output."""
from rich.console import Console

# Global console instance - ALL output MUST go through this
console = Console()

# For error output
err_console = Console(stderr=True)
```

### Main Entry Point Pattern

**src/oxide/main.py:**
```python
"""Oxide CLI - AWS Cost Optimization with Shadow Cloud Detection."""
from typing import Annotated, Optional

import typer

from oxide import __version__
from oxide.cli.console import console

app = typer.Typer(
    name="oxide",
    help="AWS cost optimization CLI with Shadow Cloud detection.",
    add_completion=False,
)


def version_callback(value: bool) -> None:
    """Print version and exit."""
    if value:
        console.print(f"oxide version {__version__}")
        raise typer.Exit()


@app.callback()
def main(
    version: Annotated[
        Optional[bool],
        typer.Option(
            "--version",
            "-v",
            callback=version_callback,
            is_eager=True,
            help="Show version and exit.",
        ),
    ] = None,
) -> None:
    """Oxide - AWS cost optimization CLI with Shadow Cloud detection."""
    pass


if __name__ == "__main__":
    app()
```

**src/oxide/__init__.py:**
```python
"""Oxide - AWS cost optimization CLI with Shadow Cloud detection."""
__version__ = "0.1.0"
```

### Naming Conventions

**CLI Naming ([Source: architecture.md#Naming Patterns]):**
- Commands: `kebab-case` (e.g., `scan`, `list-services`)
- Options: `--kebab-case` (e.g., `--profile`, `--no-color`)
- Arguments: `snake_case` in code, `UPPERCASE` in help

**Code Naming:**
- Classes: `PascalCase` (e.g., `CostAnalyzer`)
- Functions/Variables: `snake_case` (e.g., `calculate_savings`)
- Constants: `SCREAMING_SNAKE_CASE` (e.g., `DEFAULT_REGION`)
- Interfaces: Suffix with `Protocol` (e.g., `StorageProtocol`)

### Critical Rules - DO NOT VIOLATE

1. **NEVER use `print()`** - Use `console.print()` from `oxide.cli.console`
2. **NEVER use string paths** - Use `pathlib.Path` for all file operations
3. **ALWAYS use `typer.Option`/`typer.Argument`** - Never raw argparse
4. **CLI commands return `None`** - Output via console, not return values
5. **Use `poetry add`** - Never pip install directly

### Initialization Commands

```bash
# Step 1: Create project
poetry new oxide --src

# Step 2: Navigate to project
cd oxide

# Step 3: Add production dependencies
poetry add typer rich boto3 sqlmodel

# Step 4: Add dev dependencies
poetry add --group dev pytest pytest-cov ruff mypy boto3-stubs

# Step 5: Create directory structure
mkdir -p src/oxide/cli/commands
mkdir -p src/oxide/core
mkdir -p src/oxide/adapters
mkdir -p src/oxide/db
mkdir -p tests/unit tests/integration tests/e2e

# Step 6: Create required files
touch src/oxide/cli/__init__.py
touch src/oxide/cli/commands/__init__.py
touch src/oxide/cli/console.py
touch src/oxide/core/__init__.py
touch src/oxide/core/types.py
touch src/oxide/adapters/__init__.py
touch src/oxide/db/__init__.py
touch src/oxide/config.py
touch tests/__init__.py
touch tests/conftest.py

# Step 7: Install and verify
poetry install
poetry run oxide --help
```

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Starter Template Evaluation]
- [Source: _bmad-output/planning-artifacts/architecture.md#Complete Project Directory Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#Implementation Patterns & Consistency Rules]
- [Source: _bmad-output/planning-artifacts/project-context.md]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.1]

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
