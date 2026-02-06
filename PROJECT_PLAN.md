# Project Plan: GRI-Prolific

## Overview

Build a generalizable Python tool that creates and manages Prolific studies to recruit maximally representative survey samples, as measured by the Global Representativeness Index (GRI). The tool operates on user-defined dimensions and strata — it is not hardcoded to any particular demographic breakdown.

---

## Phase 0: Foundation & API Discovery

**Goal**: Establish the project, confirm API capabilities, and build the core abstractions.

### 0.1 Project Setup
- [ ] Initialize repo with Python project structure (pyproject.toml, src layout)
- [ ] Set up `gri` as a dependency (git submodule or pip install from GitHub)
- [ ] Create `.env.example` with required environment variables
- [ ] Set up basic CLI entry point (click or typer)

### 0.2 Prolific API Client
- [ ] Build a thin API client wrapper (`prolific/client.py`)
  - Authentication (token from env var)
  - Base request methods with retry/backoff on 429s
  - Type hints and response models (pydantic)
- [ ] Implement core endpoints:
  - `GET /api/v1/users/me/` — verify auth
  - `GET /api/v1/filters/` — discover all available filters
  - `POST /api/v1/studies/` — create draft study
  - `POST /api/v1/studies/{id}/transition/` — publish/pause/stop
  - `GET /api/v1/studies/{id}/` — get study status
  - `GET /api/v1/studies/{id}/submissions/` — list submissions
  - `GET /api/v1/studies/{id}/submissions/counts/` — submission counts
  - `POST /api/v1/studies/{id}/clone/` — duplicate study
  - `PATCH /api/v1/studies/{id}/` — update study (increase places)
  - Webhook subscription endpoints (hooks CRUD)

### 0.3 Filter Discovery & Caching
- [ ] Call `GET /api/v1/filters/` and persist the full filter catalog to a local JSON file
- [ ] Build a filter browser CLI command: `gri-prolific filters list`, `gri-prolific filters search "country"`
- [ ] Document the filter catalog structure so users (or LLMs) can create screener mappings from it

### 0.4 Core Abstractions
- [ ] Define the **Stratum** model: a dict of dimension → value pairs (e.g., `{country: "India", gender: "Male"}`)
- [ ] Define the **Benchmark** model: a table of strata with `population_proportion` column. Loadable from GRI processed benchmarks or a user-provided CSV.
- [ ] Define the **ScreenerMapping** model: maps each dimension to a Prolific filter ID + value mapping. Loadable from YAML config.
- [ ] Define the **StudyTemplate** model: survey URL, title, description, reward, time estimate, completion code, etc.
- [ ] Define the **Campaign** model: ties together a benchmark, screener mapping, study template, constraints, and state across waves

### 0.5 Default Mappings for Common Use Cases
- [ ] Build a default GRI country → Prolific country mapping by:
  1. Calling `GET /api/v1/filters/` to get exact Prolific country choice IDs
  2. Fuzzy-matching against GRI's UN country names
  3. Manual curation for ambiguous matches
  4. Storing as `config/mappings/prolific_countries.yaml`
- [ ] Build default mappings for age, gender
- [ ] Store all defaults in config files that ship with the package

**Deliverable**: Working Prolific API client, core data models, default GRI ↔ Prolific mappings for country/age/gender. CLI can authenticate and browse filters.

---

## Phase 1: Allocation Engine

**Goal**: Given a total sample size, benchmark proportions, and constraints, calculate the optimal number of participants per stratum.

### 1.1 Allocation Calculator
- [ ] Build a dimension-agnostic allocator that:
  - Takes a benchmark DataFrame (strata + population_proportion)
  - Takes a total N
  - Returns target count per stratum
- [ ] Implement allocation strategies:
  - `proportional` — target_i = N × population_proportion_i (standard GRI-maximizing)
  - `strategic` — square-root weighting from GRI's `calculate_strategic_targets()`
  - `neyman` — variance-minimizing from GRI's `optimal_allocation()`
- [ ] Apply threshold: only allocate to strata with benchmark proportion > 1/N (skip strata that would get < 1 participant)
- [ ] Handle rounding: ensure sum(targets) = N exactly

