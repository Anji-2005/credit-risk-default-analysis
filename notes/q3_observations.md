# Q3 Observations — Natural Types of Defaulters

## 1. Research Question

Q3 asks whether firms form useful behavioral groupings based on reported amount scale, persistence, creditor breadth, and amount trend. This is exploratory segmentation, not supervised prediction or causal classification.

## 2. Clustering Sample

The project contains **825 firms**. Clustering requires at least three observed quarters so that an ordered trend can be estimated. This retains **680 firms (82.4%)** and excludes **145 (17.6%)**. Cluster conclusions therefore do not automatically extend to short-history firms.

## 3. Features Used

Five behavioral inputs define the primary clusters: log total reported amount and log mean quarterly amount for amount scale; quarters present for persistence; lifetime unique creditors for creditor breadth; and the slope of log reported amount over ordered observations for trend. BG status is deliberately excluded from primary clustering and examined afterward. Maximum and average concurrent creditor counts are descriptive rather than additional clustering inputs because they overlap strongly with creditor breadth.

## 4. Preprocessing

Positive-skew amount measures are transformed with `log1p`. All five inputs are standardized to mean zero and unit variance before Euclidean-distance K-Means. The trend is estimated only for firms meeting the three-quarter history rule. A fixed random seed and 20 initializations make the primary solution reproducible.

## 5. Choosing the Number of Clusters

Solutions from k=2 to k=8 are compared using inertia, silhouette, Calinski–Harabasz, Davies–Bouldin, and cluster sizes. k=2 has the highest silhouette (**0.370**) and Calinski–Harabasz score (**316.5**) among the tested values, with Davies–Bouldin **1.236** and balanced-enough sizes of 500 and 180. k=3 has silhouette 0.234; higher-k silhouettes remain between 0.263 and 0.277 and eventually produce clusters as small as four firms. k=2 is therefore the most defensible broad segmentation tested, not an objectively true number of firm types.

## 6. Selected Cluster Solution

| Cluster | Descriptive name | Firms | Share | Median total reported amount | Median quarterly amount | Median quarters | Median unique creditors | Median trend slope |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | Lower-amount, shorter-history, narrow-creditor firms | 500 | 73.5% | 18,711.53 | 2,121.17 | 9 | 1 | 0.000 |
| 1 | Higher-amount, persistent, multi-creditor, rising firms | 180 | 26.5% | 301,202.87 | 26,611.93 | 15 | 4 | 0.097 |

The names summarize observed profiles only. In particular, the “rising” label reflects the positive median log-amount trend in Cluster 1, not a causal or permanent economic category.

## 7. BG_Dummy Distribution Across Clusters

BG is not used to form the primary clusters. BG firms account for **16.6%** of Cluster 0 and **38.9%** of Cluster 1. Adding BG as a sixth clustering feature reduces silhouette from 0.370 to 0.345 and retains strong but incomplete agreement with the primary solution (ARI 0.823). The post-hoc BG concentration is associative.

## 8. Robustness Check

A two-cluster Ward hierarchical solution has **ARI 0.494** against K-Means, with Ward sizes 93 and 587 versus K-Means sizes 180 and 500. ARI equals 1 for identical assignments and is near 0 when agreement is no better than chance. The observed value indicates moderate, partial stability: the broad structure recurs, but many boundary assignments depend on the algorithm.

## 9. Main Answer to Q3

The evidence supports a useful broad behavioral segmentation into a large lower-scale/narrower-creditor group and a smaller higher-scale/persistent/multi-creditor group. It does not support sharply separated or definitive natural types.

## 10. Limitations

Separation is moderate and Ward agreement is partial. The analysis excludes 145 short-history firms and depends on selected features, `log1p` transformations, standardization, Euclidean geometry, and K-Means assumptions. Amount sums may repeat previously reported exposure across quarters, so higher totals are not necessarily cumulative new default events.

## 11. Final Takeaway

k=2 provides the clearest broad segmentation among the tested solutions. The two profiles differ materially in scale, persistence, creditor breadth, and trend. Their moderate separation and method sensitivity require descriptive, not definitive, interpretation.
