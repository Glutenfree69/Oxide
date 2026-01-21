---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
inputDocuments:
  - path: '_bmad-output/planning-artifacts/prd.md'
    type: prd
    loaded: true
  - path: '_bmad-output/analysis/brainstorming-session-2026-01-18.md'
    type: brainstorming
    loaded: true
documentCounts:
  prd: 1
  brainstorming: 1
  briefs: 0
  projectDocs: 0
---

# UX Design Specification - Oxide

**Author:** Glutenfree
**Date:** 2026-01-19

---

## Executive Summary

### Project Vision

Oxide is a CLI-first AWS cost optimization tool designed for developers who live in the terminal. Unlike fragmented SaaS solutions requiring expensive subscriptions, Oxide provides unified, on-demand cost visibility with a zero-friction installation experience.

**Core UX Philosophy:** "One tool, accurate numbers, zero friction."

### Target Users

**Primary Persona: The Solo DevOps**
- Manages multiple AWS accounts (personal projects, side businesses, client work)
- Highly technical, comfortable with CLI, Terraform, CI/CD
- Uses cost analysis ad-hoc (no fixed schedule)
- Frustrated by tool fragmentation and expensive SaaS subscriptions
- Values accuracy over comprehensiveness

**Secondary Persona: The Open Source Contributor**
- Python developer looking for FinOps tooling
- Discovers Oxide on GitHub, evaluates quickly
- Needs clear README, easy installation, contribution guidelines

### Key Design Challenges

1. **Trust Through Accuracy:** Recommendations must be precise with clear methodology - users have been burned by inaccurate tools before.
2. **Zero-Memory Interface:** Ad-hoc usage means users shouldn't need to remember commands or syntax between sessions.
3. **Unified Correlation:** Replace multiple fragmented tools with one that connects costs, resources, and IaC state.
4. **Competitive UX Parity:** Match or exceed the UX patterns of paid solutions (Datadog, Vantage, Infracost) in a CLI context.

### Design Opportunities

1. **CLI Excellence:** Leverage terminal-native patterns (colors, tables, progress indicators) to create a premium CLI experience.
2. **Confidence Indicators:** Show calculation methodology and confidence levels for each recommendation.
3. **Progressive Disclosure:** Start with top issues, allow drill-down for exhaustive detail.
4. **Instant Value:** First scan should surface actionable savings within 60 seconds.

## Core User Experience

### Defining Experience

The core Oxide experience is built around a unified command flow where **scanning and recommending are inseparable**. Users don't think in terms of "first I scan, then I get recommendations" - they think "show me what I can save."

**Primary User Flow:**
```
$ oxide scan
```
This single command delivers both current cost visibility AND actionable savings recommendations in one seamless output.

### Platform Strategy

| Aspect | Decision |
|--------|----------|
| **Primary Platform** | CLI (Terminal) - Python/Typer |
| **Input Method** | Keyboard-only, command-line arguments |
| **Offline Support** | Full offline analysis with cached AWS data |
| **Future Platform** | HTMX dashboard (V2) for visualization |

**CLI Design Constraints:**
- No interactive prompts during scan (fully scriptable)
- Rich terminal output (colors, tables, progress bars)
- JSON output for automation (`--json` flag)
- Exit codes for CI/CD integration

### Effortless Interactions

**Zero-Config Philosophy:**
1. **Auto-detect AWS Account:** Use default credentials chain without requiring `--account` flag
2. **Auto-discover Terraform State:** Scan common locations (`.terraform/`, `terraform.tfstate`, S3 backends)
3. **Remember Preferences:** Store user preferences in `~/.oxide/config.yaml` for consistent experience

**Friction Elimination:**
- No login, no API keys, no SaaS onboarding
- `pip install oxide && oxide scan` = instant value
- Smart defaults that work for 90% of use cases

### Critical Success Moments

| Moment | User Feeling | Design Implication |
|--------|--------------|-------------------|
| **First $ Found** | "This actually works" | Surface savings immediately, prominently |
| **Shadow Cloud Discovery** | "I didn't know this existed" | Highlight unexpected findings with visual emphasis |
| **Recommendation Applied** | "That was easy" | Provide copy-paste commands for remediation |
| **Accuracy Confirmed** | "I can trust this" | Show calculation methodology on demand |

### Experience Principles

1. **"One Command, Full Picture"** - A single `oxide scan` delivers complete value without follow-up commands
2. **"Zero Memory Required"** - Smart defaults and auto-detection mean users never need to remember syntax
3. **"Trust Through Transparency"** - Every recommendation shows its methodology and confidence level
4. **"Surprise is a Feature"** - Shadow Cloud detection creates "aha moments" that build loyalty
5. **"CLI-Native Excellence"** - Embrace terminal conventions (colors, tables, pipes) rather than fighting them

## Desired Emotional Response

### Primary Emotional Goals

| Emotion | Why It Matters | Design Approach |
|---------|----------------|-----------------|
| **Confidence** | Users must trust the $ numbers | Show methodology, be precise |
| **Empowerment** | "I'm in control of my AWS costs" | Actionable recommendations |
| **Satisfaction** | Quick wins feel good | Highlight savings prominently |

