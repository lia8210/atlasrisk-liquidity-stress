# AtlasRisk Model Card

**Model Name:** AtlasRisk — Liquidity Stress Testing & Risk Committee Pack Generator  
**Version:** 0.1  
**Owner:** Lia Harutyunyan  
**Last Updated:** 2026-01-04  

---

## 1) Purpose (Why this exists)
AtlasRisk is a prototype liquidity risk analytics tool that estimates short-term liquidity resilience under stress.
It produces regulatory-style **proxy** metrics and an executive-ready **risk committee pack**.

This project is designed to demonstrate:
- liquidity stress testing logic (cashflow ladder + survival horizon),
- scenario design (idiosyncratic, market-wide, combined),
- professional risk reporting (metrics + breaches + narrative),
- model governance (assumptions, validation plan, audit trail).

---

## 2) Intended Users (Who would use this)
- Risk analysts / liquidity risk teams (conceptual prototype)
- Hiring managers evaluating quantitative finance + engineering skill
- The author (portfolio project)

---

## 3) Scope (What is included vs excluded)
### In scope (v0.1)
- Synthetic (calibrated) balance sheet and maturity-bucket cashflow ladder
- Stress scenario library (runoff, haircuts, inflow caps)
- Metrics:
  - Liquidity gap ladder (cumulative net cash position by bucket)
  - Survival horizon (time to liquidity depletion under stress)
  - LCR proxy (HQLA / 30-day net stressed outflows)
  - NSFR proxy (ASF / RSF, simplified)
  - Funding concentration indicators
- Threshold-based limit checks (breaches + warnings)
- Run audit trail (scenario + parameters + timestamp + seed + git commit hash)
- Automated Risk Committee Pack PDF generation

### Out of scope (v0.1)
- Exact regulatory LCR/NSFR calculations (this project uses simplified proxies)
- Direct integration with bank treasury systems / real-time data feeds
- Full modeling of intraday liquidity, collateral optimization, or derivatives margining

---

## 4) Inputs (What the model consumes)
- Balance sheet categories (synthetic, calibrated to public disclosures at a high level)
- Maturity bucket mapping (e.g., O/N, 2–7d, 8–30d, 31–90d, 90d+)
- Scenario assumptions:
  - deposit runoff rates (retail vs wholesale)
  - haircuts on HQLA-eligible assets
  - inflow caps / inflow reliability adjustments
  - (optional later) funding cost shocks

---

## 5) Outputs (What the model produces)
Primary outputs:
- Scenario-by-scenario metrics table (LCR proxy, NSFR proxy, survival horizon)
- Liquidity gap ladder / cumulative liquidity position across buckets
- Breach flags (based on configurable thresholds)
- Risk Committee Pack PDF containing executive summary + charts + driver commentary

Secondary outputs:
- Data quality report (schema checks, missingness, reconciliation)
- Run metadata file (scenario, parameters, seed, timestamp, commit hash)

---

## 6) Key Assumptions (Initial)
A complete list is maintained in `docs/assumptions_register.csv`. Examples:
- Runoff and haircut assumptions represent stress severity and are scenario-defined.
- Inflows may be capped under stress to reflect uncertainty of receipts.
- Maturity buckets approximate timing of cash movements (not exact daily flows).

---

## 7) Limitations (What not to over-claim)
- Uses synthetic data; calibration is approximate and disclosure-based.
- Simplified runoff/haircut logic may not capture all real-world liquidity dynamics.
- Proxy metrics are for educational/prototype purposes and are not regulatory outputs.
- Results are sensitive to assumptions; therefore sensitivity analysis is required.

---

## 8) Controls & Governance (How we keep it trustworthy)
- Input validation: schema/type checks, non-negativity, reconciliation checks
- Unit tests: invariants + monotonic sanity checks (defined in `docs/validation_plan.md`)
- CI: automated tests run on each commit (GitHub Actions)
- Audit trail: each run saves inputs/parameters/seed/commit hash + outputs
- Versioning: changes recorded in `docs/change_log.md`

---

## 9) Planned Enhancements
- Filings-lite calibration appendix using public disclosures
- Monte Carlo stress engine with correlated shocks
- Streamlit dashboard for scenario exploration and report export
