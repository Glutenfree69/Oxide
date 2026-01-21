---
project_name: 'Oxide'
user_name: 'Glutenfree'
date: '2026-01-19'
sections_completed:
  ['technology_stack', 'language_rules', 'framework_rules', 'testing_rules', 'code_quality_rules', 'workflow_rules', 'critical_rules']
status: 'complete'
rule_count: 36
optimized_for_llm: true
existing_patterns_found: 12
---

# Project Context for AI Agents

_This file contains critical rules and patterns that AI agents must follow when implementing code in this project. Focus on unobvious details that agents might otherwise miss._

---

## Technology Stack & Versions

- **Python**: 3.12+
- **Dependency Manager**: Poetry
- **CLI Framework**: Typer (0.12+)
- **UI Library**: Rich
- **AWS SDK**: Boto3
- **Database**: SQLite via SQLModel
- **Linting/Formatting**: Ruff
- **Type Checking**: Mypy (strict mode)
- **Testing**: Pytest + pytest-cov
- **Infrastructure State**: Terraform State v4 (Read-only via S3)

## Critical Implementation Rules

### Language-Specific Rules (Python)

- **File Operations**: MUST use `pathlib.Path` for all file paths. NEVER use string manipulation for paths.
- **Type Safety**: MUST use Python 3.12+ type hints. Enable `mypy` strict mode.
- **Interfaces**: Suffix protocols with `Protocol` (e.g., `StorageProtocol`).
- **Naming Conventions**:
  - Classes: `PascalCase`
  - Functions/Variables: `snake_case`
  - Constants: `SCREAMING_SNAKE_CASE`
- **Output**: NEVER use `print()`. MUST use the centralized `rich` console object (`console.print()`).
- **Pydantic**: Use `pydantic.model_dump_json()` for serialization.

### Framework-Specific Rules (Typer & Rich)

- **CLI Structure**:
  - Commands use `kebab-case` (e.g., `scan-resources`).
  - Options use double dash `--` (e.g., `--profile`).
  - Arguments are `snake_case` in code, uppercase in help.
- **Input Handling**: MUST use `typer.Option` and `typer.Argument` for inputs.
- **Return Values**: CLI commands MUST return `None`.
- **Output Formats**:
  - **Interactive**: Use `rich` Panels and Tables.
  - **JSON**: Print *only* the raw JSON string to stdout when `--json` is active.
- **UI Feedback**:
  - Use `rich.progress` for long operations.
  - Use `rich.spinner` for indeterminate waits.
  - SILENCE all spinners/progress bars if `--json` or `--no-color` is set.

### Testing Rules

- **Organization**:
  - `tests/unit/`: Test `core/` logic in isolation (mock everything).
  - `tests/integration/`: Test `adapters/` (use `moto` for AWS).
  - `tests/e2e/`: Test `cli/` using `TyperRunner`.
- **Mocks**:
  - NEVER make real AWS calls in tests. Use `moto` or mocks.
  - Mock `adapters` when testing `core` services.
- **Coverage**: target high coverage for `core/` logic.
- **Fixtures**: Place shared fixtures (AWS mocks, DB setup) in `tests/conftest.py`.

### Code Quality & Style Rules

- **Clean Architecture Boundaries**:
  - `cli/` interacts ONLY with `core/` (Services).
  - `core/` contains pure business logic, depends on `adapters` interfaces (Protocols).
  - `adapters/` is the ONLY place `boto3` is imported.
  - `db/` encapsulates all SQLModel access.
- **Dependency Injection**: Pass runtime state and adapters via DI, never global state.
- **Database**:
  - Tables: `snake_case`, singular (e.g., `resource`).
  - No raw SQL in Services; use Repositories.
- **Documentation**: Docstrings required for all public modules, classes, and functions.

### Development Workflow Rules

- **Dependencies**: ALWAYS use `poetry add` / `poetry add --group dev`. NEVER use pip directly.
- **Config Management**:
  - `pyproject.toml` for build/tools.
  - `~/.oxide/config.toml` for user runtime config.
- **Initialization**: Project MUST be initialized with `poetry new oxide --src`.
- **Commits**: Follow conventional commits (feat, fix, docs, refactor, test, chore).

### Critical Don't-Miss Rules

- **Zero-Trust**: NEVER leak sensitive data in logs. Hide tracebacks unless `--debug`.
- **AWS Resilience**: `AWSAdapter` MUST implement exponential backoff for throttling.
- **Terraform Parsing**: `TFStateAdapter` MUST handle Terraform State v4 schema robustly (JSON parsing).
- **Local-Only**: NO external backend dependencies allowed for analysis logic.
- **Cross-Platform**: Ensure paths work on Windows/Linux/macOS (use `pathlib`).
- **No Message Queue**: Strictly in-process communication (Observer pattern allowed).

---

## Usage Guidelines

**For AI Agents:**

- Read this file before implementing any code
- Follow ALL rules exactly as documented
- When in doubt, prefer the more restrictive option
- Update this file if new patterns emerge

**For Humans:**

- Keep this file lean and focused on agent needs
- Update when technology stack changes
- Review quarterly for outdated rules
- Remove rules that become obvious over time

Last Updated: 2026-01-19
