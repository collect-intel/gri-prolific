# GRI-Prolific: Representative Recruitment Optimizer

## Strategy Document

### Vision

A **generalizable** pipeline that takes a survey template, a target sample size, a set of demographic dimensions to optimize, and a mapping of those dimensions to Prolific screeners — then automatically creates and manages Prolific studies to recruit a maximally representative sample as measured by the Global Representativeness Index (GRI).

The system is not hardcoded to any particular set of dimensions. It works equally well for:
- A globally representative sample optimizing Country × Gender × Age
- A US-only sample optimizing State × Gender × Race
- A single-dimension study optimizing only Religion across available countries
- Any combination of strata the user defines, as long as they can be mapped to Prolific screeners

---

### Core Problem

Survey samples are almost never representative. Prolific's default recruitment draws from its available pool, which skews heavily toward the US, UK, and Western Europe. To achieve representative samples, researchers must manually create dozens of targeted studies with specific demographic filters — a tedious, error-prone process that doesn't adapt to recruitment realities.

**This tool automates that process and makes it adaptive.**

---

### How It Works (High-Level)

```
┌──────────────────────────────────────────────────┐
│                  USER INPUTS                      │
│                                                   │
│  Survey template (URL, title, reward, etc.)       │
│  Target dimensions & benchmark proportions        │
│  Strata → Prolific screener mapping               │
│  Constraints (budget, min/max per stratum, etc.)  │
└────────────────────┬─────────────────────────────┘
                     │
           ┌─────────▼──────────┐
           │  INITIAL PLANNING   │
           │                     │
           │  Calculate optimal  │
           │  allocation per     │
           │  stratum using GRI  │
           │  benchmarks         │
           └─────────┬──────────┘
                     │
           ┌─────────▼──────────┐
           │  STUDY GENERATION   │
           │                     │
           │  Group strata into  │
           │  studies based on   │
           │  isolation vs.      │◄──────────────────┐
           │  grouping rules     │                   │
           │                     │                   │
           │  Create studies     │                   │
           │  with precise       │                   │
           │  quotas             │                   │
           └─────────┬──────────┘                   │
                     │                               │
           ┌─────────▼──────────┐                   │
           │  MONITOR            │                   │
           │                     │                   │
           │  Poll study         │    ┌──────────────┴──┐
           │  progress at        │    │  RE-CALCULATE    │
           │  update intervals   ├───►│                  │
           │                     │    │  New GRI from    │
           │  Detect completed   │    │  actual progress │
           │  & stalled studies  │    │                  │
           └─────────┬──────────┘    │  New allocation  │
                     │               │  for remaining   │
                     │               │  budget          │
                     ▼               └──────────────────┘
           ┌─────────────────────┐
           │  FINAL REPORT       │
           │                     │
           │  Achieved GRI       │
           │  vs. target         │
           │  Per-stratum report │
           └─────────────────────┘
```

**The core loop:**
1. **Calculate** optimal allocation across all strata using GRI benchmark proportions
2. **Create** Prolific studies with precise quotas and screeners for each stratum (or group of strata)
3. **Monitor** at configured intervals — collect actual completion counts
4. **Re-calculate** GRI from actual progress. Generate new studies for the *delta* between what's needed and what's been recruited so far. Never modify existing studies.
5. **Repeat** steps 3-4 until budget exhausted, target reached, or all feasible recruitment is complete

---

### Generalizability: The Core Design Principle

The tool must not assume any particular set of dimensions. Instead, it operates on an abstract model:

**Stratum**: A unique demographic cell defined by one or more dimension values. Examples:
- `{country: "India", gender: "Male", age_group: "18-25"}` — a 3-dimensional stratum
- `{religion: "Islam"}` — a 1-dimensional stratum
- `{us_state: "California", gender: "Female"}` — a 2-dimensional stratum

**Benchmark**: A table mapping each stratum to its target population proportion. This can come from GRI's pre-built benchmarks or be user-provided.

**Screener mapping**: A user-provided (or LLM-generated) mapping from dimension values to Prolific filter specifications. Example:

