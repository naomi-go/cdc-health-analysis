# Mental Health and Sleep Across U.S. Counties

## Project Overview

This project explores the relationship between depression prevalence and insufficient sleep across U.S. counties using public health data from the CDC.

## Research Question

Is there an association between the prevalence of depression and insufficient sleep across U.S. counties?

## Data Source

* Dataset: CDC PLACES: Local Data for Better Health, 2025 release
* Source: Centers for Disease Control and Prevention (CDC)
* Geographic level: U.S. counties
* Measures: Age-adjusted depression prevalence and age-adjusted insufficient-sleep prevalence

## Methods

* Loaded and explored the CDC dataset using Python and pandas.
* Cleaned the data by removing counties with missing values for either measure.
* Analyzed 2,956 counties.
* Calculated descriptive statistics and Pearson’s correlation.
* Created scatterplots, regression plots, histograms, and box plots.

## Key Findings

The analysis found a weak positive association between depression prevalence and insufficient-sleep prevalence across 2,956 counties.

* Pearson’s correlation: 0.132
* P-value: 4.99 × 10⁻¹³

Although the association was statistically significant, its strength was relatively weak. The findings do not establish a causal relationship.

## Tools Used

* Python
* Google Colab
* pandas
* Matplotlib
* Seaborn
* SciPy
* GitHub

## Limitations

This analysis uses county-level estimates rather than individual health records. Correlation does not establish causation, and other factors may influence both health measures.
