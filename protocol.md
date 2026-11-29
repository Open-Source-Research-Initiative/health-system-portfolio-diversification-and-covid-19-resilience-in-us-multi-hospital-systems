# Draft research plan

## Feasibility first

Use the 2018 AHRQ Compendium to define a proposed cohort of systems with at least two acute-care hospitals. Freeze membership for the primary cohort so acquisitions or divestitures during the pandemic do not redefine baseline exposure. Audit later membership as a sensitivity analysis if the study proceeds.

The [first feasibility issue](https://github.com/Open-Source-Research-Initiative/health-system-portfolio-diversification-and-covid-19-resilience-in-us-multi-hospital-systems/issues/1) proposes linking hospitals by CMS Certification Number (CCN) to HCRIS and HHS records. The audit should report source-specific facility matches, coverage by system and period, and losses from missing or ambiguous links. A hospital that links to a source can still lack usable financial years or reporting weeks. Set coverage criteria and exception rules with the human lead before using pilot results to select measures.

## Proposed measures

| Construct | Candidate measure | Design question |
| --- | --- | --- |
| Geographic diversification | One minus the Herfindahl–Hirschman Index of baseline bed shares by market, with entropy as a sensitivity measure | Define the market and check whether results depend on bed weighting and very large systems. |
| Other portfolio dimensions | Separate measures of service mix, facility mix, payer mix, or revenue mix as sources permit | Audit category definitions and denominators before treating cost centers or utilization as portfolio shares. |
| Financial shock and recovery | Annual operating and total margins relative to a proposed 2016–2019 baseline | Address non-calendar fiscal years. Show observed margins and, where accounting permits, margins after removing identifiable relief from the appropriate line items. |
| Operational strain and recovery | Staffed-bed and ICU occupancy, peak strain, and post-wave normalization within the HHS observation window | Analyze numerator and denominator coverage together. Treat small-cell suppression and missing weeks explicitly. |

## Candidate analysis after feasibility review

For financial outcomes, assess a system-level longitudinal model with year interactions for baseline diversification, system and year effects, and pre-pandemic trend assessment. Consider 2020–2021 the acute shock period, 2022 the adaptation period, and 2023–2024 the recovery period. The HHS series supports within-pandemic comparisons. Use a separate design for those outcomes because the facility-week series lacks a pre-pandemic baseline.

Distinguish baseline diversification from size, ownership, market concentration, and vertical integration. Assess whether broad portfolios are associated with smoother strain when local outbreaks peak at different times. This mechanism test would require a documented source for local burden and a separate audit of geographic alignment. Record how government relief enters each financial comparison and account for fiscal-year timing, changes in membership, and selective reporting. Interpret estimates as associations.

Confirm the human lead, document a focused related-work search, and agree on cohort definitions, measures, and eligibility rules before preregistering or estimating outcome models. The literature gap and feasibility conclusions in the supplied scoping report remain preliminary.

## Dated changes

2026-11-29 — Initial planning draft based on the supplied scoping report. No pilot results informed this version.