### 1.2 Constraint Engine
- [ ] Maximum proportion cap per stratum
- [ ] Minimum participants per stratum (if allocated at all)
- [ ] Feasibility caps per stratum (if known — from empirical data or user-provided)
- [ ] Exclude list (strata to skip entirely)
- [ ] Priority list (strata that must get at least their proportional allocation)
- [ ] Total budget cap (participants × reward × fee multiplier ≤ budget)

### 1.3 Study Grouping
- [ ] Implement the isolation/quota split:
  - User specifies which dimensions to `isolate` (one study per unique value)
  - Other dimensions become quotas within each study
- [ ] Implement hierarchical grouping for small strata:
  - If a stratum's target < `min_per_study`, group with nearby strata
  - "Nearby" defined by user-provided grouping hierarchy (e.g., country → region → continent)
  - Grouped strata share a single study with multi-value screeners
- [ ] Validate that grouped studies don't exceed Prolific's 120-stratum quota limit
- [ ] Output a **StudyPlan**: list of studies, each with filters, quotas, and target count

### 1.4 Study Plan Preview
- [ ] CLI command: `gri-prolific plan --config study_config.yaml`
- [ ] Outputs:
  - Table of studies to be created (filters, target N, estimated cost)
  - Expected GRI if all targets met (using `calculate_gri()`)
  - Expected max possible GRI for this N (using `monte_carlo_max_scores()`)
  - Flagged strata (infeasible, grouped, excluded, untargetable dimensions)
  - Total cost estimate
- [ ] Support `--format json` for machine-readable output

**Deliverable**: `gri-prolific plan` command that outputs a complete study plan with cost and GRI estimates.

---

## Phase 2: Study Creation & State Management

**Goal**: Take a study plan and create real Prolific studies. Track state across waves.

### 2.1 Study Creation
- [ ] Read study template from config
- [ ] For each study in the plan:
  - Apply isolation-dimension screeners (e.g., country filter)
  - Apply quota-dimension screeners if using quotas
  - Set `total_available_places` to target count
  - Set `internal_name` with targeting info (e.g., "GD9 — India — Wave 1")
  - Create as draft via API
- [ ] Store created study IDs and their targeting metadata in campaign state

### 2.2 Review & Publish Flow
- [ ] Default: create drafts, show summary, ask for confirmation before publishing
- [ ] `--dry-run`: show what would be created, call no APIs
- [ ] `--draft-only`: create drafts but don't publish
- [ ] `--auto-publish`: create and publish immediately (for automation)
- [ ] Publish in batches with configurable delay (respect rate limits)

### 2.3 Campaign State
- [ ] Design a campaign state file (`campaign_state.json`) tracking:
  - Campaign ID and config snapshot
  - All waves: which studies were created, their Prolific IDs, targets, and filters
  - Per-study status: active, completed, stalled, stopped
  - Per-stratum: target vs. actual completions across all waves
  - Budget spent vs. remaining
  - Timestamps for all actions
- [ ] State file enables:
  - Resuming after interruption
  - Monitoring without re-running allocation
  - Auditing what was done and when
- [ ] Support multiple concurrent campaigns (separate state files)

**Deliverable**: `gri-prolific launch` command that creates Prolific studies from a plan. Campaign state persisted to disk.

---

## Phase 3: Monitoring & Update Cycles

**Goal**: Track study progress and create new studies at each update interval based on updated GRI calculations.

### 3.1 Status Checking
- [ ] CLI command: `gri-prolific status [--campaign CAMPAIGN_ID]`
  - Poll all active studies for completion counts
  - Show per-study progress (target vs. actual)
  - Show per-stratum progress (aggregated across studies/waves)
  - Show current GRI of actual completions
  - Show budget spent vs. remaining
  - Highlight stalled studies
- [ ] Update campaign state with latest progress

### 3.2 The Update Cycle
- [ ] CLI command: `gri-prolific update [--campaign CAMPAIGN_ID]`
  - Fetch latest progress from all studies
  - Calculate current sample GRI
  - Calculate segment deviations (which strata are under/over-represented)
  - Determine remaining budget (total - completed - in_progress)
  - Re-run allocation optimizer with:
    - Completed strata locked at actual counts
    - Stalled strata capped at empirical maximum
    - Remaining budget as the new total N
  - Generate new study plan for the delta
  - Show plan and ask for confirmation (or auto-create if configured)
  - Create new studies with `block_previous_participants: true`
  - Record wave in campaign state

