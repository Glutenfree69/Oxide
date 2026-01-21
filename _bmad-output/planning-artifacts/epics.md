---
stepsCompleted: 
  - step-01-validate-prerequisites
  - step-02-design-epics
  - step-03-create-stories
  - step-04-final-validation
inputDocuments: 
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/architecture.md
  - _bmad-output/planning-artifacts/ux-design-specification.md
  - _bmad-output/planning-artifacts/project-context.md
---

# Oxide - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for Oxide, decomposing the requirements from the PRD, UX Design if it exists, and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

- FR1: User can authenticate to AWS using local credentials (verified on startup via env vars, profiles, or SSO/AssumeRole).
- FR2: User can specify which AWS account to analyze via CLI argument.
- FR3: System automatically discovers Terraform state files in S3 buckets within the target account.
- FR3b: User can optionally filter/select specific S3 buckets for state retrieval.
- FR4: User can trigger an on-demand cost analysis scan for a single AWS account.
- FR5: User can view costs breakdown by AWS service.
- FR6: User can drill-down from service level to individual resource level.
- FR7: User can view cost data for all AWS services that generate costs.
- FR8: User can see the exact dollar amount for each resource and service.
- FR9: User can receive recommendations for cost optimization.
- FR10: User can see the exact dollar amount of potential savings per recommendation.
- FR11: System can detect idle resources (unused EC2, unattached EBS, unattached EIPs).
- FR12: System can detect oversized resources based on utilization metrics.
- FR13: System can suggest rightsizing for EC2 instances based on usage patterns.
- FR14: System can suggest rightsizing for Lambda functions (memory/timeout).
- FR15: System can identify S3 optimization opportunities (storage class, lifecycle).
- FR16: User can compare AWS actual state against remote Terraform states discovered in S3.
- FR17: System can identify resources that exist in AWS but not in Terraform (orphans).
- FR18: System can classify resources as IaC-managed or ClickOps-created.
- FR19: User can view a report of Shadow Cloud resources with associated costs.
- FR19b: System can list and analyze Terraform state files found in S3 buckets.
- FR20: User can view current Reserved Instances inventory and their utilization rate.
- FR21: User can view current Savings Plans and their coverage.
- FR22: System can identify On-Demand instances with stable usage patterns suitable for RI.
- FR23: System can calculate potential savings from RI purchase (vs On-Demand).
- FR24: System can recommend specific RI purchases with ROI and payback period.
- FR25: System can recommend Savings Plans coverage with projected savings.
- FR26: User can see RI expiration dates for planning renewals.
- FR27: User can output results in JSON format for automation/parsing.
- FR28: User can output results in human-readable table format.
- FR29: CLI returns appropriate exit codes for CI/CD integration (0 = success, non-zero = issues found).
- FR30: CLI supports non-interactive mode for automated pipelines.
- FR31: User can install Oxide via pip (pip install oxide).
- FR32: User can access clear README documentation with quick-start guide.
- FR33: Contributors can access contribution guidelines (CONTRIBUTING.md).
- FR34: User can view CLI help for all commands and options.
- FR35: System can cache scan results locally (SQLite) for historical comparison.
- FR36: User can view trends/comparison with previous scans.

### NonFunctional Requirements

- NFR1: Scans must complete in reasonable time (minutes, not hours) for typical infrastructures.
- NFR2: CLI must handle AWS rate limiting gracefully (exponential backoff).
- NFR3: CLI must use consistent exit codes for reliable automation.
- NFR4: Zero Knowledge: AWS credentials never leave the user's local environment.
- NFR5: Authentication uses standard AWS IAM AssumeRole patterns or SSO profiles.
- NFR6: Target IAM roles require Read-Only permissions only.
- NFR6b: Scan requires s3:ListBucket and s3:GetObject permissions for Terraform state analysis in Shadow Cloud mode.
- NFR7: No sensitive infrastructure data is transmitted to external servers.
- NFR8: Support for latest stable AWS APIs.
- NFR9: Support for Terraform state v4 format.
- NFR10: Output JSON must follow a stable, documented schema for downstream consumers.

