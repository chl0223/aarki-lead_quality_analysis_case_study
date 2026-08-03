# Digital Marketing Analytics Case Study: Lead-Generation Segmentation & Tiered Pricing

**Tools:** Python, Jupyter, Tableau
**Type:** Independent case study
**Date:** July 2026

## Overview

Analyzed user acquisition and lead-generation data to identify high-value customer
segments and design a tiered pricing strategy grounded in statistically validated
segment-level trends.

## Problem

Ad-driven lead generation campaigns often price uniformly across a heterogeneous
user base, leaving revenue on the table from high-intent segments and overpaying
to acquire low-value ones. The goal of this case study was to determine whether
statistically distinct user segments existed in the acquisition data, and if so,
to translate that signal into an actionable pricing structure.

## Methodology

- **Data preparation:** Cleaned and structured raw acquisition/lead data for
  segment-level analysis.
- **Chi-square tests of independence:** Tested for statistically significant
  association between user segment and conversion outcome.
- **Cochran-Armitage trend test:** Assessed whether conversion likelihood moved
  in a consistent directional trend across ordered segment tiers (rather than
  just differing arbitrarily), which is the key evidence needed to justify a
  *tiered* — rather than flat — pricing structure.
- **Segment profiling:** Characterized each statistically distinct segment by
  behavioral and acquisition-channel attributes.

## Key Findings

- Identified statistically significant differences in conversion behavior across
  user segments (chi-square).
- Confirmed a significant monotonic trend in conversion likelihood across ordered
  segment tiers (Cochran-Armitage), supporting a tiered rather than uniform
  pricing approach.
- Highest-value segments showed meaningfully higher conversion propensity,
  indicating acquisition spend was under-optimized for this group under a flat
  pricing model.

## Recommendation

Proposed a tiered pricing strategy aligned to the validated segment structure —
charging a premium for acquisition in high-conversion-propensity segments and a
lower rate for lower-propensity segments — with the goal of improving overall
acquisition ROI without increasing total spend.

## Deliverables

- Jupyter notebook with full statistical analysis and segmentation logic
- CSV exports for Tableau visualization
- Strategy deck summarizing findings and business implications for a
  non-technical stakeholder audience

## Skills Demonstrated

`Statistical Hypothesis Testing` `Segmentation Analysis` `Pricing Strategy`
`Python (pandas, scipy)` `Tableau` `Stakeholder Communication`

---

*Note: This case study was conducted independently as an applied analytics
exercise, using publicly available/synthetic marketing data structured to
reflect a real-world lead-generation pricing problem.*
