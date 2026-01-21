---
stepsCompleted:
  - 1
  - 2
  - 3
  - 4
  - 5
  - 6
  - 7
  - 8
inputDocuments:
  - path: '_bmad-output/planning-artifacts/prd.md'
    type: prd
    loaded: true
  - path: '_bmad-output/planning-artifacts/ux-design-specification.md'
    type: ux-design
    loaded: true
workflowType: 'architecture'
project_name: 'Oxide'
user_name: 'Glutenfree'
date: '2026-01-19'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**
The system requires a robust CLI framework (Typer) capable of orchestrating complex data gathering operations.
-   **Input Layer:** Needs to handle both AWS API calls (Boto3) and S3 object retrieval/parsing (Terraform states).
-   **Analysis Core:** A dedicated engine to compare "Actual vs Desired" states (Shadow Cloud) and calculate savings (Rightsizing).
-   **Persistence:** Local SQLite database to enable caching and historical trend analysis (FR35, FR36).
-   **Output Layer:** Dual-mode reporting system: Interactive (Rich tables/panels) and Automatable (JSON).

**Non-Functional Requirements:**
-   **Security:** Strict "local-only" constraint dictates no external backend dependencies for analysis.
-   **Reliability:** Robust handling of AWS throttling (Exponential backoff) is an architectural necessity, not just an implementation detail.
-   **Performance:** Parallelization will likely be needed to scan multiple services/regions within the "minutes" timeframe.

**Scale & Complexity:**
-   **Primary domain:** CLI / DevTool
-   **Complexity level:** Medium (High domain logic density, low infrastructure complexity)
-   **Estimated architectural components:** ~5-7 (CLI Interface, AWS Connector, State Parser, Analysis Engine, Cache Manager, Report Generator, Configuration).

### Technical Constraints & Dependencies

-   **Language:** Python 3.12+
-   **CLI Framework:** Typer
-   **UI Library:** Rich
-   **AWS SDK:** Boto3
-   **State Format:** Terraform State v4
-   **Storage:** SQLite

### Cross-Cutting Concerns Identified

1.  **Output Formatting Strategy:** Decoupling logic from presentation to support both `rich` UI and raw JSON seamlessly.
2.  **Error Handling & Rate Limiting:** Global strategy for AWS API resilience.
3.  **Configuration Management:** Unified handling of CLI args, Env vars, and Config files.
4.  **Telemetry/Logging:** Debug logging without leaking sensitive data (Zero-Trust).

## Starter Template Evaluation

### Primary Technology Domain

**CLI / DevTool** (Python 3.12+)

### Starter Options Considered

1.  **Official `typer-cli`**: **Rejected** - Deprecated and archived by the author.
2.  **`cookiecutter-typer`**: **Rejected** - Most community templates are outdated (3+ years old).
3.  **`microsoft/python-package-template`**: **Rejected** - Good general structure but requires significant modification for CLI/Typer specifics and uses `flit` instead of `poetry` which is our preference.
4.  **Custom "Golden Path" Scaffold**: **Selected** - A custom definition ensures we use the latest versions (Typer 0.12+, Python 3.12+) and exactly the stack we want (Poetry, Rich, Ruff) without bloat.

### Selected Starter: Custom Oxide Scaffold

**Rationale for Selection:**
Existing Typer templates are either deprecated or lack the modern tooling we prefer (Ruff, Poetry). A custom scaffold ensures a lean, modern foundation specifically tailored to the "Oxide" CLI requirements (Typer + Rich) from day one.

**Initialization Command:**

```bash
# Initialize with Poetry
poetry new oxide --src
cd oxide

# Add dependencies
poetry add "typer[all]" rich boto3 typer-slim
poetry add --group dev pytest pytest-cov ruff mypy

# Scaffold specific CLI structure (to be implemented)
mkdir -p src/oxide/commands
touch src/oxide/commands/__init__.py
touch src/oxide/main.py
```

**Architectural Decisions Provided by Starter:**

**Language & Runtime:**
-   **Python 3.12+**: Leveraging latest typing features.
-   **Dependency Manager**: `poetry` for deterministic builds and publishing.

**Styling Solution:**
-   **Rich**: For terminal UI (tables, panels, progress bars).

**Build Tooling:**
-   **Ruff**: Unified fast linter and formatter (replaces Black, Isort, Flake8).
-   **Poetry**: Handles packaging and virtual environments.

**Testing Framework:**
-   **Pytest**: Standard industry choice.
-   **Pytest-cov**: For coverage reporting.

