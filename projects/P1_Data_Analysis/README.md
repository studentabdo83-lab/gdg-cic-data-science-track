# Mini Project · Titanic survival by sex and passenger class

**Question:** Among Titanic passengers, how did observed survival rates differ by sex and passenger class?
**Data:** Titanic passengers — https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv (not uploaded) · 891 × 15 after cleaning
**Method:** five checks → cleaning log (kept duplicate-looking rows because there is no passenger ID; retained records complete for the question) → grouped survival rates → 3 charts → 95% bootstrap interval for female survival rate

## Insights
1. Women survived at a higher observed rate than men: 74.2% vs 18.9%. This is observational and may reflect other differences between groups.
2. Survival rates were 63.0% in first class, 47.3% in second, and 24.2% in third. Group composition differs, so this is not a causal estimate.
3. The female survival-rate 95% bootstrap interval was [69.4%, 79.0%] (5,000 resamples, seed 42); it does not account for confounding or dataset bias.

**Authors:** Abdelrahman Zayan · GDG on Campus CIC Data Science track