```yaml
screener_mappings:
  country:
    prolific_filter_id: "current-country-of-residence"
    value_mapping:
      "India": "IN"
      "United States of America": "US"
      "Kenya": "KE"
      # ...
  gender:
    prolific_filter_id: "sex"
    value_mapping:
      "Male": "1"
      "Female": "2"
  age_group:
    prolific_filter_id: "age"
    type: "range"
    value_mapping:
      "18-25": {"lower": 18, "upper": 25}
      "26-35": {"lower": 26, "upper": 35}
      # ...
```

**Study isolation**: The user specifies which dimension(s) should define study boundaries (i.e., each unique value gets its own study), and which dimensions should be handled via quotas *within* a study. Example:
- Isolate by: `country` (each country gets its own study)
- Quota within: `gender`, `age_group` (age/gender targets handled as quotas within the country study)

If a stratum's proportional target count is below a configurable threshold (e.g., `min_per_study: 5`), the system groups it with nearby strata. "Nearby" is determined by a user-provided grouping hierarchy (e.g., country → region → continent for geographic dimensions).

---

### What Prolific Can Target

Prolific offers ~200+ screeners discoverable via `GET /api/v1/filters/`. Known filters relevant to typical GRI dimensions:

| Dimension | Prolific Filter | Type | Notes |
|---|---|---|---|
| Country | `current-country-of-residence` | select | **Verified by Prolific** — most reliable |
| Age | `age` | range | 18-100, based on date of birth |
| Sex/Gender | `sex` | select | Biological sex; separate gender identity filter exists |
| Religion | Religious affiliation | select | Self-reported, optional |
| Ethnicity | Ethnicity | select | 5 broad categories |
| Language | First language / Fluent languages | select | |
| Employment | Employment status | select | |
| Student status | Student status / Field of study | select | |
| US State | US state of residence | select | For US-only studies |
| Nationality | Nationality | select | Self-reported |
| Environment | **None** | — | No urban/rural filter available |

The full filter catalog (with exact IDs and choice values) is discovered at runtime via the API and cached locally. Users map their strata to these filters.

**Not all dimensions are targetable.** The tool should clearly report which dimensions from the user's config have Prolific screener mappings and which don't. Untargetable dimensions (like urban/rural) can still be *measured* in the GRI scorecard but cannot be *optimized* during recruitment.

---

### Study Grouping Strategy

The grouping problem: given N strata and M target dimensions, how do we organize strata into a manageable number of Prolific studies?

**User-configured isolation dimension(s):**
The user specifies which dimension defines the "study boundary." For a typical global survey, this is `country` — each country gets its own study. For a US-only study, it might be `us_state` or even `gender`.

**Automatic grouping of small strata:**
When the proportional target for a stratum is below `min_per_study` (default: 5 participants), it gets grouped with other small strata. The grouping follows a user-provided hierarchy:

```yaml
grouping_hierarchy:
  country:
    # Countries roll up into regions, then continents
    levels: ["country", "region", "continent"]
    mapping_source: "gri"  # Use GRI's regions.yaml
```

**Example with N=1000 total participants:**
- India (benchmark: 17.8%) → target 178 → **own study**
- China (benchmark: 19.6%) → target 196 → **own study**
- Kazakhstan (benchmark: 0.24%) → target 2 → **grouped with Central Asia region**
- Malawi (benchmark: 0.20%) → target 2 → **grouped with Eastern Africa region**

Studies within a group target multiple values for the isolation dimension (e.g., a "Central Asia" study screens for Kazakhstan OR Uzbekistan OR Kyrgyzstan, etc.).

**Remaining dimensions** (e.g., gender, age) are handled as quotas within each study, up to Prolific's 120-stratum quota limit.

---

### The Update Cycle (Not "Rebalancing")

The system does not modify existing studies. Instead, it follows a create-monitor-create cycle:

**Wave 1: Initial studies**
1. Calculate optimal allocation from benchmark data
2. Create studies with precise quotas
3. Publish all studies

**Update interval (configurable: e.g., every 12-24 hours, or manually triggered):**
1. Poll all active studies for completion counts
2. Aggregate actual completions into a "current sample" DataFrame
3. Calculate current GRI of the actual sample
4. Calculate: given what we have, what allocation of `remaining_budget` participants would maximize GRI?
   - Completed strata are locked (their actual counts are fixed input)
   - Stalled strata get feasibility caps (don't allocate more than what we've empirically seen Prolific can deliver)