**Code Organization:**
-   `src/oxide/`: Source code root (src-layout pattern).
-   `src/oxide/main.py`: Entry point for the application.
-   `src/oxide/commands/`: Module folder for splitting CLI commands (scan, recommend, etc.).

**Development Experience:**
-   **Type Checking**: `mypy` strict mode enabled.
-   **Linting**: `ruff` with strict rules.

**Note:** Project initialization using this command should be the first implementation story.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
-   Application Layering Strategy
-   Data Persistence Technology
-   AWS Authentication Strategy
-   Shadow Cloud Parsing Strategy

**Important Decisions (Shape Architecture):**
-   Configuration Management Pattern
-   Error Handling Strategy

**Deferred Decisions (Post-MVP):**
-   Multi-Account Organization Scanning
-   SaaS Backend Integration

### Core Architecture

**Pattern:** Service-Based Architecture (Clean Architecture variant)
-   **Rationale:** Decouples CLI presentation logic from core business logic (Cost Analysis, Shadow Cloud detection). Allows testing of logic without CLI context and easy switching of interfaces later (e.g., adding a web API).
-   **Structure:** `CLI` -> `Service` -> `Adapter/Repo`
-   **Provided by Starter:** No (Custom implementation required)

### Data Persistence

**Technology:** SQLModel (SQLite)
-   **Version:** Latest stable
-   **Rationale:** Perfect fit for Typer/FastAPI ecosystem. Provides Pydantic-based ORM with type safety, minimizing boilerplate for a local single-user DB.
-   **Affects:** Cache Manager, History Tracking

### Authentication & Security

**Strategy:** Standard Boto3 Credential Chain
-   **Rationale:** Follows AWS best practices. "Zero Config" for users who already use AWS CLI. No handling of long-lived secrets within the app itself.
-   **Constraints:** Must handle `ProfileNotFound` and `NoCredentialsError` gracefully in the UI.

### Shadow Cloud Strategy

**Pattern:** Direct S3 State Parsing
-   **Rationale:** "Zero Friction" - users shouldn't need Terraform installed locally. Direct JSON parsing of `.tfstate` files from S3 is faster and less brittle than shelling out to a binary.
-   **Constraints:** Must implement robust JSON parsing for Terraform State schema v4.

### Decision Impact Analysis

**Implementation Sequence:**
1.  **Scaffold:** Initialize Poetry project with Typer/Rich structure.
2.  **Core:** Implement AWS Adapter (Boto3) and S3 State Parser.
3.  **Persistence:** Set up SQLModel and SQLite migration/init.
4.  **Service:** Implement "Scanner" service integrating AWS Adapter.
5.  **CLI:** Build `scan` command connecting UI to Scanner service.

**Cross-Component Dependencies:**
-   **Scanner Service** depends on **AWS Adapter** and **State Parser**.
-   **CLI** depends on **Scanner Service** and **Persistence Layer** (for history).

## Implementation Patterns & Consistency Rules

### Pattern Categories Defined

**Critical Conflict Points Identified:**
5 areas where AI agents could make different choices: Naming, Structure, CLI I/O, Error Handling, and State Management.

### Naming Patterns

**Database Naming Conventions:**
-   **Tables:** Snake_case, singular (e.g., `resource`, `scan_result`). Rationale: Matches SQLModel class names lowercased.
-   **Columns:** Snake_case (e.g., `resource_id`, `created_at`).
-   **Foreign Keys:** `parent_id` format (e.g., `scan_id`).

**CLI Naming Conventions:**
-   **Commands:** Kebab-case (e.g., `scan`, `recommend`, `list-services`).
-   **Options:** Kebab-case with double dash (e.g., `--profile`, `--no-color`).
-   **Arguments:** Snake_case in code, uppercase in help text (e.g., `account_id` -> `ACCOUNT_ID`).

**Code Naming Conventions:**
-   **Classes:** PascalCase (e.g., `CostAnalyzer`, `AWSAdapter`).
-   **Functions/Variables:** Snake_case (e.g., `calculate_savings`, `aws_client`).
-   **Constants:** SCREAMING_SNAKE_CASE (e.g., `DEFAULT_REGION`, `MAX_RETRIES`).
-   **Interfaces/Protocols:** Suffix with `Protocol` (e.g., `StorageProtocol`).

### Structure Patterns

