# Project Plan: GRI-Prolific

## Overview

Build a Python tool that creates and manages Prolific studies to recruit maximally representative survey samples, as measured by the Global Representativeness Index (GRI).

---

## Phase 0: Foundation & API Discovery

**Goal**: Establish the project, confirm API capabilities, and build the mapping layer between GRI and Prolific.

### 0.1 Project Setup
- [ ] Initialize repo with Python project structure (pyproject.toml, src layout)
- [ ] Set up `gri` as a dependency (git submodule or pip install from GitHub)
- [ ] Create `.env.example` with required environment variables
- [ ] Set up basic CLI entry point (click or argparse)

### 0.2 Prolific API Client
- [ ] Build a thin API client wrapper (`prolific/client.py`)
  - Authentication (token from env var)
  - Base request methods with retry/backoff on 429s
  - Type hints and response models (dataclasses or pydantic)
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

### 0.3 Filter Discovery & Mapping
- [ ] Call `GET /api/v1/filters/` and persist the full filter catalog to a local JSON file
- [ ] Build mapping tables:
  - **Country mapping**: GRI UN country names ↔ Prolific country filter choice IDs
  - **Age mapping**: GRI age groups (18-25, 26-35, ...) ↔ Prolific age range bounds
  - **Gender mapping**: GRI Male/Female ↔ Prolific sex filter choice IDs
  - **Religion mapping** (if available): GRI religion categories ↔ Prolific religion filter choice IDs
- [ ] Store mappings in version-controlled config files (YAML or JSON)
- [ ] Write validation: check that all GRI benchmark countries have a Prolific mapping (or are marked as unmappable)
- [ ] Document which GRI dimensions have no Prolific equivalent (environment/urban-rural)

### 0.4 Feasibility Assessment
- [ ] Investigate whether Prolific exposes eligible participant counts via API (create test study approach, or undocumented endpoint)
- [ ] If not available via API: create a manual/semi-manual process to capture pool sizes from the Prolific UI for key countries
- [ ] Build a `feasibility.json` file with estimated pool sizes per country (can be updated over time)
- [ ] Implement a feasibility checker: given a target allocation, flag cells where target > estimated pool

**Deliverable**: Working Prolific API client, complete filter-to-GRI mapping, feasibility data for top 50 countries.

---

## Phase 1: Allocation Engine

**Goal**: Given a total sample size and target dimensions, calculate the optimal number of participants to recruit from each demographic cell.

### 1.1 Allocation Calculator
- [ ] Wrap GRI's `optimal_allocation()` for the Prolific use case:
  - Input: total N, target dimensions, benchmark data, constraints
  - Output: dict of `{demographic_cell: target_n}`