### Additional Requirements

### Architecture & Technical
- **Starter Template:** Custom Oxide Scaffold using Poetry, Typer, Rich, Boto3, Ruff, Mypy.
- **Language/Runtime:** Python 3.12+.
- **Database:** SQLModel with SQLite for local persistence (Cache & History).
- **Architecture Pattern:** Service-Based Architecture (CLI -> Service -> Adapter).
- **AWS Integration:** Boto3 with standard Credential Chain and Exponential Backoff.
- **Shadow Cloud:** Direct S3 State Parsing (JSON) for Terraform State v4.
- **File Operations:** MUST use `pathlib.Path`.
- **Inputs:** MUST use `typer.Option` and `typer.Argument`.
- **Outputs:** MUST use `rich.console` (no print statements).
- **Dependencies:** Managed via Poetry (`poetry add`).

### UX & Design
- **CLI Framework:** Typer with Rich for UI.
- **Output Modes:** 
  - Interactive (Rich Panels/Tables)
  - Automation (`--json`)
  - No Color (`--no-color`)
  - Quiet (`--quiet`)
- **Visual System:** 
  - Green (Savings), Red (Cost), Yellow (Warning), Cyan (Info).
  - Rounded panels for headers/summaries.
  - Double-line table headers.
- **Interaction:** "One Command, Full Picture" (`oxide scan`).
- **Feedback:** Real-time progress bars (`rich.progress`) for scans.
- **Error Handling:** Actionable error messages with fix suggestions.
- **Exit Codes:** 0 (Success/No Issues), 1 (Issues Found), 2 (Error).

### FR Coverage Map

FR1: Epic 1 - Authentication
FR2: Epic 1 - Account Selection
FR3: Epic 2 - State Discovery
FR3b: Epic 2 - Bucket Selection
FR4: Epic 1 - Trigger Scan
FR5: Epic 1 - Cost Breakdown
FR6: Epic 1 - Drill-down
FR7: Epic 1 - All Services
FR8: Epic 1 - Dollar Amounts
FR9: Epic 3 - Recommendations
FR10: Epic 3 - Savings Amounts
FR11: Epic 3 - Idle Resources
FR12: Epic 3 - Oversized Resources
FR13: Epic 3 - EC2 Rightsizing
FR14: Epic 3 - Lambda Rightsizing
FR15: Epic 3 - S3 Optimization
FR16: Epic 2 - State Comparison
FR17: Epic 2 - Orphan Detection
FR18: Epic 2 - Resource Classification
FR19: Epic 2 - Shadow Cloud Report
FR19b: Epic 2 - State Analysis
FR20: Epic 4 - RI Inventory
FR21: Epic 4 - Savings Plans
FR22: Epic 4 - On-Demand Analysis
FR23: Epic 4 - RI Savings
FR24: Epic 4 - RI Recommendations
FR25: Epic 4 - SP Recommendations
FR26: Epic 4 - Expiration Planning
FR27: Epic 1 - JSON Output
FR28: Epic 1 - Table Output
FR29: Epic 1 - Exit Codes
FR30: Epic 1 - Non-interactive Mode
FR31: Epic 6 - Pip Install
FR32: Epic 6 - Documentation
FR33: Epic 6 - Contributing
FR34: Epic 6 - CLI Help
FR35: Epic 5 - Local Cache
FR36: Epic 5 - Trends

## Epic List

### Epic 1: Core Analysis & Visibility
**Goal:** Enable users to authenticate, scan an AWS account, and view a detailed cost breakdown by service and resource immediately.
**FRs covered:** FR1, FR2, FR4, FR5, FR6, FR7, FR8, FR27, FR28, FR29, FR30