### Emotional Journey Mapping

| Stage | Desired Emotion | Design Implication |
|-------|-----------------|-------------------|
| **First Run** | Curiosity → Surprise | Fast results, unexpected findings |
| **Viewing Results** | Clarity → Confidence | Clean output, no jargon |
| **Taking Action** | Empowerment → Satisfaction | Copy-paste remediation commands |
| **Returning** | Familiarity → Efficiency | Consistent, predictable behavior |

### Micro-Emotions

**Prioritized:**
- **Trust over Skepticism** - Accuracy is non-negotiable
- **Clarity over Confusion** - Developer-friendly, no marketing speak
- **Accomplishment over Overwhelm** - Top issues first, details on demand

### Emotional Design Principles

1. **"Numbers You Can Trust"** - Precision and transparency build confidence
2. **"No Bullshit"** - Direct, honest output without fluff or upselling
3. **"Quick Wins First"** - Immediate satisfaction before deep analysis
4. **"CLI Feels Professional"** - Clean, polished terminal output signals quality

## UX Pattern Analysis & Inspiration

### Inspiring Products Analysis

#### CloudZero (SaaS FinOps Leader)

| Pattern | What They Do Well | Adaptation for Oxide CLI |
|---------|-------------------|-------------------------|
| **Unit Economics Focus** | Cost per customer, per feature, per transaction | `oxide scan --per-service` breakdown |
| **Anomaly Detection** | AI-powered spend spike alerts | Highlight unusual costs with visual markers |
| **Drill-down Explorer** | Hierarchical navigation (Org → Account → Service → Resource) | `oxide drill ec2` progressive detail |
| **Quick Time-to-Value** | "See ROI in under 14 days" messaging | "See savings in under 60 seconds" |
| **No Perfect Tagging Required** | Code-driven cost allocation | Auto-discovery without manual config |

#### Antimetal (Pivoted to AI Ops)

| Pattern | What They Did Well | Adaptation for Oxide CLI |
|---------|-------------------|-------------------------|
| **Diagnose → Fix → Prevent** | Clear 3-step value proposition | Scan → Recommend → Apply flow |
| **Production-Ready Fixes** | Actionable remediation, not just reports | Copy-paste AWS CLI commands |
| **Integration Ecosystem** | Connect multiple tools seamlessly | Terraform + AWS + CloudWatch unified |

#### Best-in-Class CLIs (gh, terraform, docker)

| Pattern | Example | Oxide Application |
|---------|---------|-------------------|
| **Subcommand Structure** | `gh pr list`, `terraform plan` | `oxide scan`, `oxide recommend` |
| **Rich Output** | Colors, tables, spinners | Use `rich` library for premium feel |
| **JSON for Automation** | `--json` flag everywhere | `oxide scan --json` for CI/CD |
| **Contextual Help** | `gh --help` with examples | `oxide --help` with real examples |
| **Config File** | `~/.config/gh/config.yml` | `~/.oxide/config.yaml` |

### Transferable UX Patterns

**From SaaS Leaders (CloudZero, Vantage):**
1. **"Cost per X" Framing** - Always show $ amounts, never just percentages
2. **Anomaly Highlighting** - Visual emphasis on unexpected findings
3. **Progressive Disclosure** - Summary first, drill-down available
4. **No-Tag Intelligence** - Work without perfect AWS tagging

**From CLI Excellence (gh, terraform):**
1. **Predictable Subcommands** - Verb-noun structure (`oxide scan`, `oxide fix`)
2. **Silent Success, Loud Failure** - Minimal output on success, detailed on error
3. **Exit Codes Matter** - `0` = clean, `1` = issues found, `2` = error
4. **Pipe-Friendly** - `oxide scan --json | jq '.recommendations'`

### Anti-Patterns to Avoid

| Anti-Pattern | Why It's Bad | Oxide Approach |
|--------------|--------------|----------------|
| **Dashboard-First** | Forces context switch from terminal | CLI-native, dashboard optional (V2) |
| **SaaS Lock-In** | Expensive subscriptions, data hostage | Open source, local-first |
| **Perfect Tags Required** | Unrealistic for most teams | Smart auto-discovery |
| **Report-Only Output** | No actionable next steps | Every finding includes remediation |
| **Overwhelming Data** | Too much info = paralysis | Top 5 issues first, `--verbose` for more |

### Design Inspiration Strategy

**Adopt Directly:**
- CloudZero's "unit economics" framing → Show cost per service/resource
- CLI conventions from `gh` → Subcommand structure, `--json`, config file
- "No perfect tagging" philosophy → Auto-discovery + Terraform comparison

**Adapt for CLI:**
- CloudZero's drill-down explorer → `oxide drill <service>` command
- Anomaly detection visuals → Terminal colors/symbols for emphasis
- Dashboard widgets → Compact table summaries in terminal

**Differentiate:**
- **Shadow Cloud Detection** - Unique to Oxide, not in competitors
- **Zero SaaS Dependency** - Fully local, open source
- **Developer-First** - Built for terminal, not finance teams

## Design System Foundation

### Design System Choice

**Approach:** Hybrid CLI Design System using Python `rich` library