**Project Organization:**
-   **Source Layout:** `src/oxide/` is the root package.
-   **Tests:** Co-located `tests/` directory at project root, mirroring `src/` structure.
-   **Commands:** `src/oxide/cli/commands/` - one file per major command group.
-   **Services:** `src/oxide/core/` - Business logic isolated from CLI and Infrastructure.

**File Structure Patterns:**
-   **Config:** `~/.oxide/config.toml` (User config) + `pyproject.toml` (Project config).
-   **Migrations:** `src/oxide/db/migrations/` using Alembic (if needed) or raw SQL scripts.

### Format Patterns

**CLI Output Formats:**
-   **Interactive:** Use `rich` Panels and Tables. Always return `None` from command functions.
-   **JSON:** Use `pydantic.model_dump_json()` for serialization. Print *only* the JSON string to stdout when `--json` flag is active.
-   **Dates:** ISO 8601 strings in JSON (`YYYY-MM-DDTHH:MM:SSZ`). Human-readable relative time in Interactive (e.g., "2 hours ago").

### Communication Patterns

**Event System Patterns:**
-   **Internal Events:** Simple synchronous callbacks or Observer pattern for progress updates (e.g., `on_progress(percentage: int, message: str)`).
-   **No Message Queue:** Strictly in-process communication.

**State Management Patterns:**
-   **Runtime State:** Passed via dependency injection (DI) to commands.
-   **Persistent State:** Stored in SQLite via Repositories.

### Process Patterns

**Error Handling Patterns:**
-   **Domain Errors:** Custom exceptions in `src/oxide/core/errors.py`.
-   **UI Handling:** Global exception handler in `main.py`.
    -   *Interactive:* Print nice `rich` error panel. Exit code 1.
    -   *JSON:* Print `{"error": "message", "code": "ERROR_CODE"}`. Exit code 1.
-   **No Tracebacks:** Hide tracebacks unless `--debug` is passed.

**Loading State Patterns:**
-   **Progress Bars:** Use `rich.progress` for all long-running operations.
-   **Spinner:** Use `rich.spinner` for indeterminate waits.
-   **Silence:** Disable all spinners/progress bars if `--json` or `--no-color` is set.

### Enforcement Guidelines

**All AI Agents MUST:**
-   Use `pathlib.Path` for all file operations, never string manipulation.
-   Use `typer.Option` and `typer.Argument` for CLI inputs.
-   Never print directly to `stdout`/`stderr` using `print()`; use `console.print()` from the centralized `rich` console object.

**Pattern Enforcement:**
-   **Linting:** `ruff` configured to enforce naming conventions.
-   **Type Checking:** `mypy` strict mode.

## Project Structure & Boundaries

### Complete Project Directory Structure

```text
oxide/
├── pyproject.toml              # Project dependencies & tool config (Poetry, Ruff, Mypy, Pytest)
├── README.md                   # Documentation entry point
├── .gitignore                  # Git ignore rules
├── src/
│   └── oxide/                  # Application Root
│       ├── __init__.py         # Version info
│       ├── main.py             # CLI Entrypoint (Typer App)
│       ├── config.py           # Configuration loading & validation (Pydantic)
│       ├── cli/                # Interface Layer (UI)
│       │   ├── __init__.py
│       │   ├── console.py      # Shared Rich Console instance
│       │   └── commands/       # CLI Command Modules
│       │       ├── __init__.py
│       │       ├── scan.py     # 'scan' command logic
│       │       ├── recommend.py# 'recommend' command logic
│       │       └── history.py  # 'history' command logic
│       ├── core/               # Business Logic Layer (Pure Python)
│       │   ├── __init__.py
│       │   ├── scanner.py      # Orchestrator for data gathering
│       │   ├── analyzer.py     # Rightsizing & Cost logic
│       │   ├── shadow.py       # Shadow Cloud correlation logic
│       │   └── types.py        # Domain models (Pydantic)
│       ├── adapters/           # Infrastructure Layer (I/O)
│       │   ├── __init__.py
│       │   ├── aws.py          # Boto3 wrapper
│       │   └── tf_state.py     # S3 State Parser
│       └── db/                 # Persistence Layer
│           ├── __init__.py
│           ├── engine.py       # SQLModel engine setup
│           ├── models.py       # SQLModel database tables
│           └── repo.py         # Data access patterns
└── tests/
    ├── __init__.py
    ├── conftest.py             # Shared fixtures (AWS mocks, DB setup)
    ├── unit/
    │   ├── test_analyzer.py
    │   └── test_shadow.py
    ├── integration/
    │   ├── test_db.py
    │   └── test_aws_adapter.py
    └── e2e/
        └── test_cli.py         # TyperRunner tests
```