### 3.3 Stall Detection
- [ ] A study is "stalled" if no completions for `stall_threshold_hours`
- [ ] Stalled studies inform feasibility caps: if a study targeting "Kazakhstan, Male, 56-65" stalled at 2 completions, cap that stratum at 2 for future waves
- [ ] Report stalled strata so user can decide whether to stop those studies

### 3.4 Automated Monitoring (Optional)
- [ ] Webhook-based monitoring as alternative to polling
- [ ] Scheduled runs via cron or GitHub Actions
- [ ] Notifications (stdout, file, or webhook to Slack/email) on:
  - Study completion
  - Study stall detected
  - Wave complete (all studies in a wave done or stalled)
  - Campaign complete (budget exhausted or all targets met)

**Deliverable**: `gri-prolific status` and `gri-prolific update` commands. The update cycle creates new studies based on real progress.

---

## Phase 4: Reporting & Integration

**Goal**: Generate final reports and integrate with the broader GRI ecosystem.

### 4.1 Campaign Report
- [ ] Final GRI scorecard (using `gri` library) on the actual recruited sample
- [ ] Per-stratum breakdown: target vs. actual, representation category
- [ ] Wave-by-wave history: what was planned, what was achieved, what was reallocated
- [ ] Cost report: per-study, per-stratum, per-wave, total
- [ ] Feasibility report: which strata were infeasible and at what level they capped
- [ ] Recommendations for future campaigns (e.g., "increase reward for Central Asia strata")
- [ ] Export as Markdown, CSV, JSON

### 4.2 GRI Repo Integration
- [ ] Export recruited sample demographics in GRI-compatible format (`gd*_demographics.csv`)
- [ ] Run `generate_gd_scorecards.py` on the recruited sample
- [ ] Compare predicted GRI (from plan) vs. achieved GRI (from actual sample)

### 4.3 Template Library
- [ ] Ship default study templates for Global Dialogues surveys
- [ ] Support template inheritance (base template + per-campaign overrides)
- [ ] Community-contributed templates

**Deliverable**: `gri-prolific report` command. Full campaign report with GRI scorecard.

---

## Phase 5: Hardening & Polish

**Goal**: Make the tool robust enough for production use across multiple campaigns.

