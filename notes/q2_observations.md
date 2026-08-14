# Q2 Observations — Predicting Growth in a Firm's Creditor Set

## 1. Research Question

Q2 asks whether early firm records predict the later appearance of creditor identities not seen in the firm's starting observation window, and whether BG status adds incremental predictive information.

## 2. Definition of Creditor Growth

`creditor_set_growth = 1` when at least one creditor code appears in the next four calendar quarters that was absent from both of the firm's first two observed quarters. This is growth in creditor identities observed in the default file, not proof of a newly originated loan or borrowing relationship.

## 3. Unit of Analysis and Eligible Sample

The unit is one firm. The source contains 825 firms; 722 have at least two observed quarters. Sixteen of those lack a complete four-quarter outcome window, leaving **706 eligible firms**. The final dataset is one row per eligible firm.

## 4. Descriptive Findings

There are **121 growth firms (17.1%)** and 585 firms with no newly observed creditor (82.9%). The median new-creditor count is 0, the mean is 0.255, and the maximum is 6. Specifically, 87 firms add one creditor, 20 add two, and 14 add three or more.

Growth is observed for **43 of 155 BG firms (27.7%)** and **78 of 551 standalone firms (14.2%)**. BG firms also average 0.445 new creditors versus 0.201 for standalone firms. These are descriptive differences.

## 5. Predictive Setup

Predictors use only the first two observed quarters: amount levels and changes, early creditor-set size and changes, concurrent creditor counts, and BG status. The outcome covers the next four calendar quarters. Firms anchored before 2019Q4 form the 496-firm training cohort; 210 later firms form the test cohort. Growth prevalence falls from 19.4% in training to 11.9% in testing, so the Dummy baseline and PR-AUC are central comparisons.

## 6. Model Results

| Model | Accuracy | Balanced accuracy | Precision | Recall | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Dummy baseline | 0.881 | 0.500 | 0.000 | 0.000 | 0.500 | 0.119 |
| Logistic Regression | 0.671 | 0.606 | 0.186 | 0.520 | 0.656 | 0.187 |
| Decision Tree | 0.676 | 0.591 | 0.179 | 0.480 | 0.605 | 0.156 |

The baseline's high accuracy comes from predicting the majority non-growth class and detecting no positives. Logistic Regression has the best substantive PR-AUC, but the increase from 0.119 to 0.187 is limited and precision remains low.

## 7. Does BG_Dummy Help?

Without BG, Logistic Regression has balanced accuracy 0.623, ROC-AUC 0.657, and PR-AUC 0.176. With BG, the corresponding values are 0.606, 0.656, and 0.187. Thus BG is descriptively associated with growth and adds 0.011 PR-AUC, but does not improve accuracy and slightly reduces balanced accuracy and ROC-AUC. Descriptive association does not imply large incremental predictive value.

## 8. Main Answer to Q2

Early records provide weak-to-moderate ranking information, not strong classification of creditor-set growth. Logistic Regression improves PR-AUC and recall over the majority baseline, but its PR-AUC is only 0.187 and precision is 0.186 in the later cohort.

## 9. Interpretation Limitations

New creditor identity means newly observed in this dataset, not confirmed new borrowing. The result depends on reporting coverage, the first-two-quarter definition, the four-quarter horizon, and the chronological period. Class imbalance makes accuracy misleading and estimates imprecise for positives. BG and other feature relationships are predictive associations, not causal effects.

## 10. Final Takeaway

Only 17.1% of eligible firms show creditor-set expansion, and later-cohort prevalence is lower still. Logistic Regression detects some signal but remains weak in absolute PR-AUC and precision. BG firms show more observed expansion, yet BG adds little incremental predictive information.