- [ ] Implement constraint handling:
  - Maximum proportion cap per country (prevent >25% from any single country)
  - Minimum participants per cell (don't create a study for 1 person)
  - Feasibility caps (don't allocate more than estimated Prolific pool size)
  - Country include/exclude lists
  - Minimum country count
- [ ] Implement the "grouping" strategy:
  - Cells with target < `min_per_study` get grouped by region
  - Grouping respects GRI region/continent hierarchy from `config/regions.yaml`
  - Output indicates which cells are individual studies vs. grouped

### 1.2 Study Plan Generator
- [ ] Take allocation output and generate a "study plan" — a list of studies to create, each with:
  - Prolific filters (country, age range, gender)
  - Target participant count
  - Whether it's a single-cell or grouped study
  - Expected cost (reward × participants × fee multiplier)
- [ ] Calculate and display:
  - Expected GRI if all cells fill perfectly
  - Total cost estimate
  - Number of studies to be created
  - Flagged cells (infeasible, grouped, excluded)
- [ ] Output study plan as both human-readable table and machine-readable JSON/YAML

### 1.3 Multiple Allocation Strategies
- [ ] Implement strategy options:
  - `proportional` — allocate proportional to benchmark population (standard GRI)
  - `strategic` — square-root weighting (SRI), gives smaller groups more representation
  - `neyman` — Neyman allocation (minimize variance), uses `optimal_allocation()`
  - `equal` — equal per country (baseline comparison)
- [ ] Allow user to compare strategies before committing

**Deliverable**: CLI command `gri-prolific plan --config study_config.yaml` that outputs a study plan with cost estimates.

---

## Phase 2: Study Creation & Publishing

**Goal**: Take a study plan and create real Prolific studies.

### 2.1 Study Creation
- [ ] Implement study creation from plan:
  - Read study template fields from config (title, description, URL, reward, time, completion code, device compatibility)
  - Apply per-study filters from the plan
  - Create studies as drafts
  - Store study metadata (study_id ↔ demographic cell mapping) in a local state file
- [ ] Handle study naming: include demographic targeting in `internal_name` for researcher clarity (e.g., "GD9 - India - Male - 18-25")
- [ ] Handle URL parameters: inject `{{%PROLIFIC_PID%}}`, `{{%STUDY_ID%}}`, `{{%SESSION_ID%}}`
- [ ] Validate all studies before creation (check for missing fields, invalid filter values)

### 2.2 Review & Publish Flow
- [ ] Create a review step: show all draft studies with their filters and costs, ask for confirmation
- [ ] Support `--dry-run` mode that shows what would be created without calling the API
- [ ] Implement publish: transition all draft studies to ACTIVE
- [ ] Support `--publish-batch-size` to stagger publishing (avoid overwhelming Prolific's rate limits)
- [ ] Support `--draft-only` to create drafts without publishing

### 2.3 State Management
- [ ] Design a local state file (`gri_prolific_state.json`) tracking:
  - Config used for this run
  - All created studies with their IDs, filters, targets, and status
  - Allocation plan and any rebalancing history
  - Timestamps for all actions
- [ ] Support resuming from state (re-run tool and it picks up where it left off)
- [ ] Support multiple concurrent recruitment campaigns (state per campaign)

**Deliverable**: CLI command `gri-prolific launch --config study_config.yaml [--dry-run] [--draft-only]` that creates Prolific studies.

---

## Phase 3: Monitoring & Adaptive Reallocation

**Goal**: Track study progress and adapt the recruitment plan when reality diverges from the plan.

### 3.1 Monitoring
- [ ] Implement polling-based monitoring:
  - Check all active studies for completion progress
  - Calculate current GRI of completed participants so far
  - Identify stalled studies (no completions for `stall_threshold_hours`)
  - Display progress dashboard (CLI table or simple web UI)
- [ ] Implement webhook-based monitoring (optional, more efficient):
  - Subscribe to study completion events
  - Process incoming webhook payloads
  - Update local state in real-time

### 3.2 Progress Reporting
- [ ] Real-time GRI dashboard:
  - Current GRI across all target dimensions
  - Current vs. target per-cell completion
  - Under-performing cells highlighted
  - Projected final GRI based on current trajectory
  - Budget spent vs. remaining
- [ ] Export progress snapshots (CSV, JSON)

### 3.3 Adaptive Reallocation
- [ ] Implement the reallocation algorithm:
  1. Lock completed cells (actual completions become fixed)
  2. Identify stalled/infeasible cells (cap at actual completions)
  3. Calculate remaining budget (total - completed - in_progress)
  4. Re-run GRI optimization with updated constraints
  5. Generate new study plan for remaining budget
  6. Create new studies (with `block_previous_participants: true`)
- [ ] Rebalancing triggers:
  - Manual trigger (`gri-prolific rebalance`)
  - Automatic trigger after X% of studies complete
  - Automatic trigger when a study stalls
- [ ] Safeguards:
  - Maximum number of rebalancing rounds
  - Minimum remaining budget to justify rebalancing
  - Confirmation before creating new studies
  - Never exceed total budget

### 3.4 Study Lifecycle Management
- [ ] Auto-pause studies that are over-recruiting (if cell already at target from other sources)
- [ ] Handle returned/timed-out submissions (reopen slots)
- [ ] Handle Prolific's auto-approval of submissions after 21 days
- [ ] Clean up: stop remaining studies when total target is reached

**Deliverable**: CLI commands `gri-prolific monitor`, `gri-prolific rebalance`, `gri-prolific status`.

---

## Phase 4: Reporting & Integration

**Goal**: Generate final reports and integrate with the broader GRI ecosystem.

### 4.1 Final Report
- [ ] Generate recruitment report:
  - Final GRI scorecard (using `gri` library)
  - Actual vs. planned allocation comparison
  - Per-country/cell recruitment success rates
  - Cost breakdown (per study, per country, per participant)
  - Rebalancing history and decisions
  - Recommendations for future recruitment rounds
- [ ] Export as Markdown, CSV, and JSON

### 4.2 GRI Repo Integration
- [ ] Export recruited sample demographics in GRI-compatible format (`gd*_demographics.csv`)
- [ ] Enable running `generate_gd_scorecards.py` on the recruited sample
- [ ] Compare predicted vs. actual GRI scores

### 4.3 Template Library
- [ ] Create reusable study templates for Global Dialogues surveys
- [ ] Support template inheritance (base template + per-wave overrides)

**Deliverable**: Full recruitment report, GRI-compatible data export, reusable templates.

---

## Phase 5: Hardening & Automation

**Goal**: Make the tool robust enough for production use across multiple recruitment waves.

### 5.1 Error Handling
- [ ] Graceful handling of Prolific API errors (rate limits, auth failures, invalid filters)
- [ ] Recovery from interrupted runs (network failures mid-creation)
- [ ] Idempotent operations (re-running a command doesn't create duplicates)
- [ ] Budget guard rails (never exceed configured max)

### 5.2 Testing
- [ ] Unit tests for allocation engine (no API calls)
- [ ] Integration tests against Prolific API (using test/sandbox mode if available)
- [ ] Simulation tests: mock a full recruitment campaign with stalls and rebalancing

### 5.3 CI/CD & Automation
- [ ] GitHub Actions for tests
- [ ] Scheduled monitoring (cron job or GitHub Actions scheduled workflow)
- [ ] Slack/email notifications for study completion, stalls, and rebalancing events

**Deliverable**: Production-ready tool with tests, CI, and alerting.

---

## Proposed Architecture

```
gri-prolific/
├── src/
│   └── gri_prolific/
│       ├── __init__.py
│       ├── cli.py                  # CLI entry point
│       ├── config.py               # Config loading & validation
│       ├── prolific/
│       │   ├── __init__.py
│       │   ├── client.py           # Prolific API client
│       │   ├── models.py           # API data models
│       │   └── filters.py          # Filter discovery & caching
│       ├── mapping/
│       │   ├── __init__.py
│       │   ├── countries.py        # GRI ↔ Prolific country mapping
│       │   ├── demographics.py     # Age, gender, religion mapping
│       │   └── feasibility.py      # Pool size estimates
│       ├── allocation/
│       │   ├── __init__.py
│       │   ├── optimizer.py        # GRI-based allocation calculator
│       │   ├── constraints.py      # Budget, feasibility, min/max constraints
│       │   ├── grouping.py         # Study grouping strategy
│       │   └── rebalancer.py       # Adaptive reallocation
│       ├── orchestration/
│       │   ├── __init__.py
│       │   ├── planner.py          # Study plan generation
│       │   ├── launcher.py         # Study creation & publishing
│       │   ├── monitor.py          # Progress monitoring
│       │   └── state.py            # Campaign state management
│       └── reporting/
│           ├── __init__.py
│           ├── dashboard.py        # Progress display
│           ├── scorecard.py        # Final GRI scorecard
│           └── export.py           # Data export
├── config/
│   ├── mappings/
│   │   ├── prolific_countries.yaml # Prolific country ID ↔ GRI name
│   │   ├── prolific_filters.json   # Cached filter catalog
│   │   └── feasibility.json        # Estimated pool sizes
│   └── templates/
│       └── global_dialogues.yaml   # GD survey template
├── tests/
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
| `pydantic` | Config validation and API response models |
| `click` | CLI framework |
| `rich` | Terminal output formatting (tables, progress bars) |
| `pyyaml` | Config file parsing |
| `python-dotenv` | Environment variable management |

---

## Milestones

| Milestone | Phases | Description |
|---|---|---|
| **M0: API Connected** | 0 | Can authenticate, discover filters, and create a test study via CLI |
| **M1: Plan Generated** | 1 | Given config, outputs optimal allocation plan with cost estimates |
| **M2: Studies Launched** | 2 | Creates and publishes Prolific studies from a plan |
| **M3: Adaptive** | 3 | Monitors progress, detects stalls, and rebalances automatically |
| **M4: Production** | 4-5 | Full reporting, error handling, tested, used for a real GD wave |

---

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Prolific pool too small for many countries | Can't achieve target GRI | Graceful degradation — recruit what's available, report achieved GRI |
| API rate limiting during bulk creation | Slow launch, failed studies | Exponential backoff, batch publishing, webhooks over polling |
| Prolific changes API or filter IDs | Broken mappings | Version-control filter catalog, automated mapping validation |
| Over-spending due to bug | Financial loss | Budget cap enforced at every step, dry-run mode, confirmation prompts |
| Participants misrepresent demographics | Lower actual GRI | Rely on Prolific's verified fields (country), accept risk on self-reported |
| Studies recruiting faster than monitoring can rebalance | Over-recruitment in some cells | Conservative initial allocation (e.g., 80% of target), rebalance with remaining 20% |

---

## Next Steps

1. **Get Prolific API access** — generate API token from researcher account
2. **Run filter discovery** — call `GET /api/v1/filters/` and build the mapping tables
3. **Build Phase 0** — API client + mapping layer
4. **Validate with a small test** — create 2-3 targeted studies manually via the tool to verify the pipeline works end-to-end before scaling up
