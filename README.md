# Network Meta-Analysis: SGLT2 Inhibitors vs. GLP-1 Receptor Agonists on MACE

A reproducible network meta-analysis in R/Quarto, indirectly comparing two drug classes never tested head-to-head — and a documented methodological self-correction along the way.

## Summary

SGLT2 inhibitors and GLP-1 receptor agonists have each shown cardiovascular benefit versus placebo, but no randomized trial has compared them directly on major adverse cardiovascular events (MACE). This network meta-analysis triangulates evidence from four SGLT2i and four GLP-1RA placebo-controlled trials through their shared comparator to produce an indirect estimate.

**Result:** No statistically significant difference between the two drug classes (HR 0.94, 95% CI 0.86–1.04), though the point estimate modestly favors SGLT2i.

## A methodological correction, documented

An earlier version of this analysis inadvertently combined SGLT2i trials' heart-failure-hospitalization outcome with GLP-1RA trials' MACE outcome — different endpoints entirely — producing an apparent ~19% SGLT2i advantage. Rebuilding the network with **MACE consistently applied across both drug classes** changed the substantive conclusion to no significant difference. This is retained in the report as a worked example: violating NMA's outcome-consistency requirement can produce a confidently wrong answer, not just a less precise one.

## Methods

- Network meta-analysis (`netmeta`), random-effects, log-scale pooling, placebo as reference
- Star-topology network (both drug classes connect only through placebo — no direct head-to-head trial exists)
- Heterogeneity and consistency diagnostics reported; consistency between direct and indirect evidence could not be empirically tested due to the network's star topology (zero closed loops), a structural limitation disclosed explicitly

## Files
- `sglt2_glp1_nma_report.qmd` / `.html`

## Key limitation
The indirect estimate rests on an untestable transitivity assumption — that SGLT2i and GLP-1RA trial populations are similar enough (baseline risk, era, background therapy) to combine through placebo. Trial populations differ meaningfully (e.g., EMPA-REG ~99% established CVD vs. lower proportions in some GLP-1RA trials), a plausible transitivity concern not captured by any reported diagnostic.

## Companion work
[SGLT2i meta-analysis](https://github.com/Said-Adjao/sglt2-hf-meta-analysis) · [SGLT2i cost-effectiveness model](https://github.com/Said-Adjao/sglt2-cost-effectiveness) · [SGLT2i budget impact analysis](https://github.com/Said-Adjao/sglt2-budget-impact)

## Tools
R · `netmeta` · `tidyverse` · Quarto

---
*Author: Said Adjao*
