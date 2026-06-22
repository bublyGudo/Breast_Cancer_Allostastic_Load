# Allostatic Load and Breast Cancer: A Clinical Epidemiology Analysis Using EHR and Survey Data

## Project Overview

This project is a clinical epidemiology and health data analytics portfolio project examining factors associated with allostatic load among patients diagnosed with breast cancer.

The analysis integrates electronic health record (EHR)-derived biomarker and treatment data with patient-reported questionnaire data to evaluate whether sociodemographic, lifestyle, chronic illness, and breast cancer treatment-related factors are associated with high allostatic load.

Allostatic load is a biomarker-based measure of cumulative physiologic dysregulation related to chronic stress. Because it reflects the biological embedding of stress, social adversity, behavioral risk, and chronic disease burden, this project is relevant to cancer epidemiology, clinical data science, social epidemiology, and mental health / psychiatric epidemiology.

Raw patient-level data are not included in this repository because the original data contain protected health information and are subject to privacy and data-use restrictions.

---

## Scientific Motivation

Chronic stress is increasingly recognized as an important contributor to physiologic vulnerability, health disparities, and clinical outcomes. Allostatic load provides a biologically informed way to measure cumulative stress burden across multiple physiologic systems, including cardiovascular, metabolic, renal, and immune function.

In breast cancer populations, higher allostatic load may reflect the combined influence of social adversity, chronic disease burden, health behaviors, and clinical exposures. However, less is known about which patient characteristics, lifestyle factors, chronic illness indicators, and treatment-related factors are associated with high allostatic load among patients with breast cancer.

This project addresses that gap using linked EHR and survey data from a clinical breast cancer cohort.

---

## Research Question

Among patients diagnosed with breast cancer, which sociodemographic, lifestyle, chronic illness, and treatment-related factors are associated with high allostatic load?

More specifically, this project asks:

1. Are demographic, socioeconomic, lifestyle, and chronic illness factors associated with high allostatic load?
2. Are breast cancer treatment-related factors associated with high allostatic load after adjustment for demographic, lifestyle, and chronic illness factors?
3. Do treatment variables improve model fit beyond demographic, lifestyle, and chronic illness factors?

---

## Data Source and Study Population

The analytic cohort was derived from patients diagnosed with stage 0-IV breast cancer at an urban academic medical center between 2007 and 2023.

The project linked multiple sources of clinical and survey information:

- EHR-derived biomarker data used to calculate allostatic load
- EHR-derived breast cancer treatment variables
- Patient-reported demographic and lifestyle questionnaire data
- Chronic illness and health behavior variables from survey sources

Patients were included in the analytic sample if they had at least 5 of 10 biometrics available for allostatic load calculation.

Final analytic sample:

- 2,426 patients initially identified
- 317 patients excluded because 6 or more allostatic load biometrics were missing
- 2,109 patients included in the final analytic cohort

---

## Allostatic Load Definition

Allostatic load was calculated using 10 biometrics across four physiologic systems.

| Physiologic System | Biomarkers |
|---|---|
| Cardiovascular | Systolic blood pressure, diastolic blood pressure, pulse |
| Metabolic | Body mass index, alkaline phosphatase, glucose, albumin |
| Renal | Creatinine, blood urea nitrogen |
| Immune | White blood cell count |

Each biomarker was dichotomized using clinically defined high-risk cutoffs. Participants received 1 point for each biomarker in the high-risk range. Points were summed to create a composite allostatic load score ranging from 0 to 10, with higher scores indicating greater physiologic dysregulation.

For regression analyses, allostatic load was dichotomized into high vs. low allostatic load based on the cohort median.

---

## High-Risk Biomarker Cutoffs

| Biomarker | High-Risk Cutoff |
|---|---|
| Systolic blood pressure | >= 140 mmHg |
| Diastolic blood pressure | >= 90 mmHg |
| Pulse | >= 100 bpm |
| BMI | > 25 kg/m^2 |
| Alkaline phosphatase | > 104 U/L |
| Glucose | > 100 mg/dL |
| Albumin | < 3.9 g/dL |
| Creatinine | > 0.95 mg/dL |
| Blood urea nitrogen | > 26 mg/dL |
| White blood cell count | > 9.42 x 10^3/uL |