Oxide adopts a "colorful by default, automation-friendly when needed" approach. This provides a premium terminal experience for interactive use while remaining fully compatible with CI/CD pipelines and scripting.

### Rationale for Selection

| Factor | Decision | Why |
|--------|----------|-----|
| **Library** | `rich` | Native integration with Typer, battle-tested, actively maintained |
| **Default Mode** | Colorful, formatted | Matches developer expectations from modern CLIs (gh, vercel) |
| **Automation Mode** | `--no-color`, `--json` | Essential for CI/CD, scripting, and pipe chains |
| **Cross-Platform** | Unicode-safe symbols | Works on macOS, Linux, Windows Terminal |

### Implementation Approach

**Core Components:**

| Component | Implementation | Purpose |
|-----------|----------------|---------|
| **Tables** | `rich.table.Table` | Cost breakdowns, recommendations list |
| **Progress** | `rich.progress.Progress` | AWS API calls feedback during scan |
| **Panels** | `rich.panel.Panel` | Summary boxes, highlighted findings |
| **Syntax** | `rich.syntax.Syntax` | JSON output, code snippets |
| **Console** | `rich.console.Console` | Centralized output control |

**Output Modes:**

```
# Interactive (default) - rich formatting
$ oxide scan

# Automation - plain text, no colors
$ oxide scan --no-color

# Machine-readable - structured JSON
$ oxide scan --json

# Quiet - minimal output, exit codes only
$ oxide scan --quiet
```

### Customization Strategy

**Semantic Color Palette:**

| Color | Meaning | Usage |
|-------|---------|-------|
| `green` | Savings, success | Potential savings amounts, successful actions |
| `red` | Cost, error | Current spend, errors, critical issues |
| `yellow` | Warning, attention | Moderate priority, Shadow Cloud findings |
| `cyan` | Info, highlight | Resource IDs, service names |
| `dim` | Secondary | Metadata, timestamps, methodology notes |

**Typography Hierarchy:**

| Level | Style | Usage |
|-------|-------|-------|
| **H1** | Bold + Color | Section headers ("Cost Summary", "Recommendations") |
| **H2** | Bold | Subsection headers (service names) |
| **Body** | Normal | Data, descriptions |
| **Emphasis** | Bold/Color | Dollar amounts, percentages |
| **Muted** | Dim | Secondary info, help text |

**Symbol System:**

| Symbol | Meaning |
|--------|---------|
| `$` | Money/cost related |
| `✓` | Success, applied, covered |
| `✗` | Error, not covered |
| `→` | Action, recommendation |
| `⚠` | Warning, attention needed |
| `●` | Status indicator |

### CLI Output Examples

**Scan Summary (Interactive):**
```
╭─────────────────────────────────────────────────────────╮
│  OXIDE SCAN COMPLETE                                    │
│  Account: 123456789012 (my-project)                     │
│  Scanned: 47 resources across 8 services                │
╰─────────────────────────────────────────────────────────╯

💰 Total Monthly Cost: $847.23
💡 Potential Savings:  $127.50 (15%)

┏━━━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━┓
┃ Service      ┃ Cost/Month ┃ Savings    ┃ Top Issue          ┃
┡━━━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━┩
│ EC2          │ $412.00    │ $89.00     │ 2 idle instances   │
│ RDS          │ $234.50    │ $0.00      │ -                  │
│ S3           │ $98.23     │ $23.50     │ Lifecycle rules    │
│ Lambda       │ $67.00     │ $15.00     │ Oversized memory   │
│ Other        │ $35.50     │ $0.00      │ -                  │
└──────────────┴────────────┴────────────┴────────────────────┘

⚠ Shadow Cloud: 3 resources not in Terraform state

→ Run `oxide recommend` for detailed actions
```

**JSON Output (Automation):**
```json
{
  "account_id": "123456789012",
  "total_monthly_cost": 847.23,
  "potential_savings": 127.50,
  "recommendations": [...],
  "shadow_cloud_count": 3
}
```

## Defining Experience

### The Core Interaction

**Oxide's Defining Experience:**
> "Scan your AWS account and instantly see how much you can save"

**User Pitch (what they tell colleagues):**
> "You run `oxide scan` and in 30 seconds you see exactly where you're wasting money on AWS"

This single interaction encapsulates Oxide's entire value proposition: zero-friction visibility into cloud waste.

### User Mental Model

**How users currently solve this problem:**
- Log into AWS Console → Cost Explorer → click around → confusion
- Use multiple fragmented tools (Infracost, Cost Explorer, custom scripts)
- Pay for expensive SaaS (CloudZero, Vantage) → overkill for solo devs
- Ignore costs until the bill arrives → reactive, not proactive

**Mental model they bring to Oxide:**
- "CLI tools give me quick answers" (like `git status`, `docker ps`)
- "I want to see problems, not learn a new dashboard"
- "Show me dollars, not percentages"
- "Tell me what to do, not just what's wrong"