### Epic 2: Shadow Cloud Discovery
**Goal:** Enable users to detect and analyze "Shadow Cloud" resources—those existing in AWS but missing from Terraform state.
**FRs covered:** FR3, FR3b, FR16, FR17, FR18, FR19, FR19b

### Epic 3: Optimization & Rightsizing
**Goal:** Provide actionable recommendations for cost savings, including idle resource detection and rightsizing suggestions.
**FRs covered:** FR9, FR10, FR11, FR12, FR13, FR14, FR15

### Epic 4: Strategic Financial Planning
**Goal:** Empower users to optimize long-term spend through Reserved Instances and Savings Plans analysis.
**FRs covered:** FR20, FR21, FR22, FR23, FR24, FR25, FR26

### Epic 5: History & Trends
**Goal:** Allow users to track cost changes over time by storing and comparing scan results.
**FRs covered:** FR35, FR36

### Epic 6: Project Launch & Distribution
**Goal:** Ensure the tool is easily installable via pip, well-documented, and ready for community contribution.
**FRs covered:** FR31, FR32, FR33, FR34

## Epic 1: Core Analysis & Visibility

**Goal:** Enable users to authenticate, scan an AWS account, and view a detailed cost breakdown by service and resource immediately.

### Story 1.1: Project Initialization & CLI Scaffold

As a Developer,
I want a configured project structure with necessary dependencies,
So that I can start building features on a solid foundation.

**Acceptance Criteria:**

**Given** the developer has Poetry installed
**When** they run the initialization sequence
**Then** a new `oxide` directory structure is created following the Architecture pattern
**And** `pyproject.toml` includes Typer, Rich, Boto3, SQLModel
**And** the `oxide` command is executable via `poetry run oxide --help`

### Story 1.2: AWS Authentication & Boto3 Integration

As a User,
I want to authenticate using my local AWS credentials,
So that I can scan my accounts without sharing keys.

**Acceptance Criteria:**

**Given** I have a valid `~/.aws/credentials` file
**When** I run `oxide scan --profile my-profile`
**Then** the system authenticates using that specific profile
**And** if no profile is provided, it uses the `default` profile
**And** if authentication fails, a clear error message is displayed (not a traceback)

### Story 1.3: Cost Data Retrieval Service

As a User,
I want the system to fetch cost data from AWS,
So that I can analyze my spending.

**Acceptance Criteria:**

**Given** valid AWS credentials
**When** the scanner runs
**Then** it queries AWS Cost Explorer for the current month's data
**And** it groups costs by Service (EC2, S3, RDS, etc.)
**And** it handles AWS API rate limiting with exponential backoff

### Story 1.4: Resource Scanner Service (EC2 & S3)

As a User,
I want to see which specific resources are generating costs,
So that I can target them for optimization.

**Acceptance Criteria:**

**Given** the system has fetched cost data
**When** the resource scanner runs
**Then** it lists active EC2 instances and S3 buckets
**And** it maps the high-level service costs to these resources where possible
**And** it stores this data in the internal domain model

### Story 1.5: Interactive CLI Output

As a User,
I want to view scan results in a readable terminal format,
So that I can quickly understand my infrastructure status.

**Acceptance Criteria:**

**Given** the scan has completed
**When** the default output mode is active
**Then** a Summary Panel shows Total Cost and Potential Savings
**And** a Table lists services with their costs sorted by amount
**And** the output uses the defined color scheme (Green=Savings, Red=Cost)

### Story 1.6: Automation Support (JSON & Exit Codes)

As an Automation Engineer,
I want machine-readable output and reliable exit codes,
So that I can integrate Oxide into CI/CD pipelines.

**Acceptance Criteria:**

**Given** the `--json` flag is used
**When** `oxide scan` completes
**Then** the output is valid, unformatted JSON
**And** no extra text/logs are printed to stdout
**And** the process returns Exit Code 0 for success, 1 for issues found, 2 for errors

## Epic 2: Shadow Cloud Discovery

