### Checking data normality

A common practice when performing metabolomics analysis is to log-transform (base-10) and auto-scaling as known as z-score or standard scaling. This practice is important when applying t-tests, and ANOVA to understand dysregulation of specific metabolites. Thus, to ensure that users can also verify the normality of the data prior to performing clustering analysis the following functionality is provided. 

#### Transformations Options
- Log-10 transformation
- square-root transformation
- cube-root transformation

#### Data Scaling Options
- Mean Centering
- Auto Scaling
- Pareto Scaling
- Range Scaling







However, when clustering the user is often interested in normalizing the data to a consistent scale without 