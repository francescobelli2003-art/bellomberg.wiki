<!-- Generated from the canonical handbook; edit the source guide and regenerate. -->
[Canonical source](../blob/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/guide/pages/07-factor-lab.md) · Bellomberg 0.8.0

# F7 — Factor Lab

[Handbook](Home) · [Previous: F6](Page-06-Fundamentals) · [Next: F8](Page-08-Monte-Carlo)

![F7 Factor Lab: Factors — English DEMO screenshot](../raw/3fbfb85fd2b08204058766a6f3f3eb91a353a6e6/docs/assets/screenshots/factor-lab-en.png)

*English app screenshot with invented DEMO data. Analytics and histories are
authored synthetic snapshots, not results measured on a real account.*

Investigate exposures shared by holdings that may look diversified by name.
Factor Lab combines portfolio risk measures, estimated factor exposures and
reconciliation views. These are statistical descriptions of available data.

## Use it
1. Check the sample window, coverage and source status before comparing factors.
2. Review portfolio-level risk and the contribution or loading views.
3. Inspect the reconciliation of beta estimates where provided; estimates from
   different windows or methods need not agree.
4. Compare the available longer-period view with the current book. A current
   portfolio reconstructed through history is different from your actual traded
   portfolio over that time.
5. Use the result to formulate a scenario in [Monte Carlo](Page-08-Monte-Carlo) or
   a question for the Quant desk in [Agent Chat](Page-11-Agent-Chat).

## Read the result
A loading measures a relationship in the estimation sample. It is not a fixed
property of a company, a causal explanation or a prediction that a factor will
pay off. Thin histories, missing returns and correlated factors reduce the
strength of an interpretation.

Fund or holding-company exposures depend on the underlying metadata and its
coverage. Do not assume universal look-through to every underlying asset.
Inspect currency, concentration and direct holdings alongside estimated factors.

If reconciliation fails or an estimate is unavailable, preserve that uncertainty.
Do not sum incompatible measures merely because they are displayed on the same
page. Use [Performance](Page-02-Performance) for realised portfolio history.