---

## Analytic Workflow

The analysis was organized as a reproducible R workflow.

```text
Raw EHR and survey data
        ↓
Variable selection from EHR and questionnaire sources
        ↓
Data cleaning and harmonization
        ↓
Race/ethnicity, education, lifestyle, chronic illness, and treatment recoding
        ↓
Biomarker missingness assessment
        ↓
Multiple imputation using MICE
        ↓
Allostatic load score construction
        ↓
High vs. low allostatic load classification
        ↓
Baseline characteristics table
        ↓
Sequential multivariable logistic regression
        ↓
Model comparison, diagnostics, ROC curves, and forest plots
```

---

## Methods Overview

### Data Cleaning and Harmonization

A major component of this project was harmonizing variables across multiple EHR and questionnaire data sources.

Key cleaning steps included:

- Standardizing variable names using consistent snake_case formatting
- Harmonizing education categories across questionnaire versions
- Recoding smoking status into never, former, and current smoking
- Recoding alcohol use into never, former, and current alcohol use
- Recoding regular exercise, vitamin use, supplement use, and chronic illness variables
- Combining race and ethnicity fields into a unified race/ethnicity variable
- Combining lumpectomy and mastectomy indicators into a single breast surgery variable
- Converting biomarker values from mixed character/numeric formats into numeric values
- Winsorizing selected continuous variables for descriptive table presentation
- Creating an analysis-ready dataset for imputation and modeling

### Missing Data Strategy

Biomarker availability was evaluated before calculating allostatic load. Patients with fewer than 5 available biometrics were excluded from the analytic sample.

For eligible patients, missing values among the 10 allostatic load biometrics were imputed using multiple imputation by chained equations.

Imputation approach:

- Method: Multiple imputation by chained equations
- Imputation model: Predictive mean matching
- Number of imputed datasets: 20
- Number of iterations: 10
- Imputed variables: 10 allostatic load biometrics
- Allostatic load score calculated separately within each imputed dataset

Regression models were fit within each imputed dataset and pooled using Rubin's rules.

### Statistical Analysis

Participant characteristics were summarized overall and by low vs. high allostatic load group.

Descriptive comparisons used:

- Wilcoxon rank-sum tests for continuous variables
- Pearson chi-square tests for categorical variables
- Fisher's exact test for sparse categorical variables

The primary outcome was high allostatic load.

Sequential multivariable logistic regression models were fit to evaluate associations between candidate predictors and high allostatic load.

| Model | Covariates Included |
|---|---|
| Model 1: Demographic Model | Age, race/ethnicity, education, marital status |
| Model 2: Lifestyle Model | Model 1 + smoking, alcohol use, exercise, vitamin use, supplement use |
| Model 3: Disease Model | Model 2 + chronic illness |
| Model 4: Treatment Model | Model 3 + chemotherapy, hormonal therapy, targeted therapy, surgery, radiation therapy |
| Model 5: Parsimonious Model | Demographics + selected lifestyle factors + chronic illness + treatment variables |

Model evaluation included:

- Pooled odds ratios and 95% confidence intervals
- AUC across imputed datasets
- ROC curves
- D1 tests for nested model comparison with multiply imputed data
- AIC comparison
- Variance inflation factor / GVIF assessment for multicollinearity
- Forest plot visualization of odds ratios across models

---

## Key Findings

Among 2,109 eligible patients with breast cancer:

- 1,295 patients had low allostatic load
- 814 patients had high allostatic load

Key findings included:

