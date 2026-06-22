Allostatic Load and Breast Cancer: Analysis Report
================
Fang Wang
2026-06-22

- [Project Overview](#project-overview)
- [Scientific Motivation](#scientific-motivation)
- [Research Question](#research-question)
- [Data Source and Study Population](#data-source-and-study-population)
- [Allostatic Load Definition](#allostatic-load-definition)
  - [High-Risk Biomarker Cutoffs](#high-risk-biomarker-cutoffs)
- [Analytic Workflow](#analytic-workflow)
- [Data Cleaning and Harmonization](#data-cleaning-and-harmonization)
- [Biomarker Availability and Missing
  Data](#biomarker-availability-and-missing-data)
  - [Figure: Number of Available Allostatic Load
    Biometrics](#figure-number-of-available-allostatic-load-biometrics)
  - [Figure: Biomarker Missingness](#figure-biomarker-missingness)
- [Statistical Analysis](#statistical-analysis)
  - [Regression Model Specification](#regression-model-specification)
- [Summary of Main Results](#summary-of-main-results)
  - [Key Findings](#key-findings)
  - [Selected Adjusted Associations](#selected-adjusted-associations)
- [Model Visualization](#model-visualization)
  - [ROC Curves](#roc-curves)
  - [Forest Plot](#forest-plot)
- [Interpretation](#interpretation)
- [Main Conclusion](#main-conclusion)
- [Relevance to Mental Health and Psychiatric
  Epidemiology](#relevance-to-mental-health-and-psychiatric-epidemiology)
- [Limitations](#limitations)
- [Skills Demonstrated](#skills-demonstrated)
  - [Clinical Data Analysis](#clinical-data-analysis)
  - [R Programming and
    Reproducibility](#r-programming-and-reproducibility)
  - [Statistical Methods](#statistical-methods)
  - [Epidemiologic Thinking](#epidemiologic-thinking)
- [Privacy and Data Availability](#privacy-and-data-availability)
- [Relationship Between Public and Working
  Reports](#relationship-between-public-and-working-reports)
- [Session Information](#session-information)

# Project Overview

This project is a public-facing clinical epidemiology and health data
analytics report examining factors associated with allostatic load among
patients diagnosed with breast cancer. The analysis integrates
electronic health record-derived biomarker and treatment data with
patient-reported questionnaire data to evaluate whether
sociodemographic, lifestyle, chronic illness, and treatment-related
factors are associated with high allostatic load.

Allostatic load is a biomarker-based measure of cumulative physiologic
dysregulation related to chronic stress. Because it reflects the
biological embedding of stress, social adversity, behavioral risk, and
chronic disease burden, this project is relevant to cancer epidemiology,
clinical data science, social epidemiology, and mental health /
psychiatric epidemiology.

This public report does not include raw patient-level data, patient
identifiers, internal file paths, individual-level analytic datasets, or
imputed patient-level datasets.

# Scientific Motivation

Chronic stress is increasingly recognized as an important contributor to
physiologic vulnerability, health disparities, and clinical outcomes.
Allostatic load provides a biologically informed way to summarize
cumulative stress burden across multiple physiologic systems.

In breast cancer populations, higher allostatic load may reflect the
combined influence of social adversity, chronic disease burden, health
behaviors, and clinical exposures. However, less is known about which
patient characteristics and treatment-related factors are associated
with high allostatic load in this population.

This project addresses that question using a linked EHR and survey-based
clinical cohort.

# Research Question

Among patients diagnosed with breast cancer, which sociodemographic,
lifestyle, chronic illness, and treatment-related factors are associated
with high allostatic load?

This report focuses on three applied research questions:

1.  Are demographic, socioeconomic, lifestyle, and chronic illness
    factors associated with high allostatic load?
2.  Are breast cancer treatment-related factors associated with high
    allostatic load after adjustment for demographic, lifestyle, and
    chronic illness factors?
3.  Do treatment variables improve model fit beyond demographic,
    lifestyle, and chronic illness factors?

# Data Source and Study Population

The analytic cohort was derived from patients diagnosed with stage 0-IV
breast cancer at an urban academic medical center between 2007 and 2023.

The analysis linked multiple sources of clinical and survey information:

- EHR-derived biomarker data used to calculate allostatic load
- EHR-derived breast cancer treatment variables
- Patient-reported demographic and lifestyle questionnaire data
- Chronic illness and health behavior variables from survey sources

Patients were included if they had at least 5 of 10 allostatic load
biometrics available.

| Cohort_step                                                        |    N |
|:-------------------------------------------------------------------|-----:|
| Patients initially identified                                      | 2426 |
| Excluded because 6 or more allostatic load biometrics were missing |  317 |
| Final analytic cohort                                              | 2109 |

Cohort construction summary.

# Allostatic Load Definition

Allostatic load was calculated using 10 biometrics across
cardiovascular, metabolic, renal, and immune systems.

| Physiologic_system | Biomarkers |
|:---|:---|
| Cardiovascular | Systolic blood pressure; diastolic blood pressure; pulse |
| Metabolic | Body mass index; alkaline phosphatase; glucose; albumin |
| Renal | Creatinine; blood urea nitrogen |
| Immune | White blood cell count |

Physiologic systems and biomarkers used to calculate allostatic load.

Each biomarker was dichotomized using clinically defined high-risk
cutoffs. Participants received 1 point for each biomarker in the
high-risk range. Points were summed to create a composite allostatic
load score ranging from 0 to 10, with higher values indicating greater
physiologic dysregulation.

For regression analyses, allostatic load was dichotomized into high
vs. low allostatic load based on the cohort median.

## High-Risk Biomarker Cutoffs

| Biomarker                | High_risk_cutoff  |
|:-------------------------|:------------------|
| Systolic blood pressure  | \>= 140 mmHg      |
| Diastolic blood pressure | \>= 90 mmHg       |
| Pulse                    | \>= 100 bpm       |
| BMI                      | \> 25 kg/m^2      |
| Alkaline phosphatase     | \> 104 U/L        |
| Glucose                  | \> 100 mg/dL      |
| Albumin                  | \< 3.9 g/dL       |
| Creatinine               | \> 0.95 mg/dL     |
| Blood urea nitrogen      | \> 26 mg/dL       |
| White blood cell count   | \> 9.42 x 10^3/uL |

Clinically defined high-risk biomarker cutoffs used to calculate
allostatic load.

# Analytic Workflow

The analysis was organized as a reproducible R workflow, with the full
internal workflow separated from this public-facing report to protect
patient privacy.

| Step | Description |
|:---|:---|
| 1 | Import EHR-derived biomarker, treatment, and patient-reported survey data |
| 2 | Select relevant demographic, lifestyle, chronic illness, tumor, treatment, and biomarker variables |
| 3 | Clean and harmonize variables across EHR and questionnaire sources |
| 4 | Construct unified race/ethnicity, education, lifestyle, chronic illness, and breast surgery variables |
| 5 | Assess biomarker missingness and exclude patients with fewer than 5 available AL biometrics |
| 6 | Use multiple imputation by chained equations for missing biomarker values |
| 7 | Calculate allostatic load score within each imputed dataset |
| 8 | Define high vs. low allostatic load using the cohort median |
| 9 | Compare baseline characteristics by allostatic load group |
| 10 | Fit sequential multivariable logistic regression models |
| 11 | Evaluate model performance, diagnostics, nested model comparisons, and visualization |

Overview of the analytic workflow.

# Data Cleaning and Harmonization

A major component of this project was harmonizing variables across
multiple EHR and questionnaire data sources.

Key cleaning and harmonization steps included:

- Standardizing variable names using consistent snake_case formatting
- Harmonizing education categories across questionnaire versions
- Recoding smoking status into never, former, and current smoking
- Recoding alcohol use into never, former, and current alcohol use
- Recoding regular exercise, vitamin use, supplement use, and chronic
  illness variables
- Combining race and ethnicity fields into a unified race/ethnicity
  variable
- Combining lumpectomy and mastectomy indicators into a single breast
  surgery variable
- Converting biomarker values from mixed character/numeric formats into
  numeric values
- Winsorizing selected continuous variables for descriptive table
  presentation
- Creating an analysis-ready dataset for imputation and modeling

# Biomarker Availability and Missing Data

Biomarker availability was evaluated before calculating allostatic load.
Patients with fewer than 5 available allostatic load biometrics were
excluded from the analytic sample.

For eligible patients, missing values among the 10 allostatic load
biometrics were imputed using multiple imputation by chained equations.

Imputation approach:

- Method: Multiple imputation by chained equations
- Imputation model: Predictive mean matching
- Number of imputed datasets: 20
- Number of iterations: 10
- Imputed variables: 10 allostatic load biometrics
- Allostatic load score calculated separately within each imputed
  dataset

## Figure: Number of Available Allostatic Load Biometrics

<img src="outputs/figures/figure2a_available_biometrics.png" width="100%" style="display: block; margin: auto;" />

## Figure: Biomarker Missingness

<img src="outputs/figures/figure2b_biomarker_missingness.png" width="100%" style="display: block; margin: auto;" />

# Statistical Analysis

Participant characteristics were summarized overall and by low vs. high
allostatic load group.

Descriptive comparisons used:

- Wilcoxon rank-sum tests for continuous variables
- Pearson chi-square tests for categorical variables
- Fisher’s exact test for sparse categorical variables

The primary outcome was high allostatic load. Sequential multivariable
logistic regression models were fit to evaluate associations between
candidate predictors and high allostatic load.

Regression models were fit within each imputed dataset and pooled using
Rubin’s rules.

## Regression Model Specification

| Model | Covariates |
|:---|:---|
| Model 1: Demographic Model | Age, race/ethnicity, education, marital status |
| Model 2: Lifestyle Model | Model 1 + smoking, alcohol use, exercise, vitamin use, supplement use |
| Model 3: Disease Model | Model 2 + chronic illness |
| Model 4: Treatment Model | Model 3 + chemotherapy, hormonal therapy, targeted therapy, surgery, radiation therapy |
| Model 5: Parsimonious Model | Demographics + selected lifestyle factors + chronic illness + treatment variables |

Sequential multivariable logistic regression model specification.

Model evaluation included:

- Pooled odds ratios and 95% confidence intervals
- AUC across imputed datasets
- ROC curves
- D1 tests for nested model comparison with multiply imputed data
- AIC comparison
- Variance inflation factor / GVIF assessment for multicollinearity
- Forest plot visualization of odds ratios across models

# Summary of Main Results

Among 2,109 eligible patients with breast cancer:

- 1,295 patients had low allostatic load
- 814 patients had high allostatic load

| Allostatic_load_group |    N | Percent |
|:----------------------|-----:|:--------|
| Low allostatic load   | 1295 | 61.4%   |
| High allostatic load  |  814 | 38.6%   |

Distribution of low vs. high allostatic load in the analytic cohort.

## Key Findings

Key findings included:

- Older age at enrollment was consistently associated with higher odds
  of high allostatic load.
- Non-Hispanic Black patients had higher odds of high allostatic load
  compared with Non-Hispanic White patients.
- Chronic illness was strongly associated with higher odds of high
  allostatic load.
- Current alcohol use and vitamin use were associated with lower odds of
  high allostatic load, although these associations should be
  interpreted cautiously because of possible reverse causation and
  residual confounding.
- Regular exercise showed an inverse association in lifestyle-adjusted
  models, but the association attenuated after additional adjustment.
- Breast cancer treatment variables were not independently associated
  with high allostatic load after adjustment for demographic, lifestyle,
  and chronic illness factors.
- Adding lifestyle factors and chronic illness improved model fit,
  whereas adding treatment variables did not substantially improve
  explanatory value.

## Selected Adjusted Associations

The following table summarizes selected adjusted associations reported
from the primary adjusted model.

| Predictor | Association_with_high_AL | Interpretation |
|:---|:---|:---|
| Age at enrollment | OR = 1.03 | Older age was associated with higher odds of high allostatic load. |
| Non-Hispanic Black race/ethnicity | OR = 2.67 | Non-Hispanic Black patients had higher odds of high allostatic load compared with Non-Hispanic White patients. |
| Chronic illness | OR = 1.99 | Chronic illness was associated with higher odds of high allostatic load. |
| Current alcohol use | OR = 0.67 | Current alcohol use was associated with lower odds of high allostatic load, but this finding requires cautious interpretation. |
| Vitamin use | OR = 0.63 | Vitamin use was associated with lower odds of high allostatic load, but this finding may reflect residual confounding or health behavior patterns. |

Selected adjusted associations with high allostatic load.

# Model Visualization

## ROC Curves

The ROC curves were used to compare the predictive performance of
sequential models.

<img src="outputs/figures/roc_curves.png" width="100%" style="display: block; margin: auto;" />

If this figure is not yet available, the ROC curve can be generated from
the working analysis report and saved to:

``` r
here("outputs", "figures", "roc_curves.png")
```

## Forest Plot

The forest plot summarizes odds ratios and confidence intervals across
sequential multivariable logistic regression models.

<img src="outputs/figures/forest_plot_all_models.png" width="100%" style="display: block; margin: auto;" />

# Interpretation

The sequential modeling strategy was designed to evaluate whether
associations changed after adding lifestyle factors, chronic illness,
and treatment variables.

The main interpretation is that high allostatic load in this breast
cancer cohort appeared to be more strongly associated with
sociodemographic context, chronic illness burden, and selected
lifestyle-related factors than with breast cancer treatment history
alone.

The association between Non-Hispanic Black race/ethnicity and high
allostatic load should not be interpreted as a biological racial
difference. Instead, it may reflect cumulative exposure to social,
structural, environmental, and healthcare-related stressors that can
become biologically embedded through physiologic dysregulation.

The inverse associations observed for current alcohol use and vitamin
use should be interpreted cautiously. These results may reflect residual
confounding, differences in underlying health status, health behavior
patterns, or reverse causation.

Treatment-related variables were not independently associated with high
allostatic load after adjustment for demographic, lifestyle, and chronic
illness factors. However, treatment findings should be interpreted as
associative rather than causal because the timing of treatment relative
to biomarker measurement may vary across patients.

# Main Conclusion

This project suggests that high allostatic load among patients with
breast cancer may be shaped more strongly by sociodemographic context,
chronic illness burden, and selected lifestyle-related factors than by
breast cancer treatment history alone.

These findings support the use of allostatic load as a biologically
informed marker for studying chronic stress, health disparities, and
physiologic vulnerability in clinical populations.

Future longitudinal research with repeated allostatic load measurements
before, during, and after treatment may help clarify temporal
relationships and evaluate whether lifestyle or supportive care
interventions can reduce physiologic stress burden over time.

# Relevance to Mental Health and Psychiatric Epidemiology

Although this project focuses on breast cancer, its conceptual framework
is closely connected to mental health and psychiatric epidemiology.

Allostatic load represents one pathway through which chronic stress,
social adversity, trauma, structural inequity, and behavioral risk
factors may become biologically embedded. This makes the project
relevant to research on:

- Chronic stress and physiologic dysregulation
- Social determinants of mental and physical health
- Health disparities and structural inequity
- Stress-related disease pathways
- Psychosocial and behavioral risk factors
- Cancer survivorship and mental health
- Biological embedding of adversity

The project demonstrates how clinical data can be used to study
stress-related biological processes and how social and behavioral
factors may shape physiologic risk in vulnerable patient populations.

# Limitations

Several limitations should be considered when interpreting the findings:

- The timing of biomarker measurements relative to treatment exposure
  may vary across patients.
- Treatment-related findings should be interpreted as associative rather
  than causal.
- Lifestyle and chronic illness variables may be subject to self-report
  limitations.
- Residual confounding may remain, especially for behavioral variables
  such as alcohol use and vitamin use.
- Allostatic load does not have a single universally standardized
  definition.
- The analysis was based on a single-institution clinical cohort, which
  may limit generalizability.

# Skills Demonstrated

This project demonstrates skills relevant to clinical data analyst,
health data analyst, clinical research, and epidemiology research roles.

## Clinical Data Analysis

- EHR-derived clinical data cleaning
- Survey and EHR data integration
- Clinical biomarker processing
- Treatment variable construction
- Data quality assessment
- Missingness evaluation

## R Programming and Reproducibility

- Tidyverse-based data wrangling
- R Markdown reporting
- Reproducible project organization
- Automated table and figure generation
- Separation of internal analysis workflow from public-facing summary
  report

## Statistical Methods

- Multiple imputation using MICE
- Biomarker-based composite score construction
- Descriptive statistics
- Group comparison tests
- Multivariable logistic regression
- Pooled inference using Rubin’s rules
- ROC curve and AUC analysis
- Model comparison using D1 tests and AIC
- Multicollinearity diagnostics

## Epidemiologic Thinking

- Translating a clinical question into an analytic framework
- Defining outcome and covariate domains
- Sequential model building
- Careful interpretation of associative rather than causal findings
- Consideration of residual confounding and reverse causation
- Health disparities interpretation
- Linking chronic stress biology with clinical outcomes

# Privacy and Data Availability

The original dataset used in this project contains patient-level
clinical information and is not publicly available. This public-facing
report does not include:

- Raw EHR data
- Survey response files
- MRNs or patient identifiers
- Dates of birth
- Individual-level analytic datasets
- Imputed patient-level datasets
- Any protected health information

The public version of this repository is intended to demonstrate the
analytic workflow, coding structure, statistical approach, and research
interpretation using de-identified code structure and summary-level
outputs only.

# Relationship Between Public and Working Reports

This public report is intended for GitHub display and professional
portfolio review. It summarizes the research question, analytic
workflow, statistical methods, key findings, interpretation, and privacy
protections.

The internal working report contains the complete data processing and
modeling workflow used to generate summary-level results and figures.
The working report should remain private unless all patient-level
information, local file paths, internal file names, and restricted data
references are removed.

# Session Information

The public report intentionally omits detailed session output for
readability. For internal reproducibility, the working analysis report
includes full software and package version information.
