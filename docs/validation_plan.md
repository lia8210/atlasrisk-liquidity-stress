# AtlasRisk Validation Plan

**Model:** AtlasRisk — Liquidity Stress Testing & Risk Committee Pack Generator  
**Version:** 0.1  
**Owner:** Lia Harutyunyan  
**Last Updated:** 2026-01-04  

---

## 1) Validation Objectives
1. **Mathematical correctness:** cashflow ladder and cumulative gap are computed correctly.
2. **Behavioral sanity:** stress severity moves outputs in expected directions.
3. **Reproducibility:** identical run inputs produce identical outputs.
4. **Auditability:** each run has recorded parameters + metadata + outputs.
5. **Robustness:** outputs are not brittle to minor perturbations; sensitivity is explainable.

---

## 2) Automated Test Suite (pytest)

### A) Accounting / reconciliation checks
**Goal:** prevent broken inputs from producing misleading results.
- Required columns present; correct types.
- No negative balances where impossible.
- Bucket allocations sum to total exposure.
- Balance sheet reconciliation (assets vs liabilities + equity proxy if modeled).

**Pass criteria:** model refuses to run (or flags) invalid inputs.

---

### B) Cashflow ladder correctness
**Goal:** confirm ladder math is correct.
- Gap ladder cumulative logic:  
  \[
  C_t = B_0 + \sum_{i \le t}(I_i - O_i)
  \]
- Survival horizon = first bucket/day where cumulative liquidity becomes negative.

**Pass criteria:** hand-check toy examples match computed outputs.

---

### C) Monotonic sanity checks (core “risk logic”)
These tests verify the model behaves logically.

1) **Runoff monotonicity**
- If retail runoff increases (all else equal), then:
  - HQLA unchanged or lower,
  - LCR proxy does not increase,
  - survival horizon does not increase.

2) **Haircut monotonicity**
- If HQLA haircut increases (all else equal), then:
  - HQLA decreases,
  - LCR proxy does not increase,
  - survival horizon does not increase.

3) **Inflow cap monotonicity**
- If inflow cap decreases (all else equal), then:
  - allowable inflows do not increase,
  - LCR proxy does not increase.

**Pass criteria:** monotonic relationships hold in unit tests.

---

### D) Scenario ordering checks
**Goal:** ensure scenarios have intuitive severity ordering.
Example: Severe scenario should not systematically produce better metrics than Base scenario.

**Pass criteria:** for a defined scenario library, key metrics follow expected ordering:
- LCR proxy (Severe) ≤ LCR proxy (Base)
- Survival horizon (Severe) ≤ Survival horizon (Base)

---

### E) Monte Carlo reproducibility checks
**Goal:** ensure stochastic runs are stable and reproducible.
- Same seed + same distributions → same percentile outputs.

**Pass criteria:** percentiles match within tolerance.

---

### F) Correlation tail-worsening check (advanced)
**Goal:** verify correlated stresses worsen tail outcomes vs independent draws.
- Correlated shocks should produce lower P5 outcomes than independent shocks, holding marginals fixed.

**Pass criteria:** P5(LCR) correlated ≤ P5(LCR) independent (and similarly for horizon).

---

## 3) Manual Validation (review + spot checks)
- Construct a small toy balance sheet and compute a 2-bucket case by hand.
- Compare hand results to code.
- Review output tables for plausibility under each scenario.

---

## 4) Data Quality Controls (generated per run)
The model generates a data quality report that includes:
- schema validity
- missingness
- outliers / invalid values
- reconciliation checks

---

## 5) Acceptance Criteria (“Definition of Done”)
A release is considered valid when:
- CI pipeline is green (tests + lint pass).
- Data quality report is produced for each run.
- Scenario ordering checks pass.
- Model card + assumptions register + change log are updated.
- Outputs are reproducible given seed + parameters.
