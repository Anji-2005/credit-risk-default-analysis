# EDA Observations

## 1. Dataset Structure

The dataset contains 13,565 default records and 10 original columns relating to Indian firms, creditors, reporting periods, default amounts, and the BG_Dummy variable.

The `Year` variable covers financial/reporting years from 2017 to 2024. However, the actual dates in the `Quarter` column range from March 30, 2017, to December 29, 2023.

Each row appears to represent a company-creditor-quarter-level default record. This interpretation should be confirmed because the same company-creditor relationship may appear across multiple reporting quarters.

## 2. Company Coverage

There are 825 unique companies in the dataset. The number of unique company names is equal to the number of unique company CINs.

Some companies appear multiple times, suggesting repeated reporting across quarters, defaults involving multiple creditors, or persistent unresolved default cases.

## 3. Creditor Coverage

There are 40 unique creditors in the dataset.

The creditors with the highest number of default records are:

1. State Bank of India — 2,518 records
2. Punjab National Bank — 1,239 records
3. IDBI Bank Limited — 1,098 records

A high number of records does not necessarily mean that the creditor has the highest actual default exposure. It may also reflect greater lending exposure, more borrowers, or repeated reporting of the same defaults over several quarters.

## 4. Default Amount Distribution

The default amount distribution is highly right-skewed. The mean default amount is approximately 14,561.70, while the median is only 3,337.77.

This large difference between the mean and median indicates that a relatively small number of very large default records pull the average upward.

The minimum reported default amount is 0, while the maximum individual record is approximately 1,889,581.35. There are 123 records with a default amount of zero.

The unit of the default amount has not yet been confirmed. Therefore, the values should not currently be described as rupees, lakhs, crores, or any other monetary unit.

## 5. Year-wise Trends

The total reported default amount varies substantially across years.

Based on the `Year` variable, the highest reported total default amount was observed in 2023, with a total of approximately 65,088,908.57 in the dataset’s unspecified monetary unit.

The year-wise totals should be interpreted cautiously because it has not yet been confirmed whether default amounts are newly reported defaults, outstanding defaults, or cumulative amounts repeated across reporting periods.

The `Year` variable appears to represent the financial year ending year rather than the calendar year of every corresponding quarter. For example, some observations labelled as 2024 have quarter dates in calendar year 2023.

## 6. Quarter-wise Trends

Quarter-wise analysis shows that reported default amounts and the number of records changed considerably over the sample period.

The quarter with the highest summed reported default amount was 2023Q1, with approximately 16,758,968.99 in the dataset’s unspecified monetary unit.

However, quarter-wise sums should not be interpreted as fresh defaults until it is confirmed whether the same outstanding default is repeatedly reported in consecutive quarters.

## 7. Company-wise Concentration

The top 10 companies account for approximately 40.61% of the total summed default amount.

This indicates that reported default exposure is substantially concentrated among a relatively small number of firms.

Alok Industries Ltd. has the highest summed default amount across all records, followed by Bhushan Power & Steel Ltd. and Sintex Industries Ltd.

These totals may include the same outstanding exposure reported repeatedly across different creditors or reporting quarters. Therefore, they should be described as summed reported default amounts rather than necessarily representing unique default events.

## 8. Bank-wise Concentration

The top 5 creditors account for approximately 64.26% of the total summed default amount.

This suggests that reported default exposure is highly concentrated among a relatively small number of creditors.

State Bank of India has both the highest number of default records and the highest summed reported default amount.

Nevertheless, creditor-level totals should be interpreted cautiously until the reporting structure of the default amount is confirmed.

## 9. Multi-bank Defaults

Some companies are associated with multiple creditors, which may indicate consortium lending, multiple lending arrangements, or broader credit exposure across the banking system.

Vishal Exports Overseas Ltd. is associated with the largest number of unique creditors in the dataset, appearing with 17 creditors.

Krishna Knitwear Technology Ltd. and Calyx Chemicals & Pharmaceuticals Ltd. each appear with 14 unique creditors.

This analysis identifies the number of creditors connected to each company, but it does not by itself prove that the creditors were members of a formal lending consortium.

## 10. Default Persistence

Several companies appear across as many as 28 distinct reporting quarters.

Companies repeatedly appearing over many quarters may represent persistent or unresolved default cases. However, this interpretation depends on whether the records represent outstanding amounts that are reported again in each quarter.

Persistence should therefore be interpreted as repeated appearance in the dataset rather than confirmed continuous default duration.

## 11. BG_Dummy Analysis

BG_Dummy contains two categories: 0 and 1.

BG_Dummy = 0 appears in 9,726 records, while BG_Dummy = 1 appears in 3,839 records.

Although BG_Dummy = 1 has fewer records, it has a higher summed default amount and a higher mean default amount than BG_Dummy = 0.

The mean default amount is approximately:

* BG_Dummy = 0: 9,114.50
* BG_Dummy = 1: 28,362.04

The median default amount is approximately:

* BG_Dummy = 0: 2,775.02
* BG_Dummy = 1: 5,664.86

This suggests that the group represented by BG_Dummy = 1 is associated with larger default records. However, no substantive conclusion should be made until the exact definition of BG_Dummy is clarified.

## 12. Data Quality Observations

No missing values were found in the dataset.

No exact duplicate rows were found.

However, the absence of exact duplicate rows does not mean that the dataset contains no repeated default cases. The same company-creditor exposure may legitimately or repeatedly appear in several quarters.

There are 123 records with a default amount of zero. These records require clarification because they may represent recovered accounts, closed defaults, reporting artefacts, or valid zero-balance observations.

No negative default amounts were observed.

## 13. Important Interpretation Limitation

The calculated company totals, creditor totals, yearly totals, quarterly totals, and concentration percentages are based on adding all reported default records.

If the `Default_Amount` column represents outstanding or cumulative default exposure repeatedly reported every quarter, adding the records across quarters may double-count or repeatedly count the same exposure.

Therefore, the current results should be described as:

“summed reported default amounts across records”

rather than:

“total unique defaults”

until the reporting methodology is confirmed.

## 14. Questions for Clarification

* What is the monetary unit of `Default_Amount`?
* Does `Default_Amount` represent a fresh default during the quarter, the outstanding default balance, or a cumulative default amount?
* What exactly does `BG_Dummy` represent?
* Can the same default case be reported repeatedly across multiple quarters?
* Does the `Year` column represent the financial year ending year?
* Why are there 123 records with a default amount of zero?
* Should company-creditor exposures be summed across quarters, or should only the latest available observation be used?
* Can one company-creditor-quarter combination contain more than one economically distinct default case?
