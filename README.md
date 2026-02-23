# 27 - TTN Analysis

## Overview
**Comprehensive TTN portfolio analysis across multiple global markets**, with LaTeX paper source, JSON results storage, and supporting visualizations. Aggregates and compares TTN portfolio performance across S&P 500, DAX40, and Nikkei 225.

## Directory Structure
```
TTN_Analysis/
├── SP500/                    - S&P 500 analysis results
├── DAX40/                    - German DAX40 analysis results
├── NIKKEI225/                - Japanese Nikkei 225 results
├── ttn_portfolio_paper.tex   - LaTeX paper source
├── all_results.json          - Aggregated results across markets
└── rotor_discretization.png  - Rotor angle discretization diagram
```

## Files
| File | Description |
|------|-------------|
| `ttn_portfolio_paper.tex` | LaTeX source for the TTN portfolio paper |
| `all_results.json` | JSON database of TTN results per market (~8.9 KB) |
| `rotor_discretization.png` | Diagram of rotor angle discretization scheme |

## Contents

### `all_results.json`
Stores structured results for each market:
- Portfolio weights (TTN vs. Markowitz vs. HRP)
- Sharpe ratios and returns
- Convergence metrics
- Temperature sweep outcomes

### `ttn_portfolio_paper.tex`
LaTeX source covering:
- Theoretical framework for TTN quantum rotor portfolios
- Empirical validation across S&P 500, DAX40, Nikkei 225
- Comparison with classical benchmarks

### Per-Market Subdirectories
Each market folder contains:
- PNG plots: correlation heatmaps, dendrograms, Poincaré embeddings, weight comparisons
- JSON results files

## Related Folders
- Implementation: folder 26 (TTN Quantum Rotor Portfolio)
- Global extension: folder 30
- PINN enhancement: folder 33