### Architectural Boundaries

**API Boundaries:**
-   **CLI Boundary:** `src/oxide/cli/` is the only layer that interacts with the user (stdin/stdout). It calls `core/` services but never interacts with `adapters/` or `db/` directly.
-   **Service Boundary:** `src/oxide/core/` contains pure business logic. It accepts Domain Models and returns Domain Models. It relies on `adapters/` via dependency injection (protocols).
-   **Infrastructure Boundary:** `src/oxide/adapters/` isolates external dependencies (AWS, S3). This is the only place `boto3` is imported.

**Data Boundaries:**
-   **Persistence:** All database access goes through `src/oxide/db/repo.py`. Services do not write raw SQL or access the `Session` directly.
-   **State Management:** Runtime configuration is injected into commands via `ctx.obj` (Typer context).

### Requirements to Structure Mapping

**Feature/Epic Mapping:**
-   **Scanning Engine:** `src/oxide/core/scanner.py` + `src/oxide/adapters/aws.py`
-   **Shadow Cloud:** `src/oxide/core/shadow.py` + `src/oxide/adapters/tf_state.py`
-   **Rightsizing Analysis:** `src/oxide/core/analyzer.py`
-   **History/Persistence:** `src/oxide/db/` + `src/oxide/cli/commands/history.py`

**Cross-Cutting Concerns:**
-   **Config Management:** `src/oxide/config.py` (Loads TOML/Env vars)
-   **Output Formatting:** `src/oxide/cli/console.py` (Rich integration)

### Integration Points

**Internal Communication:**
-   **CLI -> Core:** Synchronous function calls.
-   **Core -> Adapters:** Protocol-based calls (allows mocking for tests).

**External Integrations:**
-   **AWS API:** Via `boto3` in `adapters/aws.py`.
-   **S3 (Terraform State):** Via `boto3` in `adapters/tf_state.py`.

### File Organization Patterns

**Configuration Files:**
-   `pyproject.toml`: Single source of truth for build, test, and lint config.
-   `~/.oxide/config.toml`: User-specific runtime config (region, default profile).

**Test Organization:**
-   **Unit Tests:** Test `core/` logic in isolation using mocked adapters.
-   **Integration Tests:** Test `adapters/` against `moto` or LocalStack.
-   **E2E Tests:** Test `cli/` commands using `TyperRunner`.

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**
The selected stack (Typer, Rich, SQLModel, Poetry) is highly coherent. All libraries are Python 3.12+ compatible and widely used together in the Python ecosystem. The "Service-Based" architecture fits well with Typer's command structure, allowing clear separation of concerns.

**Pattern Consistency:**
Naming conventions (snake_case for data, kebab-case for CLI) are standard and non-conflicting. The directory structure supports the pattern of separating `cli` from `core` logic.

**Structure Alignment:**
The proposed `src/oxide` layout correctly isolates the Interface (`cli`), Logic (`core`), and Infrastructure (`adapters`, `db`) layers, enabling the Clean Architecture goals.

### Requirements Coverage Validation ✅

**Epic/Feature Coverage:**
-   **Scanning:** Covered by `Scanner` service and `AWSAdapter`.
-   **Shadow Cloud:** Covered by `Shadow` service and `TFStateAdapter`.
-   **Rightsizing:** Covered by `Analyzer` service.
-   **History:** Covered by `Repo` pattern and SQLite persistence.

**Functional Requirements Coverage:**
-   **FR35 (Local Cache):** Supported by SQLModel/SQLite.
-   **FR39 (JSON Output):** Supported by Pydantic serialization strategy.
-   **FR25 (Shadow Cloud):** Supported by S3 State Parser strategy.

**Non-Functional Requirements Coverage:**
-   **Security (Local-Only):** Enforced by architecture (no external API calls except AWS).
-   **Reliability (Throttling):** Handled by `AWSAdapter` backoff logic.
-   **Performance:** Supported by `Scanner` design (allows parallel execution).

### Implementation Readiness Validation ✅

**Decision Completeness:**
All critical decisions (DB, CLI, Auth, Parsing) are made. Deferred decisions (SaaS integration) are explicitly noted.

**Structure Completeness:**
Full file tree is defined.

**Pattern Completeness:**
Patterns for Naming, I/O, and Errors are defined.

### Gap Analysis Results

