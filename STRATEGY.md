# GRI-Prolific: Representative Recruitment Optimizer

## Strategy Document

### Vision

A pipeline that takes a survey template and a target sample size, then automatically creates and manages Prolific studies to recruit a maximally representative global sample — as measured by the Global Representativeness Index (GRI).

Instead of launching one study and accepting whoever signs up, this system decomposes the recruitment target into demographic cells, calculates optimal allocation across those cells using GRI benchmark data, creates targeted Prolific studies with appropriate screeners, monitors progress, and adaptively reallocates when recruitment falls short in specific segments.

---

### Core Problem

Global surveys typically over-represent WEIRD populations (Western, Educated, Industrialized, Rich, Democratic). Prolific's default recruitment draws from its available pool, which skews heavily toward the US, UK, and Western Europe. To achieve representative samples, researchers must manually create dozens of targeted studies with specific demographic filters — a tedious, error-prone process that doesn't adapt to recruitment realities.

**This tool automates that process and makes it adaptive.**

---

### How It Works (High-Level)

```
                    ┌─────────────────┐
                    │  Study Config    │
                    │  (template +     │
                    │   constraints)   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  GRI Optimizer   │
                    │  (calculate      │
                    │   allocation)    │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼───┐  ┌──────▼─────┐  ┌────▼────────┐
     │ Study:     │  │ Study:     │  │ Study:      │
     │ India,     │  │ Kenya,     │  │ Brazil,     │
     │ M, 18-25   │  │ F, 26-35   │  │ M, 36-45    │
     │ n=12       │  │ n=8        │  │ n=5         │
     └────────┬───┘  └──────┬─────┘  └────┬────────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
                    ┌────────▼────────┐
                    │   Monitor &     │
                    │   Rebalance     │
                    │   (adaptive)    │
                    └─────────────────┘
```

1. **Configure**: User specifies survey URL, reward, time estimate, total budget/sample size, and which GRI dimensions to optimize (e.g., Country × Gender × Age)
2. **Allocate**: System calculates optimal participant counts per demographic cell using GRI benchmark proportions and the existing `optimal_allocation()` function
3. **Create Studies**: System creates Prolific studies with screeners targeting each demographic cell (or groups of cells)
4. **Monitor**: System polls study progress (or receives webhooks) and tracks actual vs. target recruitment
5. **Rebalance**: When cells under-recruit, system creates new compensating studies to maximize GRI given remaining budget

---

### What Prolific Can Target

Based on API research (`GET /api/v1/filters/`), Prolific offers ~200+ screeners. The ones relevant to GRI dimensions:

| GRI Dimension | Prolific Filter | Type | Notes |
|---|---|---|---|
| Country | `current-country-of-residence` | select | **Verified by Prolific** — most reliable filter |
| Age | `age` | range | 18-100, based on date of birth |
| Gender | `sex` | select | Biological sex (separate gender identity filter exists) |
| Religion | Religious affiliation filter | select | Self-reported, optional — pool sizes may be small |
| Environment | **None** | — | No urban/rural filter available on Prolific |

**Key limitation**: The **Environment (Urban/Rural)** dimension cannot be targeted via Prolific. This means GRI optimization through Prolific is limited to Country, Age, Gender, and possibly Religion dimensions.

---

### Study Grouping Strategy

The combinatorial explosion problem: if we target Country × Gender × Age with 60 countries × 2 genders × 6 age groups = 720 cells. Creating 720 Prolific studies is impractical and expensive (each has overhead).

**Proposed approach — Hierarchical Grouping:**

1. **Country-level studies** as the primary unit (one study per target country)
2. **Age × Gender quotas** within each country study (Prolific supports up to 120 quota strata)
3. **Regional rollup** for small countries — group countries in the same region into a single study when individual country pool sizes are too small

This reduces study count from 720 to roughly 30-60 studies while still targeting all three dimensions.

**Fallback grouping tiers:**
- Tier 1: Individual country + age/gender quotas (for countries with large Prolific pools)
- Tier 2: Regional study with country + age/gender quotas (for countries with small pools)
- Tier 3: Continental study (last resort for very small pool countries)

---

### Adaptive Reallocation

The hardest and most valuable part of the system. When recruitment doesn't go as planned:

**Scenario**: We need 196 participants from China, but Prolific only has 40 Chinese participants in their pool. After filling 40, recruitment stalls.

