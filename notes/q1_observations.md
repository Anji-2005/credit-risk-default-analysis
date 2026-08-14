# Q1 Observations — Early Behaviour and Large/Repeat Defaulters

## 1. Research Question

Q1 tests whether information available in a firm's first two observed quarters predicts three outcomes during the next four calendar quarters: large future reported exposure, repeated appearance in the file, or either outcome. It is a prediction study among firms already present in the default file, not a model of first-time default.

## 2. Unit of Analysis and Sample

The unit is one firm. Of the firms with sufficient early history and complete follow-up, 706 are eligible. The chronological split places 496 firms with prediction anchors before 2019Q4 in training and 210 firms anchored from 2019Q4 onward in testing. The model therefore evaluates later firms rather than a random holdout.

## 3. Early Behaviour Features

The predictors cover four conceptual families: early amount scale (`starting_amount`, second-quarter, mean, maximum, and their log transforms); early amount movement (change and growth rate); creditor breadth and movement (starting, second-quarter, maximum early creditor counts, and creditor-count change); and business-group status (`bg_dummy`). Every predictor is measured no later than the second observed quarter.

## 4. Target Definitions

### Large future defaulter

A firm is positive when its summed reported default amount over the next four calendar quarters is at least **31,684.56 dataset monetary units**. This cutoff is the 75th percentile of future four-quarter amounts in the training cohort only.

### Repeat defaulter

A firm is positive when it appears in at least **3 of the next 4 calendar quarters**.

### Composite target

The composite is positive when either the large-future or repeat definition is met.

## 5. Leakage Prevention

The prediction anchor is the second observed quarter. Future-quarter counts, future amounts, follow-up fields, and all three targets are excluded from the predictor list. The large threshold is estimated only from training firms, and all reported model metrics use the later chronological test cohort.

## 6. Baseline Performance

The later test cohort contains 149 repeat cases (71.0%), 55 large cases (26.2%), and 161 composite cases (76.7%). The Dummy baseline therefore attains accuracy of 0.710, 0.738, and 0.767, respectively, while balanced accuracy and ROC-AUC remain 0.500. Its PR-AUC equals prevalence: 0.710 for repeat, 0.262 for large, and 0.767 for the composite. These high baseline accuracies for repeat and composite reflect class imbalance, not discrimination.

## 7. Model Results

### 7.1 Large-default target

Logistic Regression is the preferred model. It achieves accuracy **0.905**, balanced accuracy **0.900**, precision **0.778**, recall **0.891**, ROC-AUC **0.930**, and PR-AUC **0.893**. The large PR-AUC improvement over the 0.262 baseline indicates substantial held-out ranking information for large future reported exposure.

### 7.2 Repeat-default target

Logistic Regression achieves accuracy **0.448**, balanced accuracy **0.490**, precision **0.699**, recall **0.389**, ROC-AUC **0.508**, and PR-AUC **0.732**. PR-AUC is only 0.022 above prevalence and ROC-AUC is approximately chance. Early features therefore provide little incremental ability to distinguish repeat appearances. Defining repeat more loosely as at least 2 of 4 quarters does not repair the result: ROC-AUC is 0.495 and PR-AUC 0.849 against 83.3% prevalence.

### 7.3 Composite target

Logistic Regression achieves accuracy **0.419**, balanced accuracy **0.586**, precision **0.898**, recall **0.273**, ROC-AUC **0.599**, and PR-AUC **0.851**, compared with baseline PR-AUC 0.767. It supplies modest ranking improvement but misses many positives at the default threshold.

## 8. Most Informative Early Features

Random Forest importance is dominated by early amount-scale variables, particularly second-quarter, mean, starting, maximum, and logged amounts. This is strongest for the large target. The training-only correlation audit identifies 12 pairs with |r| at least 0.80; for example, second-quarter amount and early maximum amount correlate at 1.000 after rounding, while logged second-quarter and logged early mean amount correlate at 0.998. These variables may jointly help prediction, but their Logistic Regression coefficients are not clean independent economic effects.

The five-feature reduced Logistic Regression produces the same substantive pattern: large-target PR-AUC rises from 0.893 to 0.933, repeat PR-AUC is effectively unchanged at 0.731, and composite PR-AUC is effectively unchanged at 0.850. This is a robustness comparison, not test-set-driven model selection.

## 9. BG_Dummy

BG status has low Random Forest importance for all three targets. Test-set subgroup prevalence differs, especially for the large target (66.7% among 42 BG firms versus 16.1% among 168 standalone firms), but subgroup sizes and base rates differ substantially. BG status is therefore descriptively associated with outcomes in this sample, while its independent predictive contribution appears limited and is not causal.

## 10. Main Answer to Q1

Early records predict large future reported exposure strongly in the chronological holdout. They do not meaningfully distinguish repeat appearances beyond the already high base rate. The composite outcome shows only modest ranking improvement and weak default-threshold recall because it is dominated by the difficult repeat component.

## 11. Limitations

The sample contains already-observed defaulters with at least two quarters and complete four-quarter follow-up. Amount units are not independently confirmed, sums may repeat the same reported exposure across quarters, and target events are observed records rather than verified new economic defaults. Correlated predictors limit coefficient interpretation. Results may also depend on this period, the 2019Q4 split, and the chosen repeat and training-derived large thresholds.

## 12. Final Takeaway

The useful predictive signal is concentrated in the large-exposure target and in early amount scale. Repeat behavior remains a clear negative result. The composite target offers modest ranking value but weak threshold classification. These conclusions persist under the reduced-feature and alternative-target checks.