**Critical Gaps:** None.
**Important Gaps:** Detailed schema for `scan_result` table is not yet defined (will be handled in implementation).
**Nice-to-Have Gaps:** CI/CD pipeline configuration (deferred).

### Validation Issues Addressed

None found during validation. Architecture is sound.

### Architecture Completeness Checklist

**✅ Requirements Analysis**

- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed
- [x] Technical constraints identified
- [x] Cross-cutting concerns mapped

**✅ Architectural Decisions**

- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined
- [x] Performance considerations addressed

**✅ Implementation Patterns**

- [x] Naming conventions established
- [x] Structure patterns defined
- [x] Communication patterns specified
- [x] Process patterns documented

**✅ Project Structure**

- [x] Complete directory structure defined
- [x] Component boundaries established
- [x] Integration points mapped
- [x] Requirements to structure mapping complete

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High based on validation results

**Key Strengths:**
1.  **Clean Separation:** CLI vs Core logic.
2.  **Modern Stack:** Type-safe, ergonomic libraries.
3.  **Zero-Friction:** Direct S3 state parsing.

**Areas for Future Enhancement:**
-   Multi-account scanning orchestration.
-   Pluggable output formats beyond JSON/Table.

### Implementation Handoff

**AI Agent Guidelines:**

-   Follow all architectural decisions exactly as documented
-   Use implementation patterns consistently across all components
-   Respect project structure and boundaries
-   Refer to this document for all architectural questions

**First Implementation Priority:**
Initialize project scaffold using Poetry and create the `src/oxide` directory structure.

## Architecture Completion Summary

### Workflow Completion

**Architecture Decision Workflow:** COMPLETED ✅
**Total Steps Completed:** 8
**Date Completed:** 2026-01-19
**Document Location:** _bmad-output/planning-artifacts/architecture.md

### Final Architecture Deliverables

**📋 Complete Architecture Document**

- All architectural decisions documented with specific versions
- Implementation patterns ensuring AI agent consistency
- Complete project structure with all files and directories
- Requirements to architecture mapping
- Validation confirming coherence and completeness

**🏗️ Implementation Ready Foundation**

- 8 architectural decisions made
- 5 implementation patterns defined
- 7 architectural components specified
- 36 requirements fully supported

**📚 AI Agent Implementation Guide**

- Technology stack with verified versions
- Consistency rules that prevent implementation conflicts
- Project structure with clear boundaries
- Integration patterns and communication standards

### Implementation Handoff

**For AI Agents:**
This architecture document is your complete guide for implementing Oxide. Follow all decisions, patterns, and structures exactly as documented.

**First Implementation Priority:**

```bash
# Initialize with Poetry
poetry new oxide --src
cd oxide

# Add dependencies
poetry add "typer[all]" rich boto3 typer-slim
poetry add --group dev pytest pytest-cov ruff mypy

# Scaffold specific CLI structure (to be implemented)
mkdir -p src/oxide/commands
touch src/oxide/commands/__init__.py
touch src/oxide/main.py
```

**Development Sequence:**

1. Initialize project using documented starter template
2. Set up development environment per architecture
3. Implement core architectural foundations
4. Build features following established patterns
5. Maintain consistency with documented rules

### Quality Assurance Checklist

**✅ Architecture Coherence**

- [x] All decisions work together without conflicts
- [x] Technology choices are compatible
- [x] Patterns support the architectural decisions
- [x] Structure aligns with all choices

**✅ Requirements Coverage**

- [x] All functional requirements are supported
- [x] All non-functional requirements are addressed
- [x] Cross-cutting concerns are handled
- [x] Integration points are defined

**✅ Implementation Readiness**

- [x] Decisions are specific and actionable
- [x] Patterns prevent agent conflicts
- [x] Structure is complete and unambiguous
- [x] Examples are provided for clarity

### Project Success Factors

**🎯 Clear Decision Framework**
Every technology choice was made collaboratively with clear rationale, ensuring all stakeholders understand the architectural direction.

**🔧 Consistency Guarantee**
Implementation patterns and rules ensure that multiple AI agents will produce compatible, consistent code that works together seamlessly.

**📋 Complete Coverage**
All project requirements are architecturally supported, with clear mapping from business needs to technical implementation.

**🏗️ Solid Foundation**
The chosen starter template and architectural patterns provide a production-ready foundation following current best practices.

---

**Architecture Status:** READY FOR IMPLEMENTATION ✅

**Next Phase:** Begin implementation using the architectural decisions and patterns documented herein.

**Document Maintenance:** Update this architecture when major technical decisions are made during implementation.
