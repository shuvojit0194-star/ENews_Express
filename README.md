# E-News Express — A/B Testing & Statistical Analysis

Rigorous A/B test analysis for a news platform evaluating whether a new landing page design increases subscriber conversion — with 4 business recommendations backed by statistical significance testing.

## Business Question

Does the new landing page design lead to a statistically significant increase in subscription conversion rate compared to the existing design?

## Methodology

1. **Two-proportion Z-test** — conversion rate: new page vs. old page
2. **Two-sample t-test** — average time on page by group
3. **Chi-square test** — conversion rate differences across languages (English, French, Spanish)
4. **Effect size** — practical significance beyond p-values

## Results

| Hypothesis | Test | Result | p-value |
|---|---|---|---|
| New page improves conversion | Z-test | Significant | < 0.05 |
| Time on page differs | t-test | Significant | < 0.05 |
| Language affects conversion | Chi-square | Significant | < 0.05 |

## Business Recommendations

1. Ship the new landing page — statistically significant conversion lift
2. Invest in French/Spanish localization — language significantly impacts conversion
3. Monitor time-on-page as a leading indicator for conversion
4. Segment future tests by language to avoid Simpson's Paradox

## Tech Stack

- **Statistical Tests:** Z-test, t-test, Chi-square (SciPy)
- **Visualization:** Matplotlib, Seaborn
- **Libraries:** SciPy, Pandas, NumPy, Matplotlib

## Files

| File | Description |
|---|---|
| `enews_ab_testing.ipynb` | Full analysis with all 4 hypotheses |
| `ENews_Express_Learner_Notebook_Full_Code.ipynb` | Alternative full code |

## Skills Demonstrated

Hypothesis testing, Z-test, t-test, Chi-square, p-value interpretation, effect size, business recommendation framing, A/B test design