### 5.1 Error Handling
- [ ] Graceful Prolific API errors (rate limits, auth failures, invalid filters)
- [ ] Recovery from interrupted runs (network failures mid-creation)
- [ ] Idempotent operations (re-running doesn't create duplicate studies)
- [ ] Budget guard rails (hard cap enforced at every step, confirmation prompts for large spends)

### 5.2 Testing
- [ ] Unit tests for allocation engine (no API calls)
- [ ] Unit tests for grouping logic
- [ ] Mock-based tests for the update cycle
- [ ] Integration tests against Prolific API (if sandbox available)
- [ ] Simulation tests: mock a full multi-wave campaign with stalls

### 5.3 LLM-Assisted Mapping (Optional)
- [ ] Utility to auto-generate screener mappings from a dimension description + Prolific filter catalog
- [ ] Could be an interactive CLI wizard or a separate script
- [ ] Useful for new dimension types where manual mapping is tedious

### 5.4 Documentation
- [ ] README with quickstart
- [ ] Configuration reference
- [ ] Tutorial: "Run your first GRI-optimized recruitment campaign"
- [ ] Architecture docs for contributors

**Deliverable**: Production-ready tool with tests, docs, and error handling.

---

## Proposed Architecture

```
gri-prolific/
├── src/
│   └── gri_prolific/
│       ├── __init__.py
│       ├── cli.py                  # CLI entry point (click/typer)
│       ├── config.py               # Config loading & validation (pydantic)
│       ├── models.py               # Core models: Stratum, Benchmark, Campaign, StudyPlan
│       │
│       ├── prolific/
│       │   ├── __init__.py
│       │   ├── client.py           # Prolific API client (httpx + retry)
│       │   ├── models.py           # Prolific API data models
│       │   └── filters.py          # Filter discovery & caching
│       │
│       ├── mapping/
│       │   ├── __init__.py
│       │   ├── screeners.py        # Generic strata ↔ Prolific screener mapping
│       │   └── defaults.py         # Default mappings for country/age/gender
│       │
│       ├── allocation/
│       │   ├── __init__.py
│       │   ├── optimizer.py        # GRI-based allocation (wraps gri library)
│       │   ├── constraints.py      # Budget, feasibility, min/max constraints
│       │   └── grouping.py         # Study grouping by hierarchy
│       │
│       ├── orchestration/
│       │   ├── __init__.py
│       │   ├── planner.py          # Study plan generation from allocation
│       │   ├── launcher.py         # Study creation & publishing
│       │   ├── monitor.py          # Progress polling & stall detection
│       │   ├── updater.py          # Update cycle: re-calculate & create new studies
│       │   └── state.py            # Campaign state persistence
│       │
│       └── reporting/
│           ├── __init__.py
│           ├── status.py           # Progress display
│           ├── scorecard.py        # Final GRI scorecard integration
│           └── export.py           # Data export (CSV, JSON, Markdown)
│
├── config/
│   ├── mappings/
│   │   └── defaults/
│   │       ├── countries.yaml      # GRI country ↔ Prolific country IDs
│   │       ├── age_groups.yaml     # GRI age groups ↔ Prolific age ranges
│   │       └── gender.yaml         # GRI gender ↔ Prolific sex IDs
│   └── templates/
│       └── global_dialogues.yaml   # Default study template for GD surveys
│
├── tests/
│   ├── test_allocation.py
│   ├── test_grouping.py
│   ├── test_update_cycle.py
│   └── ...
│
├── pyproject.toml
├── STRATEGY.md
├── PROJECT_PLAN.md
└── README.md
```

---

## Dependencies

| Package | Purpose |
|---|---|
| `gri` | GRI calculation, benchmarks, allocation algorithms |
| `httpx` | Async HTTP client for Prolific API |
| `pydantic` | Config validation and data models |
| `click` or `typer` | CLI framework |
| `rich` | Terminal output (tables, progress bars) |
| `pyyaml` | Config file parsing |
| `python-dotenv` | Environment variable management |

---

## CLI Commands

| Command | Phase | Description |
|---|---|---|
| `gri-prolific auth` | 0 | Verify Prolific API token |
| `gri-prolific filters list` | 0 | Browse available Prolific screeners |
| `gri-prolific filters search <query>` | 0 | Search for specific screeners |
| `gri-prolific plan --config <file>` | 1 | Generate allocation plan with cost estimates |
| `gri-prolific launch --config <file>` | 2 | Create studies from plan |
| `gri-prolific status` | 3 | Show current progress and GRI |
| `gri-prolific update` | 3 | Run update cycle: re-calculate and create new studies |
| `gri-prolific report` | 4 | Generate final campaign report |

---

## Milestones

| Milestone | Phases | What's True When Done |
|---|---|---|
| **M0: Connected** | 0 | Can authenticate, browse filters, default mappings exist |
| **M1: Plan** | 1 | `gri-prolific plan` outputs an allocation plan with costs and expected GRI |
| **M2: Launch** | 2 | `gri-prolific launch` creates real Prolific studies from a plan |
| **M3: Adaptive** | 3 | `gri-prolific update` creates new studies based on actual recruitment progress |
| **M4: Production** | 4-5 | Full reporting, error handling, tested, used for a real GD campaign |

---

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Prolific pool too small for many strata | Can't achieve target GRI | Graceful degradation — recruit what's feasible, report gaps |
| API rate limiting during bulk creation | Slow launch | Exponential backoff, batch publishing |
| Prolific changes API or filter IDs | Broken mappings | Version-control filter cache, validation on startup |
| Over-spending due to bug | Financial loss | Hard budget cap at every step, dry-run mode, confirmation prompts |
| Strata feasibility unknown upfront | Over-optimistic initial allocation | Conservative first wave (80% of target), learn feasibility empirically, adjust in wave 2+ |
| Participants complete between poll and new study creation | Slight over-recruitment | Accept small over-shoot; under-allocate slightly per wave |
