# Q6 Observations — How Long Does a Firm Stay in the Default File?

## 1. Research Question

Q6 measures firms' observed persistence in the default file, examines early associations with that persistence, and tests whether first-two-quarter characteristics predict remaining observed duration in a later cohort.

## 2. Definition of Duration

Observed duration is the inclusive calendar-quarter span from a firm's first to last appearance: quarter difference plus one. It is measured in quarters and is not confirmed legal or economic default duration. Remaining duration for prediction begins at the second observed quarter.

## 3. Duration Distribution

All **825 firms** are included descriptively. Mean observed duration is **10.57 quarters**, median is **9**, the interquartile range is **4 to 16**, the 90th percentile is **24**, and the range is **1 to 28 quarters**. Firms are actually present for a mean of 9.91 and median of 9 quarters. Seven hundred fifty firms appear continuously within their span, while 75 have at least one gap.

## 4. Calendar Span vs Quarters Actually Present

Calendar span and quarters present correlate strongly: Pearson **0.947** and Spearman **0.970**. This confirms that span usually tracks observed presence in this dataset, while the 75 gap firms show that the measures are not identical. A long span need not imply uninterrupted reporting.

## 5. Early Predictors

The early-feature models use log starting amount, early amount change in thousands of dataset monetary units, mean early creditor count, early creditor-count change, and BG status. All behavioral predictors are constructed from the first two observed records. Available post-anchor follow-up is included only in the explanatory regression, not credited as a behavioral feature in the primary prediction comparison.

## 6. Prediction Setup

Of 825 firms, 722 have at least two observations; six lack the required four possible follow-up quarters, leaving **716** in the modelling sample. A chronological split at 2019-09-28 yields **496 training firms** and **220 later test firms**. The models are a mean Dummy Regressor, Linear Regression, Decision Tree, and Random Forest, all evaluated on the same early-only feature set.

## 7. Prediction Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Dummy Regressor | 5.950 | 6.861 | −1.841 |
| Linear Regression | 6.564 | 7.708 | −2.586 |
| Decision Tree | 6.701 | 7.883 | −2.751 |
| Random Forest | 6.743 | 7.852 | −2.722 |

No substantive model beats the Dummy baseline on MAE or RMSE. Negative test R² values and the baseline advantage show weak incremental prediction from early behavior under the chronological validation. The testing target median is 6 quarters versus 12 in training, indicating a material temporal shift.

## 8. BG_Dummy and Observed Duration

BG firms have mean observed duration **11.42 quarters** and median **9**, compared with **10.33** and **9** for standalone firms. A Mann–Whitney comparison gives p=0.190 and a small rank-biserial effect of 0.063. In the full 716-firm explanatory regression, BG is associated with **1.512 additional observed quarters** (HC3 SE 0.662, p=0.022) after early features and available follow-up. Adding BG to held-out Linear Regression changes MAE only from 6.639 to 6.564.

## 9. Censoring Sensitivity

Firms last observed in the dataset's final quarter are potentially right-censored because they may continue after data collection ends. The strict and final-two-quarter rules both flag **84 of 825 firms (10.2%)** here. Censoring is much more common among BG firms (25.5%) than standalone firms (5.8%).

Excluding potentially censored firms leaves 641 modelling observations and changes the BG coefficient from **+1.512** (p=0.022) to **−0.853** (SE 0.643, p=0.184). The sign reversal and loss of significance make the BG-duration association non-robust; the censoring-sensitive conclusion takes priority over the full-sample coefficient.

## 10. Main Answer to Q6

The typical firm is observed across a nine-quarter span. First-two-quarter characteristics do not improve chronological duration prediction over the Dummy baseline. BG firms look slightly longer-lived descriptively, but the controlled BG association reverses and becomes non-significant when potentially censored firms are excluded.

## 11. Survival Analysis as a Natural Extension

Kaplan–Meier curves could compare persistence by BG status, while a Cox proportional-hazards model could relate early covariates to exit timing under right censoring. This would be more appropriate for formal time-to-event analysis. It remains a future extension because absence is not a confirmed exit event and survival-model assumptions have not been tested.

## 12. Limitations

Observed file duration is not economic or legal default duration. The dataset ends in 2023Q4, creating right censoring; disappearance from the file does not establish recovery or repayment. Reporting gaps and repeated observations complicate interpretation, and amounts may repeat continuing exposure. The chronological shift and weak held-out metrics limit generalization.

## 13. Final Takeaway

Observed persistence is typically nine quarters but varies widely. Early behavior does not beat a simple baseline for duration prediction. The apparent BG association is censoring-sensitive and should not be treated as robust.
