# Q5 Observations — Drivers of Reported Default Size

## 1. Research Question

Q5 examines which observed firm, quarter, creditor-count, BG, and creditor-identity characteristics are associated with reported default size. The regressions describe conditional associations; they do not identify causal drivers despite the supplied research-question wording.

## 2. Outcome and Units of Analysis

Models 1–4 use **8,175 company-quarter observations from 825 firms** and model the `log1p` of summed company-quarter reported amount. Models 5–6 use **13,565 company-creditor-quarter records**, 825 firms, and 40 creditor codes; their outcome is the `log1p` amount on each creditor record. The two grains answer related but distinct questions.

## 3. Why Log(Default Amount + 1) Is Used

Raw amounts are highly right-skewed, ranging from 0 to 2,225,686.44 dataset monetary units. `log1p` compresses extreme scale while retaining the 82 zero company-quarter observations. Coefficients can then be translated exactly as `100 × (exp(beta) − 1)` where appropriate.

## 4. Descriptive BG and Creditor Patterns

Across company-quarters, the mean raw amount is 24,162.63 and the median is 3,563.04; mean and median log amounts are 8.138 and 8.179. BG observations have mean raw amount 55,722.55 and median 8,494.22, versus 14,249.74 and 2,859.69 for standalone observations. Their mean log amounts are 8.794 and 7.931. Creditor count correlates with log amount at Pearson 0.515 and Spearman 0.586. These are unadjusted descriptions.

## 5. Regression Specifications

| Model | Unit | Firm FE | Quarter FE | Creditor FE | Firm-clustered SE | N | R² |
|---|---|---:|---:|---:|---:|---:|---:|
| 1. Baseline | Company-quarter | No | No | No | No (HC3) | 8,175 | 0.280 |
| 2. Time FE | Company-quarter | No | Yes | No | No (HC3) | 8,175 | 0.319 |
| 3. Firm FE | Company-quarter | Yes | No | No | No (HC3) | 8,175 | 0.939 |
| 4. Firm + Time FE | Company-quarter | Yes | Yes | No | Yes | 8,175 | 0.962 |
| 5. Creditor + Time FE | Company-creditor-quarter | No | Yes | Yes | Yes | 13,565 | 0.206 |
| 6. Firm + Time + Creditor FE | Company-creditor-quarter | Yes | Yes | Yes | Yes | 13,565 | 0.836 |

Model 4 is the preferred creditor-count specification. Model 6 is the stronger creditor-identity specification because it absorbs time-invariant borrower composition as well as common quarter differences.

## 6. Creditor Count Association

The creditor-count coefficient is **0.696** in Model 1, **0.677** in Model 2, **0.561** in Model 3, and **0.473** in Model 4. In the preferred Model 4, the firm-clustered standard error is 0.042 and p < 0.001. The exact transformation implies that one additional contemporaneously observed creditor is associated with **60.6% higher** summed reported amount within the same firm after common quarter effects. This is a large, statistically precise association, not a causal effect.

## 7. Where the Fixed-Effect Estimate Comes From

Only **214 of 825 firms (25.9%)** change creditor count within their observed histories; **611 (74.1%)** do not. Firm fixed effects identify the Model 4 creditor-count coefficient from the changing firms, so the estimate should not be treated as equally informed by every firm.

## 8. BG_Dummy

BG is positively associated with log amount in models without firm effects: the coefficient is 0.583 in Model 1 and 0.510 in Model 2 (both p < 0.001). In row-level Model 5 it is 0.495 with firm-clustered SE 0.189 and p=0.009, equivalent to a 64.1% conditional difference. BG is constant within all firms and is therefore absorbed by Models 3, 4, and 6; it cannot be separately identified alongside company fixed effects. Between-firm confounding remains in BG specifications without firm FE.

## 9. Creditor/Bank Effects

Model 5 includes quarter and creditor effects but not firm effects, so its creditor coefficients can mix creditor identity with persistent borrower composition. Model 6 adds company fixed effects and retains all 40 creditors in estimation. State Bank of India is the reference because it has the largest support: 2,518 records across 256 firms.

Individual interpretation is restricted to the **28 creditors** with at least 30 records and 10 firms. Conditional on firm and quarter effects, Punjab National Bank is **0.489 log points below** the reference (SE 0.160, p=0.002; 1,239 records, 149 firms), Bank of Baroda is **0.892 log points below** (SE 0.192, p<0.001; 801 records, 101 firms), and Dhanlaxmi Bank is **2.782 log points below** (SE 0.421, p<0.001; 112 records, 10 firms). Yes Bank's estimate is −0.304 but imprecise (p=0.664; 70 records, 17 firms). These are creditor-associated differences relative to the reference, not bank quality rankings; time-varying loan selection can remain.

## 10. Sensitivity Checks

### Excluding zeros

Excluding zero company-quarter amounts leaves the preferred coefficient positive at **0.463** (SE 0.040, p<0.001), equivalent to 58.8%.

### Excluding top 1%

Excluding amounts above the 99th-percentile cutoff of 357,069.83 leaves the preferred coefficient positive at **0.517** (SE 0.042, p<0.001), equivalent to 67.7%.

### Nonlinear creditor-count relationship

The quadratic firm-and-time model has a positive linear term **0.905** and negative squared term **−0.0567** (both p<0.001). The association remains positive over the observed range but diminishes as creditor count rises, so a constant percentage increment is a simplification.

## 11. Main Answer to Q5

Creditor count has a robust positive within-firm association with company-quarter reported amount. BG observations are larger descriptively and conditionally in models without firm FE, but a within-firm BG effect is not identifiable. Creditor identity remains associated with row-level amounts after company and quarter effects, although those estimates remain relative and selection-sensitive.

## 12. Limitations

Amounts may repeat outstanding exposure across quarters and their monetary unit is unconfirmed. Fixed-effect creditor-count evidence comes from a minority of firms. Time-varying firm conditions, loan composition, and creditor selection can remain omitted. Sparse-creditor estimates are unstable even though all categories remain in estimation. Statistical significance and fixed effects do not establish causality.

## 13. Final Takeaway

The creditor-count association survives firm/time controls and all requested sensitivities. Model 6 materially improves creditor comparisons by absorbing persistent firm composition, but it does not turn them into causal or quality effects. BG evidence remains between-firm rather than within-firm.
