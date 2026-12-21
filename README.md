# Cookie Cats A/B Testing Analysis

Evaluated shifting the mobile game level gate from `gate_30` (control) to `gate_40` (treatment) across **90,189 players** to measure retention impact and assignment integrity.

## Recommendation
**Hold / Do Not Ship `gate_40`.** Keep the gate at `gate_30` until engineering investigates the assignment/logging imbalance and tests alternative progression designs.

## Key Findings
- **Sample Ratio Mismatch (SRM):** Uneven split (`gate_40`: 45,489 vs. `gate_30`: 44,700; $\chi^2 = 6.9024, p = 0.0086$), flagging a potential tracking or randomization caveat.
- **Engagement Skew:** `sum_gamerounds` is heavily right-skewed (medians ~16–17, max 49,854, 3,994 zero-round users), making proportion tests and medians safer than raw means.
- **Day-1 Retention:** No statistically significant difference (`44.23%` vs. `44.82%`, $p = 0.0744$).
- **Day-7 Retention:** Statistically significant drop in `gate_40` (`18.20%` vs. `19.02%`, **-0.82 pp**, 95% CI `[-1.33, -0.31]`, $p = 0.0016$).

## Visual Summary
![Retention Comparison](retention_comparison.png)

## Repository Contents
- `cookie_cats_ab_test.ipynb` — End-to-end data hygiene, SRM check, skew audit, two-proportion z-tests, confidence intervals, and visualization.
- `retention_comparison.png` — Side-by-side retention chart exported from the notebook.
- `.gitignore` — Excludes local checkpoints and raw CSV files.

## About Me

Hi, I'm **Afroj Ahmad Khan**, an aspiring Data Analyst who enjoys building data pipelines, writing performant SQL, and turning data into business insights.

This project is part of my portfolio, showcasing the Pandas skills essential for data analyst roles.
