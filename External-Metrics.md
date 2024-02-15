# External Metrics for Comparing Clustering Solutions

Clustering solutions often vary depending on the applied assumptions, therefore, it is important to consider how similar clustering solutions. A common method for doing so when the "true" labels are unknown is to use external metrics to understand how well clustering solutions match-up. A broad range of clustering metrics exist but for this UI we focus on 4 specific measures including the Rand-index, Adjusted Rand-index, normalized mutual information, and adjusted mutual information scores. 

### External Metrics

#### Mutual Information Score (not available) 

$$MI(U,V) = \sum_{i=1}^{\lvert U \rvert} \sum_{j=1}^{\lvert V \rvert} \frac{\lvert U_i \cap V_i \rvert}{N} log\frac{N \lvert U_i \cap V_i \rvert}{\lvert U_i\rvert \lvert V_i \rvert}$$


#### Normalized Mutual Information Score
- Normalizing the score above based upon the 'arithmetic' mean ([docs](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.normalized_mutual_info_score.html)).

#### Adjusted Mutual Information Score
- Adjusts the mutual information score for random chance ([docs](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_mutual_info_score.html#sklearn.metrics.adjusted_mutual_info_score)).


#### Rand-Index ([docs](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.rand_score.html#sklearn.metrics.rand_score))
$$RI(Y,Y') = \frac{ [\binom{N}{2} - [\frac{1}{2}({\sum_i(\sum_j n_{ij})^2  + \sum_j(\sum_i n_{ij})^2  - \sum \sum n_{ij}^2)}]}{\binom{N}{2}}$$

#### Adjusted Rand-Index ([docs](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html#sklearn.metrics.adjusted_rand_score))
- Adjusts the function directly above for random chance. 