**Goal:** Enable users to detect and analyze "Shadow Cloud" resources—those existing in AWS but missing from Terraform state.

### Story 2.1: Terraform State S3 Discovery

As a User,
I want the system to find my Terraform states automatically,
So that I don't have to manually configure paths.

**Acceptance Criteria:**

**Given** valid AWS credentials
**When** I run `oxide scan`
**Then** the system lists S3 buckets and identifies those containing `.tfstate` files
**And** it respects the `--terraform-bucket` filter if provided
**And** it logs found state files for analysis

### Story 2.2: Terraform State Parser (v4)

As a System,
I need to parse Terraform state files,
So that I can understand which resources are managed by IaC.

**Acceptance Criteria:**

**Given** a list of S3 keys for state files
**When** the parser runs
**Then** it downloads the state file content (in memory)
**And** it parses the JSON structure (Schema v4)
**And** it extracts a list of Resource IDs (e.g., `i-123`, `vpc-abc`)

### Story 2.3: Shadow Cloud Analysis Engine

As a User,
I want to know which resources are "orphans",
So that I can identify ClickOps usage.

**Acceptance Criteria:**

**Given** a list of Actual Resources (from Epic 1)
**And** a list of Managed Resources (from Story 2.2)
**When** the analysis runs
**Then** it identifies resources present in Actual but missing in Managed
**And** it marks them as "Shadow Cloud" / "ClickOps"

### Story 2.4: Shadow Cloud Reporting

As a User,
I want to see a report of Shadow Cloud resources,
So that I can take action.

**Acceptance Criteria:**

**Given** Shadow Cloud resources have been identified
**When** the CLI output is generated
**Then** a "Shadow Cloud" warning section is displayed (Yellow)
**And** the count of orphan resources is shown
**And** detailed list is available via verbose flag or specific command

## Epic 3: Optimization & Rightsizing

**Goal:** Provide actionable recommendations for cost savings, including idle resource detection and rightsizing suggestions.

### Story 3.1: Optimization Analysis Engine

As a Developer,
I want a flexible analysis engine,
So that I can easily add new optimization rules in the future.

**Acceptance Criteria:**

**Given** the `ScannerService` has collected data
**When** the `AnalyzerService` runs
**Then** it iterates through a list of registered `OptimizationRule` strategies
**And** each rule returns a list of `Recommendation` objects with savings amounts
**And** the engine aggregates these into a final report

### Story 3.2: Idle Resource Detection (EC2/EBS)

As a User,
I want to find unused resources,
So that I can terminate them and stop paying immediately.

**Acceptance Criteria:**

**Given** the collected AWS data
**When** the Idle Resource rule runs
**Then** it identifies EC2 instances in 'stopped' state for > X days
**And** it identifies EBS volumes with 'available' state (unattached)
**And** it calculates savings based on the resource's hourly cost

### Story 3.3: Rightsizing Logic (EC2)

As a User,
I want to know if my instances are oversized,
So that I can downsize them.

**Acceptance Criteria:**

**Given** CloudWatch metrics for the last 14 days
**When** the Rightsizing rule runs
**Then** it identifies instances with Max CPU < 10% (configurable)
**And** it suggests a smaller instance family (e.g., t3.large -> t3.medium)
**And** it calculates the price difference as potential savings

### Story 3.4: S3 Optimization Analysis

As a User,
I want to optimize my S3 storage,
So that I'm not paying for hot storage on cold data.

**Acceptance Criteria:**

**Given** S3 bucket configurations
**When** the S3 rule runs
**Then** it identifies buckets without Lifecycle Policies
**And** it suggests enabling Intelligent-Tiering or Standard-IA
**And** it estimates savings based on bucket size

### Story 3.5: Recommendations Output

As a User,
I want to see a clear list of savings opportunities,
So that I can prioritize my actions.

**Acceptance Criteria:**