- Older age at enrollment was consistently associated with higher odds of high allostatic load.
- Non-Hispanic Black patients had higher odds of high allostatic load compared with Non-Hispanic White patients.
- Chronic illness was strongly associated with higher odds of high allostatic load.
- Current alcohol use and vitamin use were associated with lower odds of high allostatic load, although these associations should be interpreted cautiously because of possible reverse causation and residual confounding.
- Regular exercise showed an inverse association in lifestyle-adjusted models, but the association attenuated after additional adjustment.
- Breast cancer treatment variables were not independently associated with high allostatic load after adjustment for demographic, lifestyle, and chronic illness factors.
- Adding lifestyle factors and chronic illness improved model fit, whereas adding treatment variables did not substantially improve explanatory value.

---

## Selected Adjusted Associations

| Predictor | Association with High Allostatic Load | Interpretation |
|---|---|---|
| Age at enrollment | OR = 1.03 | Older age was associated with higher odds of high allostatic load. |
| Non-Hispanic Black race/ethnicity | OR = 2.67 | Non-Hispanic Black patients had higher odds of high allostatic load compared with Non-Hispanic White patients. |
| Chronic illness | OR = 1.99 | Chronic illness was associated with higher odds of high allostatic load. |
| Current alcohol use | OR = 0.67 | Current alcohol use was associated with lower odds of high allostatic load, but this finding requires cautious interpretation. |
| Vitamin use | OR = 0.63 | Vitamin use was associated with lower odds of high allostatic load, but this finding may reflect residual confounding or health behavior patterns. |

---

## Figures and Outputs

The public-facing report includes summary-level figures generated from the internal working analysis workflow.

Expected public figures include:

- Biomarker availability by patient
- Biomarker missingness by biomarker
- ROC curves for sequential regression models
- Forest plot of odds ratios across models

Example paths:

```text
outputs/figures/figure2a_available_biometrics.png
outputs/figures/figure2b_biomarker_missingness.png
outputs/figures/roc_curves.png
outputs/figures/forest_plot_all_models.png
```

---

## Main Conclusion

This project suggests that high allostatic load among patients with breast cancer may be shaped more strongly by sociodemographic context, chronic illness burden, and selected lifestyle-related factors than by breast cancer treatment history alone.

These findings support the use of allostatic load as a biologically informed marker for studying chronic stress, health disparities, and physiologic vulnerability in clinical populations.

Future longitudinal research with repeated allostatic load measurements before, during, and after treatment may help clarify temporal relationships and evaluate whether lifestyle or supportive care interventions can reduce physiologic stress burden over time.

---

## Interpretation Notes

The association between Non-Hispanic Black race/ethnicity and high allostatic load should not be interpreted as a biological racial difference. Instead, it may reflect cumulative exposure to social, structural, environmental, and healthcare-related stressors that can become biologically embedded through physiologic dysregulation.

The inverse associations observed for current alcohol use and vitamin use should be interpreted cautiously. These findings may reflect residual confounding, differences in underlying health status, health behavior patterns, or reverse causation.

Treatment-related variables were not independently associated with high allostatic load after adjustment for demographic, lifestyle, and chronic illness factors. However, treatment findings should be interpreted as associative rather than causal because the timing of treatment relative to biomarker measurement may vary across patients.

---

## Relevance to Mental Health and Psychiatric Epidemiology

Although this project focuses on breast cancer, its conceptual framework is closely connected to mental health and psychiatric epidemiology.

Allostatic load represents one pathway through which chronic stress, social adversity, trauma, structural inequity, and behavioral risk factors may become biologically embedded. This makes the project relevant to research on:

- Chronic stress and physiologic dysregulation
- Social determinants of mental and physical health
- Health disparities and structural inequity
- Stress-related disease pathways
- Psychosocial and behavioral risk factors
- Cancer survivorship and mental health
- Biological embedding of adversity

The project demonstrates how clinical data can be used to study stress-related biological processes and how social and behavioral factors may shape physiologic risk in vulnerable patient populations.

---

## Repository Structure