5. Create new studies for the delta — these are *net new* Prolific studies targeting whatever the updated optimization says is needed
6. Block previous participants on new studies (prevent double-counting)

**Wave N: Final cleanup**
- As budget runs down, final waves may target only the highest-impact strata (those whose improvement yields the largest GRI gain per participant)
- Eventually: all budget spent, or all strata either filled or confirmed infeasible

This is fundamentally a **greedy optimization with real-world feedback** — each wave incorporates new information about what Prolific can actually deliver.

---

### Configuration Model

```yaml
# study_config.yaml

# ── Survey template (applied to all created studies) ──
survey:
  external_url: "https://example.com/survey?pid={{%PROLIFIC_PID%}}&session={{%SESSION_ID%}}"
  title: "Global Dialogues 9: AI and Society"
  description: "Share your perspectives on AI's impact..."
  estimated_minutes: 25
  reward_cents: 400          # $4.00 USD per participant
  completion_code: "GD9_COMPLETE"
  device_compatibility: ["desktop", "mobile", "tablet"]

# ── Recruitment targets ──
recruitment:
  total_participants: 1000
  max_budget_usd: 6000       # Hard budget cap including Prolific fees

# ── Dimensions to optimize ──
dimensions:
  # Each dimension has a name, benchmark source, and Prolific screener mapping
  - name: "country"
    benchmark: "gri:benchmark_country_gender_age"  # or path to custom CSV
    prolific_filter_id: "current-country-of-residence"
    # value_mapping discovered from API or provided explicitly
    isolate: true             # Each unique value gets its own study
    grouping_hierarchy:       # For small strata, group by these levels
      - "region"
      - "continent"

  - name: "gender"
    prolific_filter_id: "sex"
    isolate: false            # Handled via quotas within studies
    value_mapping:
      "Male": "1"
      "Female": "2"

  - name: "age_group"
    prolific_filter_id: "age"
    filter_type: "range"
    isolate: false
    value_mapping:
      "18-25": {"lower": 18, "upper": 25}
      "26-35": {"lower": 26, "upper": 35}
      "36-45": {"lower": 36, "upper": 45}
      "46-55": {"lower": 46, "upper": 55}
      "56-65": {"lower": 56, "upper": 65}
      "65+":   {"lower": 65, "upper": 100}

# ── Optimization settings ──
optimization:
  strategy: "proportional"    # "proportional", "strategic", "neyman"
  min_per_study: 5            # Below this, group strata together
  max_concurrent_studies: 50

# ── Constraints ──
constraints:
  # Cap any single stratum at this % of total
  max_stratum_proportion: 0.25
  # Exclude specific strata values
  exclude: []
  # Prioritize specific strata values
  priority: []

# ── Monitoring ──
monitoring:
  update_interval_hours: 24   # How often to check progress and create new studies
  stall_threshold_hours: 48   # A study with no completions for this long is "stalled"
  max_waves: 5                # Maximum number of create cycles

# ── Prolific credentials ──
prolific:
  api_token_env: "PROLIFIC_API_TOKEN"
  workspace_id: "..."
```

**For simpler use cases**, defaults handle most of this. A minimal config might be:

```yaml
survey:
  external_url: "https://example.com/survey?pid={{%PROLIFIC_PID%}}"
  title: "My Survey"
  reward_cents: 300
  estimated_minutes: 15
  completion_code: "DONE"

recruitment:
  total_participants: 500

# Use GRI defaults: optimize Country × Gender × Age
# with standard benchmark data and default Prolific mappings
```

---

### Open Questions

#### Product / Scope

1. **How much automation?** Should it auto-publish studies, or create drafts for human review before publishing? The financial implications of auto-publishing are significant. Likely: drafts by default, `--auto-publish` flag for experienced users.

2. **Budget model**: Fixed total budget? Or fixed per-participant reward with flexible total? How to handle Prolific's fee structure (33-43% markup)?

3. **Multi-wave support**: Should it support creating follow-up waves that block previous participants from prior survey rounds (e.g., GD8 participants blocked from GD9)?

4. **LLM-assisted mapping**: For new dimension types, an LLM with access to the Prolific filter catalog could auto-generate the `screener_mappings` config. Should this be a built-in feature or a separate utility?

#### Technical

