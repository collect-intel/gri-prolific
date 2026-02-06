# gri-prolific

Automated representative recruitment for Prolific studies, optimized by the [Global Representativeness Index (GRI)](https://github.com/collect-intel/gri).

## What This Does

Takes a survey template and a target sample size, then creates and manages Prolific studies to recruit a maximally representative global sample. Instead of one study that recruits whoever is available, this system:

1. **Calculates** optimal participant allocation across demographic cells (country, age, gender) using GRI benchmark data
2. **Creates** targeted Prolific studies with appropriate demographic screeners
3. **Monitors** recruitment progress across all studies
4. **Rebalances** when recruitment falls short in specific cells — creating new studies that maximize GRI given what's already been recruited

## Status

Early planning stage. See [STRATEGY.md](STRATEGY.md) for the design approach and [PROJECT_PLAN.md](PROJECT_PLAN.md) for the implementation roadmap.

## Quick Start

```bash
# Install
pip install -e .

# Set your Prolific API token
export PROLIFIC_API_TOKEN="your-token-here"

# Generate an allocation plan
gri-prolific plan --config study_config.yaml

# Review and launch studies
gri-prolific launch --config study_config.yaml --dry-run  # preview first
gri-prolific launch --config study_config.yaml             # create studies

# Monitor progress
gri-prolific status
gri-prolific monitor  # continuous monitoring

# Rebalance when needed
gri-prolific rebalance
```

## Requirements

- Python 3.10+
- Prolific researcher account with API access
- [gri](https://github.com/collect-intel/gri) library (for benchmark data and GRI calculations)
