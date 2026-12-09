# U.S. College Tuition Analysis

**Wendy Xu | UW–Madison | STAT 240 | Spring 2026**

Portfolio summary of a collaborative undergraduate statistical research project.

## Research question

Do public and private U.S. institutions differ in average in-state and out-of-state tuition?

## Data and methodology

- Source: [U.S. Department of Education College Scorecard](https://collegescorecard.ed.gov/data/).
- 6,322 institution records; 3,662 complete cases (1,689 public and 1,973 private).
- R, tidyverse, data cleaning, boxplots, and Welch two-sample t-tests.
- Private nonprofit and for-profit institutions are combined.

## Results

| Annual tuition | Public | Private | Difference (private − public) | 95% CI for difference |
| --- | ---: | ---: | ---: | ---: |
| In-state | $6,633.55 | $27,273.66 | $20,640.11 | $19,869.30–$21,410.92 |
| Out-of-state | $14,108.60 | $27,328.37 | $13,219.77 | $12,355.31–$14,084.23 |

Both Welch tests report p < 2.2e-16. Results were independently checked against the supplied dataset for this portfolio summary.

## Limitations

Tuition is not net cost after financial aid. Geography, institution size, and selectivity were not controlled for. The comparisons are descriptive, not causal.

## Attribution

This is a team project completed in April 2026. The findings represent the group's work. This public summary does not claim sole authorship. The complete group report and source are retained separately pending confirmation of sharing permissions.
