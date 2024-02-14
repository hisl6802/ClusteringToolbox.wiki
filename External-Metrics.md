# External Metrics for Comparing Clustering Solutions

Clustering solutions often vary depending on the applied assumptions, therefore, it is important to consider how similar clustering solutions. A common method for doing so when the "true" labels are unknown is to use external metrics to understand how well clustering solutions match-up. A broad range of clustering metrics exist but for this UI we focus on 4 specific measures including the Rand-index, Adjusted Rand-index, normalized mutual information, and adjusted mutual information scores. 

### External Metrics

#### Rand-Index
^{\lvert U \rvert}
^{\lvert V \rvert}^2
$MI(U,V) = \sum^2_{i=1}^2 \sum_{j=1} \frac{\lvert U_i \cap V_i \rvert}{N} log\frac{N \lvert U_i \cap V_i \rvert}{\lvert U_i\rvert \lvert V_i \rvert}$
