# Q4 Observations — Unusual Firm-Period Records

## 1. Research Question

Q4 identifies company-quarter records that look unusual relative to a firm's own history, recent changes, creditor-count behavior, or a multivariate feature distribution. The objective is to prioritize records for review.

## 2. Unit of Analysis

The unit is one company-quarter. The processed panel contains **8,175 observations from 825 firms** over 28 observed quarters from 2017Q1 to 2023Q4. All 82 zero-amount records are retained.

## 3. Meaning of "Unusual"

A statistical anomaly is not evidence of fraud, data error, or economic invalidity. A flag means only that a record is unusual under one or more documented rules and may merit contextual review.

## 4. Detection Approaches

### Firm-level amount anomaly

Retrospective z-score, IQR, and robust measures compare a record with the firm's complete observed history. The primary sequential measures instead use prior history only and require at least three earlier observations.

### Amount-change anomaly

Ordered changes, ratios, and deviations from a firm's prior change distribution identify sudden increases or decreases.

### Zero amount

Zero amounts remain a separate review category and are classified by their position and neighboring observations; they are not assumed to be errors.

### Creditor-count anomaly

Firm-relative creditor-count levels and changes identify unusual breadth or sharp changes in observed concurrent creditors.

### Multivariate Isolation Forest

A deterministic Isolation Forest combines log amount, signed log amount change, creditor count, and creditor-count change without firm identifiers. It is a supporting ranking signal.

### Sequential anomaly approach

Sequential scores use only information available before the current record. Of all observations, **5,948 (72.8%)** meet the minimum prior-history rule; 3,730 have non-zero prior variation for the primary sequential z-score. This approach better approximates real-time review than full-history comparisons.

## 5. Number of Flags

| Signal family | Records | Share of all records |
|---|---:|---:|
| Amount level | 1,316 | 16.1% |
| Amount change | 399 | 4.9% |
| Zero amount | 82 | 1.0% |
| Creditor count | 50 | 0.6% |
| Isolation Forest automatic cutoff | 1,174 | 14.4% |

These families overlap and must not be summed to infer a unique-record count.

## 6. Combined Review Lists

The broad any-signal list contains **2,000 records (24.5%)**. The high-confidence list, requiring at least two distinct anomaly families, contains **826 (10.1%)**. BG observations have higher descriptive combined and high-confidence rates (34.5% and 16.6%) than standalone observations (21.3% and 8.1%), but this does not establish a BG effect.

## 7. Isolation Forest Sensitivity

| Threshold | Flagged | Share | Also rule-based | Share of IF flags also rule-based | Combined list | High-confidence list |
|---|---:|---:|---:|---:|---:|---:|
| Automatic decision boundary | 1,174 | 14.4% | 735 | 62.6% | 2,000 | 826 |
| Top 5% anomaly strength | 409 | 5.0% | 231 | 56.5% | 1,739 | 441 |
| Top 10% anomaly strength | 819 | 10.0% | 524 | 64.0% | 1,856 | 678 |

The automatic cutoff is an algorithmic choice, not an economically validated anomaly prevalence. Isolation Forest is therefore most defensible as a ranking/supporting signal; review-list size changes materially under fixed 5% and 10% budgets.

## 8. Retrospective vs Sequential Detection

Retrospective measures use a firm's entire history, including observations after the record being scored, and are suitable for historical audit. Sequential measures use only earlier observations and are appropriate for a real-time-style alert. Agreement is incomplete: sequential z-score and Isolation Forest have 243 records in common and Jaccard overlap 0.175, illustrating that methods capture different notions of unusualness.

## 9. Examples of Unusual Behaviour

The review tables contain sudden upward or downward jumps, values extreme relative to a firm's prior level, globally modest values that are unusual for that firm, globally large values that are normal for that firm's history, zeros, and unusual creditor-count changes. These are behavior categories, not judgments about firms or records.

## 10. Main Answer to Q4

The analysis identifies a manageable high-confidence list of 826 multi-signal company-quarter records and a broader 2,000-record any-signal list. Firm-relative, sequential, and multivariate methods contribute complementary rather than interchangeable evidence.

## 11. Limitations

Anomaly status is statistical and threshold-sensitive. Short-history firms cannot receive the same sequential scoring, amount units and reporting semantics remain unconfirmed, and repeated reported amounts may represent continuing exposure rather than new events. Isolation Forest supplies neither economic materiality nor causality, and flagged records require domain review.

## 12. Final Takeaway

The high-confidence list is the more selective starting point for manual review. Sequential flags are preferable for forward-looking monitoring, while retrospective flags support historical audit. Threshold sensitivity confirms that Isolation Forest should rank and support review rather than define truth.