5. **Feasibility discovery**: Prolific's API has no documented endpoint for "how many participants match these filters." Options:
   - Create test/draft studies and check if eligible count is returned?
   - Learn feasibility empirically from recruitment speed (first wave acts as discovery)?
   - Maintain a community-contributed feasibility database?
   - Contact Prolific about undocumented or partner-only endpoints?

6. **Filter ID discovery**: The exact Prolific filter IDs and choice values must be discovered via `GET /api/v1/filters/`. This needs to be done once and cached, then the mapping between GRI dimension values and Prolific choice IDs must be established (likely with some manual curation or LLM assistance for country name matching).

7. **Quota mechanics**: Prolific supports quota strata (up to 120) within a single study. How exactly do quotas interact with the study completion lifecycle? If a study has 10 quota cells and 9 fill but 1 stalls, does the study stay open? This affects whether we should use quotas or fully separate studies for non-isolation dimensions.

8. **Race conditions**: Between polling study progress and creating new studies, participants may complete. This could lead to slight over-recruitment. Acceptable if small; could mitigate by slightly under-allocating each wave (e.g., 90% of calculated target) and catching up in the next wave.

9. **Completion code coordination**: All studies for the same survey use the same external URL but different Prolific study IDs. The survey platform needs to handle multiple Prolific study IDs pointing to the same survey instrument.

#### GRI-Specific

10. **Benchmark flexibility**: The tool should support both GRI's pre-built benchmarks *and* custom user-provided benchmarks (a CSV with strata columns + `population_proportion`). This enables use cases beyond global population representativeness.

11. **Simplified benchmarks**: With 2,699 strata in Country × Gender × Age, most have tiny proportions and zero Prolific participants. The allocation algorithm must apply a sensible threshold (e.g., only allocate to strata with benchmark proportion > 1/N where N is total sample size).

12. **Conflicting dimensions**: If the user wants to independently optimize Country GRI AND Religion GRI, the optimal allocations may conflict. The tool should either optimize a single combined dimension (Country × Religion) or let the user prioritize dimensions with weights.

---

### Challenges

1. **Prolific pool limitations**: Prolific has ~200,000+ active participants across ~38 countries. Many countries in the GRI benchmark have zero Prolific participants. The system must gracefully handle infeasibility — recruit what's available, report what couldn't be achieved, and reallocate budget to the next-best strata.

2. **Cost**: Platform fees are 33-43% on top of participant rewards. A 1000-participant globally representative study at $4/person could cost $5,500-6,500 total. Targeting small pools may require higher rewards.

3. **Time**: Studies targeting narrow demographic cells recruit slowly. The update cycle must be patient enough to let studies fill but responsive enough to reallocate when stalled.

4. **The "last mile" problem**: Getting from GRI 0.7 to 0.8 is much harder than 0.5 to 0.7, because it requires filling increasingly rare and hard-to-recruit strata. Diminishing returns per dollar spent.

5. **Published studies cannot be modified** — only `total_available_places` can be increased. Filters, quotas, rewards, etc. are locked after publishing. All "adaptation" happens by creating net-new studies at each update interval.

6. **Not all dimensions are targetable**: Some GRI dimensions (e.g., urban/rural) have no Prolific screener equivalent. The tool should clearly distinguish between targetable and non-targetable dimensions, and focus optimization resources on targetable ones.

---

### Success Metrics

- **Primary**: GRI score of the final recruited sample across target dimensions
- **Secondary**:
  - Diversity score (coverage of demographic cells)
  - % of max possible GRI achieved (given sample size and Prolific pool constraints)
  - Cost efficiency (GRI per dollar spent)
  - Time to completion
  - Number of studies created / number of update waves needed

---

### Relationship to GRI Repo

This tool depends on the `gri` library for:
- Benchmark data (`data/processed/benchmark_*.csv`)
- GRI calculation (`calculate_gri()`)
- Optimal allocation (`optimal_allocation()`)
- Segment deviation analysis (`calculate_segment_deviations()`)
- Region/continent grouping hierarchies (`config/regions.yaml`)
- Monte Carlo simulation (`monte_carlo_max_scores()`)

It should import `gri` as a dependency (pip installable or git submodule), not duplicate the code. Users can also provide their own benchmark data without using GRI's pre-built files.