**Adaptive response:**
1. Detect stall (no new completions for N hours)
2. Calculate: with 156 fewer Chinese participants than planned, what's the best use of those 156 slots?
3. Re-run GRI optimization with:
   - Locked cells (already completed — can't undo)
   - Reduced total remaining = original_total - completed_so_far
   - Updated constraints (China capped at 40)
4. Generate new studies for the reallocated slots
5. Repeat until budget exhausted or target reached

**Reallocation algorithm:**
```
while remaining_budget > 0:
    current_gri = calculate_gri(completed_participants, benchmark)
    deviations = calculate_segment_deviations(completed, benchmark)

    # Find most under-represented feasible segments
    candidates = deviations.where(feasible & under_represented)

    # Allocate remaining budget to maximize GRI improvement
    new_allocation = optimize(candidates, remaining_budget, feasibility_caps)

    create_studies(new_allocation)
    wait_and_monitor()
```

---

### Configuration Model

```yaml
# study_config.yaml
survey:
  external_url: "https://example.com/survey?pid={{%PROLIFIC_PID%}}&session={{%SESSION_ID%}}"
  title: "Global Dialogues 9: AI and Society"
  description: "Share your perspectives on AI's impact on society..."
  estimated_minutes: 25
  reward_cents: 400  # $4.00 USD
  completion_code: "GD9_COMPLETE"
  device_compatibility: ["desktop", "mobile", "tablet"]

recruitment:
  total_participants: 1000
  max_budget_usd: 6000  # Including Prolific fees

optimization:
  dimensions: ["country", "gender", "age_group"]  # Which GRI dimensions to optimize
  benchmark_source: "gri"  # Use GRI benchmark data
  strategy: "proportional"  # or "strategic" (sqrt weighting) or "neyman"

  # Minimum participants per study (below this, group into regional studies)
  min_per_study: 5

  # Maximum number of concurrent studies
  max_concurrent_studies: 50

constraints:
  # Cap recruitment from any single country at this % of total
  max_country_proportion: 0.25

  # Minimum countries represented
  min_countries: 30

  # Countries to exclude (e.g., if Prolific pool is too small)
  exclude_countries: []

  # Countries to prioritize (will get proportional allocation at minimum)
  priority_countries: []

monitoring:
  poll_interval_minutes: 30
  stall_threshold_hours: 12  # Consider a study stalled after this long with no completions
  rebalance_after_pct: 0.5  # Rebalance after 50% of studies complete

prolific:
  api_token_env: "PROLIFIC_API_TOKEN"  # Environment variable name
  workspace_id: "..."
```

---

### Open Questions

#### Product / Scope

1. **Single-run vs. continuous?** Is this a one-shot tool (create studies, monitor, done) or does it need to support ongoing longitudinal studies (GD8, GD9, GD10...)?

2. **How much automation?** Should it auto-publish studies, or create drafts for human review before publishing? The financial implications of auto-publishing are significant.

3. **Budget model**: Fixed total budget? Or fixed per-participant reward with flexible total? How to handle Prolific's fee structure (33-43% markup)?

4. **Multi-wave support**: Should it support creating follow-up waves that block previous participants?

#### Technical

5. **Feasibility discovery**: Prolific has no documented API endpoint for "how many participants match these filters." Options:
   - Create test studies (free) and check eligible count?
   - Hardcode known pool sizes from Prolific's published data?
   - Learn feasibility empirically from recruitment speed?
   - Contact Prolific about undocumented endpoints?

6. **Filter ID mapping**: Prolific's country IDs (e.g., `"0"` for a specific country) must be discovered via `GET /api/v1/filters/` and mapped to GRI's UN country names. This mapping needs to be maintained.

7. **Quota vs. separate studies**: Prolific supports quota strata (up to 120) within a single study. Should we use quotas within country studies for age/gender, or create fully separate studies? Trade-offs:
   - Quotas: fewer studies, simpler management, but less control over individual cell progress
   - Separate studies: more granular control, but more overhead and management complexity

8. **Race conditions**: If monitoring and reallocation happen while studies are actively recruiting, participants might complete between the check and the new study creation, leading to over-recruitment.

9. **Completion code coordination**: All studies for the same survey wave need to use the same external survey URL but different Prolific study IDs. How does the survey system (e.g., Qualtrics, Global Dialogues platform) handle this?

#### GRI-Specific

10. **Which benchmark?** The GRI repo has benchmarks at multiple granularities. For country-level targeting, use `benchmark_country.csv`. But for Country × Gender × Age, use `benchmark_country_gender_age.csv` — which has 2,699 strata. Need to determine the right level of granularity.

11. **Simplified vs. full benchmarks**: The GRI scorecard uses "formulaic simplification" to handle the fact that most strata have tiny population proportions. The allocation algorithm needs to do the same — don't try to recruit 0.2 participants from Burundi.

12. **Multiple GRI dimensions**: If optimizing for Country × Gender × Age simultaneously, the allocation is straightforward (each cell gets a target). But if the user wants to optimize Country AND Religion independently, these may conflict (the optimal country allocation for religion-GRI differs from the optimal for age-GRI).

---

### Challenges

1. **Prolific pool limitations**: Prolific claims 200,000+ active participants across 38 countries. But distribution is heavily skewed — most are US/UK. For many countries in the GRI benchmark, Prolific may have zero or near-zero participants.

2. **Cost**: Targeted recruitment is more expensive. Small-pool countries may require higher rewards. Platform fees are 33-43% on top. A 1000-participant globally representative study at $4/person + fees could cost $5,000-6,000+.

3. **Time**: Studies targeting small demographic cells will recruit slowly. A study targeting "Female, 56-65, from Kazakhstan" might take weeks to fill even 3 spots. The system needs to handle this gracefully.

4. **Data quality**: More targeted studies may attract less engaged participants or increase the incentive for participants to misrepresent their demographics (though Prolific verifies country of residence).

5. **Prolific API limitations**: Published studies can only increase `total_available_places` — they cannot change filters. To adjust targeting, you must create new studies. This means the reallocation strategy creates new studies rather than modifying existing ones.

6. **No urban/rural targeting**: The Environment dimension is completely untargetable on Prolific. The strategy document should acknowledge this gap and consider whether post-hoc weighting or other platforms (e.g., local survey partners) could address it.

---

### Success Metrics

- **Primary**: GRI score of the final recruited sample across target dimensions
- **Secondary**:
  - Diversity score (coverage of demographic cells)
  - % of max possible GRI achieved (given sample size)
  - Cost efficiency (GRI per dollar spent)
  - Time to completion
  - Number of studies created (lower is more efficient)

---

### Relationship to GRI Repo

This tool depends on the `gri` library for:
- Benchmark data (`data/processed/benchmark_*.csv`)
- GRI calculation (`calculate_gri()`)
- Optimal allocation (`optimal_allocation()`)
- Segment deviation analysis (`calculate_segment_deviations()`)
- Monte Carlo simulation (`monte_carlo_max_scores()`)

It should import `gri` as a dependency (pip installable or git submodule), not duplicate the code.