**Where they expect friction (but shouldn't find it):**
- Authentication setup → Oxide uses existing AWS credentials
- Configuration → Oxide auto-detects everything
- Learning commands → One command does everything

### Success Criteria

| Criteria | Target | Measurement |
|----------|--------|-------------|
| **Time to First Value** | < 60 seconds | From `oxide scan` to seeing first $ |
| **Zero Config Success** | 90%+ | Users who get results without any flags |
| **Accuracy Confidence** | "I trust these numbers" | Methodology visible on demand |
| **Actionability** | 100% | Every finding has a next step |
| **Memorability** | "Just run oxide scan" | Users remember without docs |

### Novel vs. Established Patterns

**Pattern Classification: Established with Unique Twist**

| Aspect | Pattern Type | Implementation |
|--------|--------------|----------------|
| **CLI Subcommands** | Established | Standard `oxide <command>` structure |
| **Rich Tables** | Established | Like `docker ps`, `kubectl get` |
| **Auto-detection** | Established | Like `git` detecting repo |
| **Shadow Cloud Detection** | **Novel** | Unique to Oxide - comparison vs Terraform |
| **Unified Scan+Recommend** | **Novel** | One command, complete picture |

**Teaching the Novel Patterns:**
- Shadow Cloud: Visual `⚠` marker + clear explanation in output
- Unified flow: No teaching needed - it just works

### Experience Mechanics

**1. Initiation**
```
$ oxide scan
```
- No arguments required (auto-detect AWS credentials + account)
- Optional: `--profile`, `--account` for explicit control
- Optional: `--terraform ./infra` for Shadow Cloud detection

**2. Progression (Feedback Loop)**
```
Scanning AWS account 123456789012...
  ● EC2 instances ✓
  ● RDS databases ✓
  ● S3 buckets ✓
  ● Lambda functions ✓
  ● Comparing with Terraform state...
```
- Real-time progress via `rich.progress`
- Each service checked gets a checkmark
- Total time estimate shown

**3. Result Presentation**
```
╭─────────────────────────────────────────╮
│  💰 Monthly Cost: $847    💡 Save: $127 │
╰─────────────────────────────────────────╯

Top Issues:
1. [EC2] i-abc123 idle 14 days        → $47/mo
2. [S3] logs-bucket no lifecycle      → $23/mo
3. [Lambda] processor oversized       → $15/mo

⚠ 3 Shadow Cloud resources detected
```
- Summary panel with key numbers
- Top 5 issues with $ amounts
- Shadow Cloud callout if applicable

**4. Completion & Next Steps**
```
→ oxide recommend          Detailed actions
→ oxide fix i-abc123       Apply specific fix
→ oxide scan --json        Export for CI/CD
```
- Clear next actions
- No dead end - always something to do

## Visual Design Foundation

### Color System

**Philosophy:** Semantic colors that communicate meaning instantly

| Role | Color | ANSI Code | Usage |
|------|-------|-----------|-------|
| **Primary** | Cyan | `bright_cyan` | Brand accent, Oxide identity |
| **Success/Savings** | Green | `green` | Money saved, positive actions |
| **Cost/Spend** | Red | `red` | Current costs, errors |
| **Warning** | Yellow | `yellow` | Shadow Cloud, attention items |
| **Info** | Blue | `blue` | Neutral information |
| **Muted** | Dim | `dim` | Secondary text, metadata |

**Color Usage Rules:**
1. Green = Money you CAN save (positive, actionable)
2. Red = Money you ARE spending (neutral fact, not alarm)
3. Yellow = Things that need attention (Shadow Cloud, anomalies)
4. Cyan = Oxide brand elements (headers, commands)

### Typography System

**Constraint:** Terminal typography is user-controlled (their font choice)

**What Oxide Controls:**

| Element | Style | Implementation |
|---------|-------|----------------|
| **Section Headers** | UPPERCASE + Bold + Color | `[bold cyan]COST SUMMARY[/]` |
| **Subsection** | Title Case + Bold | `[bold]EC2 Instances[/]` |
| **Data** | Normal | Plain text |
| **Emphasis** | Bold + Color | `[bold green]$127.50[/]` |
| **De-emphasis** | Dim | `[dim]Last scan: 2 hours ago[/]` |
| **Commands** | Backticks | `oxide recommend` |

**Character Width Considerations:**
- Table columns: Right-align numbers, left-align text
- Max line width: 80 chars default, responsive to terminal width
- Dollar amounts: Always include `$` prefix, 2 decimal places

### Spacing & Layout Foundation

**Panel Structure:**
```
╭─────────────────────────────────╮
│  [Header with padding]          │  ← 2 char padding
│  Content line 1                 │
│  Content line 2                 │
╰─────────────────────────────────╯
```

**Table Spacing:**
- Column padding: 1 space minimum
- Header separator: Double line (`━`)
- Row separator: None (cleaner)
- Align: Numbers right, text left

**Vertical Rhythm:**
- 1 blank line between major sections
- No blank lines within tables
- 1 blank line before "next steps" prompt

### Accessibility Considerations

| Consideration | Implementation |
|---------------|----------------|
| **Color Blindness** | Never rely on color alone - use symbols (`✓`, `✗`, `⚠`) |
| **Screen Readers** | `--no-color` mode outputs clean text |
| **High Contrast** | Use bright variants for important text |
| **Reduced Motion** | Progress spinners can be disabled |

**Testing Checklist:**
- [ ] Output readable without colors (`--no-color`)
- [ ] Symbols convey meaning independently
- [ ] Tables remain aligned in different terminal widths
- [ ] JSON output is valid and parseable

## Design Direction Decision

### Design Directions Explored

Four CLI output directions were evaluated:

| Direction | Style | Inspiration |
|-----------|-------|-------------|
| **1. Dense & Data-Rich** | Compact tables, minimal decoration | `kubectl`, `docker ps` |
| **2. Premium Panels** | Rich panels, visual hierarchy, emoji accents | `gh`, `vercel cli` |
| **3. Minimal Focus** | Text-based, key-value pairs | `terraform plan` |
| **4. Dashboard Compact** | ASCII art, progress bars | `htop`, `btop` |

### Chosen Direction

**Direction 2: Premium Panels**

This direction uses `rich` library panels and tables to create a polished, modern CLI experience that stands out in the FinOps tooling space.

**Key Visual Elements:**
- Rounded panel borders (`╭╮╰╯`) for headers and summaries
- Double-line table headers (`━`) for data sections
- Emoji accents (`💰`, `💡`, `⚠`) for quick visual scanning
- Arrow prompts (`→`) for next actions
- Semantic colors throughout

### Design Rationale

| Factor | Why Direction 2 Wins |
|--------|---------------------|
| **Brand Differentiation** | Premium feel differentiates from basic CLI tools |
| **Modern Expectations** | Matches what devs expect from 2024+ CLI tools |
| **Implementation** | `rich` library makes this easy to build |
| **Open Source Appeal** | Visual polish encourages GitHub stars and adoption |
| **Information Hierarchy** | Clear separation between summary, data, and actions |

### Implementation Approach

**Primary Output Template:**
```python
from rich.console import Console
from rich.panel import Panel
from rich.table import Table

console = Console()

# Header Panel
console.print(Panel(
    "[bold]OXIDE SCAN COMPLETE[/]\n"
    f"Account: {account_id} ({account_name})",
    title="🔍",
    border_style="cyan"
))

# Summary Line
console.print(f"💰 Monthly Cost: [bold red]${cost}[/]    "
              f"💡 Potential Savings: [bold green]${savings}[/]")

# Data Table
table = Table(show_header=True, header_style="bold")
table.add_column("Service")
table.add_column("Cost/mo", justify="right")
table.add_column("Savings", justify="right", style="green")
table.add_column("Top Issue")
# ... add rows

console.print(table)

# Shadow Cloud Warning
if shadow_count > 0:
    console.print(f"[yellow]⚠ Shadow Cloud: {shadow_count} resources[/]")

# Next Steps
console.print("\n→ [cyan]oxide recommend[/]    View detailed actions")
```

**Output Modes Preserved:**
- `--json` → Pure JSON, no formatting
- `--no-color` → Plain text tables
- `--quiet` → Exit code only

## User Journey Flows

### Journey 1: Daily Cost Check

**Trigger:** Developer starts workday, wants quick cost visibility
**Goal:** See current spend and any quick wins in < 60 seconds

```mermaid
flowchart TD
    A[Terminal] --> B[oxide scan]
    B --> C{Creds OK?}
    C -->|No| D[Clear error + fix command]
    C -->|Yes| E[Scanning...]
    E --> F[Results: Cost + Savings]
    F --> G{Issues found?}
    G -->|Yes| H[Show top 5]
    G -->|No| I[All good ✓]
    H --> J{Fix now?}
    J -->|Yes| K[oxide fix]
    J -->|No| L[Done]
```

**Success Criteria:**
- Time to results: < 60 seconds
- Zero-config success: 90%+
- Clear next action always visible

### Journey 2: Shadow Cloud Discovery

**Trigger:** Suspicion of manual resource creation (ClickOps)
**Goal:** Find resources not managed by Terraform

```mermaid
flowchart TD
    A[oxide scan --terraform ./infra] --> B[Compare AWS vs TF]
    B --> C{Orphans?}
    C -->|Yes| D[⚠ Shadow Cloud list]
    D --> E[oxide shadow --details]
    E --> F{Per resource}
    F -->|Delete| G[oxide fix --delete]
    F -->|Import| H[terraform import cmd]
    F -->|Ignore| I[oxide ignore]
    C -->|No| J[✓ 100% IaC]
```

**Success Criteria:**
- All non-IaC resources identified
- Clear action per resource (delete/import/ignore)
- Confidence in "clean" state after remediation

### Journey 3: CI/CD Automation

**Trigger:** Scheduled GitHub Action (daily 9am)
**Goal:** Automated cost monitoring with alerts

```mermaid
flowchart TD
    A[Cron trigger] --> B[oxide scan --json]
    B --> C{Exit code}
    C -->|0| D[No major issues]
    C -->|1| E[Issues found]
    E --> F{Savings > $50?}
    F -->|Yes| G[Slack alert]
    F -->|No| H[Silent log]
```

**Success Criteria:**
- Zero interactive prompts
- Valid JSON output
- Meaningful exit codes (0/1/2)
- Parseable for downstream automation

### Journey 4: First-Time User

**Trigger:** Developer discovers Oxide on GitHub
**Goal:** From discovery to first value in < 5 minutes

```mermaid
flowchart TD
    A[pip install oxide] --> B[oxide scan]
    B --> C{AWS creds?}
    C -->|No| D[Helpful error message]
    D --> E[aws configure]
    E --> B
    C -->|Yes| F[First scan runs]
    F --> G[💡 Savings discovered!]
    G --> H[oxide recommend]
    H --> I[Detailed actions]
```

**Success Criteria:**
- Install to first scan: < 2 minutes
- First scan to "wow moment": < 60 seconds
- Clear path to becoming regular user

### Journey Patterns

**Common Patterns Across All Journeys:**

| Pattern | Implementation |
|---------|----------------|
| **Single Entry Point** | `oxide scan` is always the starting command |
| **Progressive Disclosure** | Summary → Details → Actions |
| **Graceful Degradation** | Missing config = helpful error, not crash |
| **Always a Next Step** | Every output suggests what to do next |
| **Automation-Ready** | `--json` and exit codes for all commands |

### Flow Optimization Principles

1. **Minimize Time to Value** - First useful output in < 60 seconds
2. **Zero Dead Ends** - Every screen/output has a clear next action
3. **Fail Helpfully** - Errors include the fix, not just the problem
4. **Progressive Complexity** - Simple by default, powerful when needed
5. **Consistent Vocabulary** - Same terms everywhere (scan, recommend, fix)

## Component Strategy

### Design System Components

**Rich Library Components Used:**

| Component | Oxide Usage | Customization |
|-----------|-------------|---------------|
| `rich.table.Table` | Cost breakdowns, resource lists | Custom column styles, right-align numbers |
| `rich.panel.Panel` | Scan header, summaries | Cyan border, rounded corners |
| `rich.progress.Progress` | Scan feedback | Custom task descriptions per service |
| `rich.tree.Tree` | Service → Resource drill-down | Collapsible with costs at each level |
| `rich.syntax.Syntax` | JSON output, Terraform snippets | Python/JSON highlighting |
| `rich.console.Console` | Centralized output control | Global color/no-color toggle |

### Custom Components

#### ScanSummaryPanel

**Purpose:** Display scan completion header with key metrics
**Content:** Account ID, account name, resource count, scan duration
**Implementation:**
```python
def scan_summary_panel(account_id: str, name: str, resources: int) -> Panel:
    return Panel(
        f"[bold]OXIDE SCAN COMPLETE[/]\n"
        f"Account: {account_id} ({name})\n"
        f"Scanned: {resources} resources",
        title="🔍",
        border_style="cyan"
    )
```

#### CostSavingsLine

**Purpose:** Single-line summary of total cost and potential savings
**Content:** Monthly cost (red), savings amount (green), percentage
**Implementation:**
```python
def cost_savings_line(cost: float, savings: float) -> str:
    pct = (savings / cost * 100) if cost > 0 else 0
    return (f"💰 Monthly Cost: [bold red]${cost:,.2f}[/]    "
            f"💡 Potential Savings: [bold green]${savings:,.2f}[/] ({pct:.0f}%)")
```

#### RecommendationRow

**Purpose:** Single recommendation with service, issue, and savings
**Content:** Service tag, resource ID, issue description, $ savings
**States:** Normal, high-priority (>$50), critical (>$100)
**Implementation:**
```python
def recommendation_row(service: str, resource: str, issue: str, savings: float) -> tuple:
    style = "bold" if savings > 50 else ""
    return (f"[cyan]{service}[/]", resource, issue, f"[green]${savings:,.2f}[/]")
```

#### ShadowCloudAlert

**Purpose:** Highlight resources not managed by Terraform
**Content:** Count of orphan resources, link to details command
**States:** Warning (yellow), none found (hidden)
**Implementation:**
```python
def shadow_cloud_alert(count: int) -> str:
    if count == 0:
        return ""
    return f"[yellow]⚠ Shadow Cloud: {count} resources not in Terraform[/]"
```

#### NextStepsFooter

**Purpose:** Suggest next commands after any output
**Content:** 2-3 relevant commands with descriptions
**Implementation:**
```python
def next_steps(*steps: tuple[str, str]) -> str:
    lines = [f"→ [cyan]{cmd}[/]    {desc}" for cmd, desc in steps]
    return "\n".join(lines)
```

#### ErrorWithFix

**Purpose:** Display errors with actionable fix suggestions
**Content:** Error message, suggested fix command
**Implementation:**
```python
def error_with_fix(error: str, fix: str) -> Panel:
    return Panel(
        f"[red]✗ {error}[/]\n\n"
        f"[dim]Fix:[/] [cyan]{fix}[/]",
        title="Error",
        border_style="red"
    )
```

### Component Implementation Strategy

**Composition Pattern:**
All custom components are functions that return `rich` renderables, allowing easy composition:

```python
# Main scan output composed from components
console.print(scan_summary_panel(account, name, count))
console.print(cost_savings_line(cost, savings))
console.print(recommendations_table(recs))
console.print(shadow_cloud_alert(shadow_count))
console.print(next_steps(
    ("oxide recommend", "View detailed actions"),
    ("oxide fix", "Apply fixes")
))
```

**Consistency Enforcement:**
- All components use same color semantics (green=savings, red=cost, yellow=warning)
- All components respect `--no-color` flag via shared Console instance
- All $ amounts formatted consistently: `$X,XXX.XX`

### Implementation Roadmap

**Phase 1 - Core Output (MVP):**
- [ ] `ScanSummaryPanel` - Required for scan output
- [ ] `CostSavingsLine` - Required for scan output
- [ ] `Table` with recommendations - Required for scan output
- [ ] `NextStepsFooter` - Required for all commands

**Phase 2 - Enhanced Output:**
- [ ] `ShadowCloudAlert` - Required for Shadow Cloud feature
- [ ] `ErrorWithFix` - Required for good error handling
- [ ] `Progress` for scan feedback - Nice-to-have for V1

**Phase 3 - Drill-down Features:**
- [ ] `Tree` for service drill-down - For `oxide drill` command
- [ ] Detailed recommendation cards - For `oxide recommend` output

## UX Consistency Patterns

### Command Structure Patterns

**Subcommand Hierarchy:**
```
oxide <command> [options] [arguments]
```

| Level | Pattern | Examples |
|-------|---------|----------|
| **Root** | `oxide` | Entry point |
| **Commands** | Verb-based | `scan`, `recommend`, `fix`, `config` |
| **Subcommands** | Noun-based | `config get`, `config set` |
| **Options** | `--long` or `-s` | `--json`, `-v`, `--profile` |
| **Arguments** | Positional | `oxide fix i-abc123` |

**Flag Conventions:**
| Flag | Long Form | Purpose |
|------|-----------|---------|
| `-h` | `--help` | Show help |
| `-v` | `--verbose` | More detailed output |
| `-q` | `--quiet` | Minimal output |
| `-j` | `--json` | JSON output |
| | `--no-color` | Disable colors |
| | `--profile` | AWS profile name |

### Feedback Patterns

**Success Feedback:**
```
✓ Instance i-abc123 terminated successfully
  Estimated savings: $47.00/month
```
- Green checkmark
- Action confirmed
- Impact shown

**Warning Feedback:**
```
⚠ 3 Shadow Cloud resources detected
  Run `oxide shadow` for details
```
- Yellow warning symbol
- Brief description
- Next action suggested

**Error Feedback:**
```
✗ AWS credentials not found

  Fix: Run `aws configure` or set AWS_PROFILE environment variable
  Docs: https://oxide.dev/docs/auth
```
- Red X symbol
- Clear error message
- Actionable fix
- Link to docs (optional)

**Info Feedback:**
```
ℹ Using cached data from 2 hours ago
  Run `oxide scan --refresh` for fresh data
```
- Blue info symbol
- Context explanation
- Alternative action

### Output Formatting Patterns

**Summary First, Details on Demand:**
```
# Default: Summary
💰 Monthly Cost: $847.23    💡 Savings: $127.50

# With --verbose: Full details
💰 Monthly Cost: $847.23
   EC2:    $412.00 (48.6%)
   RDS:    $234.50 (27.7%)
   S3:     $98.23 (11.6%)
   ...
```

**Consistent Table Formatting:**
| Rule | Implementation |
|------|----------------|
| Numbers | Right-aligned |
| Text | Left-aligned |
| Currency | `$X,XXX.XX` format |
| Percentages | `XX.X%` format |
| Resource IDs | Cyan color, monospace feel |
| Services | Uppercase or title case |

**Empty States:**
```
✓ No cost optimization issues found

  Your infrastructure looks efficient!
  Run `oxide scan` again after making changes.
```
- Positive framing
- Clear message
- Suggested next step

### Progress Indication Patterns

**During Long Operations:**
```
Scanning AWS account 123456789012...
  ● EC2 instances ✓
  ● RDS databases ✓
  ● S3 buckets ━━━━━━━━━━━━━━━━━━━━ 45%
  ○ Lambda functions
  ○ EBS volumes
```
- Show what's complete (✓)
- Show current progress (progress bar)
- Show what's pending (○)

**Spinner for Indeterminate Wait:**
```
⠋ Connecting to AWS...
```
- Use `rich` spinner
- Brief action description
- Disappears on completion

### Help System Patterns

**Command Help Format:**
```
$ oxide scan --help

Scan an AWS account for cost optimization opportunities

Usage: oxide scan [OPTIONS]

Options:
  --profile TEXT     AWS profile name [default: default]
  --terraform PATH   Path to Terraform state for Shadow Cloud detection
  --json             Output in JSON format
  --no-color         Disable colored output
  --verbose, -v      Show detailed output
  --help, -h         Show this message

Examples:
  oxide scan                          # Scan using default profile
  oxide scan --profile production     # Scan specific profile
  oxide scan --terraform ./infra      # Include Shadow Cloud detection
  oxide scan --json | jq '.savings'   # Parse JSON output
```

**Structure:**
1. One-line description
2. Usage syntax
3. Options with types and defaults
4. Real-world examples

### Exit Code Patterns

| Code | Meaning | When Used |
|------|---------|-----------|
| `0` | Success, no issues | Clean scan, successful action |
| `1` | Success, issues found | Scan found recommendations |
| `2` | Error | Invalid args, AWS error, crash |

**CI/CD Integration:**
```bash
oxide scan --quiet
if [ $? -eq 1 ]; then
  echo "Cost issues detected"
fi
```

### Confirmation Patterns

**Destructive Actions:**
```
$ oxide fix i-abc123 --terminate

⚠ This will terminate instance i-abc123
  Estimated savings: $47.00/month
  
  Type 'yes' to confirm: 
```
- Clear warning
- Show impact
- Explicit confirmation required
- `--yes` flag to skip (for automation)

**Non-destructive Actions:**
- No confirmation needed
- Immediate execution
- Clear feedback after

## Responsive Design & Accessibility

### Responsive Strategy (Terminal Adaptation)

**Terminal Width Handling:**

| Width | Behavior |
|-------|----------|
| **< 60 cols** | Compact mode: Simplified tables, no panels |
| **60-100 cols** | Standard mode: Full tables, panels |
| **> 100 cols** | Wide mode: Side-by-side comparisons possible |

**Implementation:**
```python
from rich.console import Console

console = Console()
width = console.width

if width < 60:
    # Compact output
    print_compact_summary(data)
else:
    # Full rich output
    print_rich_summary(data)
```

**Responsive Table Columns:**
- Auto-truncate long resource IDs with `...`
- Hide low-priority columns on narrow terminals
- Always show: Service, Cost, Savings

### Breakpoint Strategy

**CLI "Breakpoints" (Terminal Width):**

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| **Compact** | < 60 | No boxes, minimal formatting |
| **Standard** | 60-100 | Full panels and tables |
| **Wide** | > 100 | Additional columns, side info |

**Detection:**
```python
# Rich handles this automatically
console = Console()
# console.width gives current terminal width
# Tables auto-wrap if configured
```

### Accessibility Strategy

**Target:** CLI Accessibility Best Practices (no WCAG level as it's for web)

**Core Accessibility Features:**

| Feature | Implementation |
|---------|----------------|
| **Color Independence** | All info conveyed with symbols too (`✓`, `✗`, `⚠`) |
| **Screen Reader Support** | `--no-color` outputs clean, parseable text |
| **Contrast** | Use `bright_*` color variants for visibility |
| **No Flashing** | Spinners are smooth, no rapid blinking |
| **Keyboard Only** | CLI is inherently keyboard-only |

**Color Blindness Considerations:**

| Issue | Solution |
|-------|----------|
| Red/Green confusion | Never use red/green alone; add symbols |
| Low contrast | Use bright variants, bold for emphasis |
| Color-only meaning | Every color has an accompanying symbol |

**Example: Color-Independent Output:**
```
# Without color (accessible):
[✓] EC2: $412.00  Savings: $89.00  (2 idle instances)
[⚠] Shadow Cloud: 3 resources

# With color (enhanced but same info):
[green]✓[/] EC2: $412.00  Savings: [green]$89.00[/]  (2 idle instances)
[yellow]⚠[/] Shadow Cloud: 3 resources
```

### Testing Strategy

**Terminal Compatibility Testing:**

| Test | Method |
|------|--------|
| **Narrow terminal** | Resize to 40 cols, verify output |
| **Wide terminal** | Test at 200 cols, no broken layouts |
| **No color** | `TERM=dumb oxide scan` or `--no-color` |
| **Piped output** | `oxide scan | cat` (auto-disables color) |

**Accessibility Testing:**

| Test | Method |
|------|--------|
| **Screen reader** | Run with VoiceOver/NVDA on `--no-color` output |
| **Color blindness** | Use Sim Daltonism tool on terminal screenshots |
| **Keyboard only** | N/A (CLI is already keyboard-only) |

**Cross-Platform Testing:**

| Platform | Terminal | Notes |
|----------|----------|-------|
| macOS | Terminal.app, iTerm2 | Primary target |
| Linux | GNOME Terminal, Konsole | Full support expected |
| Windows | Windows Terminal | Full Unicode/color support |
| Windows | CMD.exe | Fallback to `--no-color` |

### Implementation Guidelines

**For Development Team:**

**1. Always Use Rich Console:**
```python
from rich.console import Console
console = Console()  # Auto-detects width, color support
```

**2. Symbol + Color Rule:**
```python
# Wrong: Color only
console.print("[red]Error[/]")

# Right: Symbol + Color
console.print("[red]✗ Error[/]")
```

**3. Respect NO_COLOR Standard:**
```python
# Rich handles this automatically
# Users can set NO_COLOR=1 environment variable
```

**4. Test Output Modes:**
```bash
# Interactive
oxide scan

# No color
oxide scan --no-color

# Piped (auto no-color)
oxide scan | less

# JSON (machine readable)
oxide scan --json
```

**5. Graceful Degradation:**
- If terminal doesn't support Unicode → Fall back to ASCII
- If terminal doesn't support color → Plain text
- If terminal width unknown → Assume 80 cols