```text
breast-cancer-allostatic-load-analysis/
├── README.md
├── .gitignore
├── breast-cancer-allostatic-load.Rproj
│
├── analysis/
│   ├── allostatic_load_public_report.Rmd
│   └── allostatic_load_working_report.Rmd
│
├── R/
│   ├── 00_setup.R
│   ├── 01_helper_functions.R
│   ├── 02_data_cleaning_functions.R
│   ├── 03_allostatic_load_functions.R
│   └── 04_modeling_functions.R
│
├── code/
│   ├── 01_create_biomarker_cutoff_table.R
│   ├── 02_clean_questionnaire_data.R
│   ├── 03_integrate_ehr_survey_data.R
│   ├── 04_clean_recode_analysis_dataset.R
│   ├── 05_missingness_and_mice.R
│   ├── 06_create_allostatic_load_score.R
│   ├── 07_baseline_characteristics.R
│   ├── 08_multivariable_models.R
│   └── 09_figures_and_export_tables.R
│
├── outputs/
│   ├── figures/
│   │   ├── figure2a_available_biometrics.png
│   │   ├── figure2b_biomarker_missingness.png
│   │   ├── roc_curves.png
│   │   └── forest_plot_all_models.png
│   └── tables/
│       ├── table1_biomarker_cutoffs.md
│       ├── table2_baseline_characteristics.md
│       └── table3_regression_summary.md
│
├── docs/
│   ├── data_dictionary.md
│   ├── analytic_workflow.md
│   ├── variable_harmonization_notes.md
│   └── privacy_note.md
│
└── reports/
    └── public_analysis_report.html
```

Note: The working report documents the internal analysis workflow and should remain private unless all patient-level information, local paths, internal file names, and restricted data references are removed.

---

## Reproducibility Notes

This repository separates the project into three layers:

1. **README**: high-level project overview and portfolio-facing summary
2. **Public report**: professional summary of the research question, methods, results, interpretation, and privacy protections
3. **Working analysis workflow**: internal reproducible workflow used to generate summary-level outputs

The public-facing report is designed to display methods and results without exposing protected patient-level data.

---

## Privacy and Data Availability

The original dataset used in this project contains patient-level clinical information and is not publicly available. This repository does not include:

- Raw EHR data
- Survey response files
- MRNs or patient identifiers
- Dates of birth
- Individual-level analytic datasets
- Imputed patient-level datasets
- Any protected health information

The public version of this repository is intended to demonstrate the analytic workflow, coding structure, statistical approach, and research interpretation using de-identified code structure and summary-level outputs only.

---

## Technical and Analytic Competencies

This project involved several technical and analytic components relevant to clinical data science and epidemiologic research.

### Clinical Data Management

- EHR-derived clinical data cleaning
- Survey and EHR data integration
- Clinical biomarker processing
- Treatment variable construction
- Data quality assessment
- Missingness evaluation

### R Programming and Reproducible Reporting

- Tidyverse-based data wrangling
- Reproducible R project organization
- R Markdown reporting
- Automated table and figure generation
- Separation of internal analysis workflow from public-facing reporting

### Statistical Methods

- Multiple imputation using MICE
- Biomarker-based composite score construction
- Descriptive statistics
- Group comparison tests
- Multivariable logistic regression
- Pooled inference using Rubin's rules
- ROC curve and AUC analysis
- Model comparison using D1 tests and AIC
- Multicollinearity diagnostics

### Epidemiologic Reasoning

- Translating a clinical question into an analytic framework
- Defining outcome and covariate domains
- Sequential model building
- Careful interpretation of associative rather than causal findings
- Consideration of residual confounding and reverse causation
- Health disparities interpretation
- Linking chronic stress biology with clinical outcomes

---

## Software and R Packages

The analysis was conducted in R.

Key packages used include:

- tidyverse
- readxl
- writexl
- janitor
- lubridate
- gtsummary
- flextable
- officer
- mice
- miceadds
- pROC
- car
- patchwork
- skimr
- here

---

## Author

Fang Wang

Clinical epidemiology and health data analytics project focused on EHR-based biomarker analysis, chronic stress physiology, cancer survivorship, and health disparities.

Research interests: clinical data science, cancer epidemiology, chronic stress, health disparities, mental health epidemiology, and psychiatric epidemiology.