**Given** a list of recommendations from the engine
**When** the CLI output is generated
**Then** recommendations are sorted by highest savings first
**And** each recommendation shows: Resource ID, Issue, Suggested Action, and Monthly Savings ($)
**And** a "Total Potential Savings" summary is displayed

## Epic 4: Strategic Financial Planning

**Goal:** Empower users to optimize long-term spend through Reserved Instances and Savings Plans analysis.

### Story 4.1: Reserved Instance Inventory

As a User,
I want to see my active Reserved Instances,
So that I know if I'm fully utilizing what I paid for.

**Acceptance Criteria:**

**Given** valid AWS credentials
**When** I run `oxide scan`
**Then** the system lists all active EC2/RDS RIs
**And** it shows the expiration date for each
**And** it calculates the utilization percentage based on running instances

### Story 4.2: Savings Plans Analysis

As a User,
I want to understand my Savings Plans coverage,
So that I can adjust my commitments.

**Acceptance Criteria:**

**Given** valid AWS credentials
**When** I run the scan
**Then** the system lists active Savings Plans
**And** it shows the % of eligible compute usage covered by SPs
**And** it identifies uncovered usage that could benefit from SPs

### Story 4.3: RI/SP Recommendations

As a User,
I want advice on purchasing new commitments,
So that I can reduce my On-Demand spend.

**Acceptance Criteria:**

**Given** historical usage data
**When** the recommendation engine runs
**Then** it identifies On-Demand instances running > 80% of the month
**And** it calculates the break-even point for purchasing a 1-year RI
**And** it suggests a purchase if ROI is positive

## Epic 5: History & Trends

**Goal:** Allow users to track cost changes over time by storing and comparing scan results.

### Story 5.1: Local Database Persistence

As a Developer,
I want scan results to be saved locally,
So that I can perform historical analysis.

**Acceptance Criteria:**

**Given** a completed scan
**When** the results are ready
**Then** the system saves `Scan`, `Resource`, and `Cost` records to the SQLite database
**And** it uses SQLModel for ORM mapping
**And** sensitive data (credentials) is NEVER stored

### Story 5.2: History Command

As a User,
I want to see a list of my past scans,
So that I can track my usage over time.

**Acceptance Criteria:**

**Given** stored scan history
**When** I run `oxide history`
**Then** it lists past scans with Date, Account ID, Total Cost, and Savings Found
**And** it allows filtering by account or date range

### Story 5.3: Trend Analysis

As a User,
I want to see how my costs have changed since the last scan,
So that I can spot spikes immediately.

**Acceptance Criteria:**

**Given** a previous scan exists
**When** I run a new `oxide scan`
**Then** the output shows the difference (+/- $) compared to the last scan
**And** it highlights significant increases in Red

## Epic 6: Project Launch & Distribution

**Goal:** Ensure the tool is easily installable via pip, well-documented, and ready for community contribution.

### Story 6.1: Documentation (README & CONTRIB)

As a User/Contributor,
I want clear documentation,
So that I can use or contribute to the project easily.

**Acceptance Criteria:**

**Given** the project repo
**When** I view the README.md
**Then** it contains clear Installation, Usage, and Configuration sections
**And** CONTRIBUTING.md explains how to set up the dev environment with Poetry

### Story 6.2: PyPI Packaging

As a User,
I want to install the tool via pip,
So that I don't have to clone the repo.

**Acceptance Criteria:**

**Given** the project code
**When** `poetry build` is run
**Then** it produces a valid Python wheel and source distribution
**And** the package includes all necessary dependencies
**And** it can be published to PyPI

### Story 6.3: Command Help Polish

As a User,
I want the CLI to help me learn how to use it,
So that I don't always have to check the website.

**Acceptance Criteria:**

**Given** I have installed the tool
**When** I run `oxide --help` or `oxide scan --help`
**Then** I see clear, helpful descriptions for all commands and options
**And** it includes examples of common usage patterns
