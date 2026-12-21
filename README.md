# Cookie Cats A/B Testing Analysis

Evaluated shifting the mobile game level gate from `gate_30` (control) to `gate_40` (treatment) across 90,189 players.

- **Recommendation:** Hold / Do Not Ship `gate_40`.
- **Assignment check (SRM):** Uneven split (`gate_40`: 45,489 vs. `gate_30`: 44,700; chi2 = 6.9024, p = 0.0086).
- **Engagement skew:** `sum_gamerounds` is right-skewed (medians ~16–17, max 49,854, 3,994 zero-round users).
- **Retention:** Day-1 is not significantly different (44.23% vs. 44.82%, p = 0.0744); Day-7 drops significantly (18.20% vs. 19.02%, -0.82 pp, 95% CI [-1.33, -0.31], p = 0.0016).

![Retention Comparison](retention_comparison.png)

## About Me

Hi, I'm **Afroj Ahmad Khan**, an aspiring Data Analyst who enjoys building data pipelines, writing performant SQL, and turning data into business insights.

This project is part of my portfolio, showcasing the Pandas skills essential for data analyst roles.
