# Credit Risk and Corporate Default Analysis

This project analyses firm-level default records to study patterns in
reported default amounts, creditor relationships, persistence, and
early indicators of future default behaviour.

## Research Questions

1. Can early behaviour predict large or repeat defaulters?
2. Is growth in a firm's creditor set predictable?
3. Are there natural behavioural types of defaulters?
4. Which firm-period records appear unusual?
5. What factors are associated with reported default size?
6. How long do firms remain observed in the default file?

## Project Structure

notebooks/
    01_eda_default_data.ipynb
    02_prepare_modelling_data.ipynb
    03_q1_large_repeat_defaulters.ipynb
    04_q2_creditor_growth.ipynb
    05_q3_defaulter_types_clustering.ipynb
    06_q4_unusual_records.ipynb
    07_q5_drivers_of_default_size.ipynb
    08_q6_default_duration.ipynb

notes/
    eda_observations.md
    q1_observations.md
    ...
    q6_observations.md

outputs/
    charts/
    tables/
    models/

## Methods

The project uses exploratory data analysis, chronological predictive
validation, regression, fixed effects, clustering, and anomaly
detection.

## Important Interpretation Note

Reported default amounts may represent exposures that persist across
multiple reporting periods. Therefore, sums across quarters should not
automatically be interpreted as unique new defaults.