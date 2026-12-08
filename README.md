# Regular Multivitamin Use and Incident Coronary Heart Disease

## Project Description

This project examines the association between regular multivitamin use and incident coronary heart disease (CHD) using data from the NHANES I Epidemiologic Follow-up Study (NHEFS).

## Files Included

- `01_data_management.Rmd`: Code used to import, clean, merge and prepare the analytical datasets.
- `02_data_analysis.Rmd`: Code used to conduct statistical analyses.
- Original NHEFS data files: Raw datasets used for the study.
- `data/nhefs_prepared.rds`: Prepared analytical datasets.
- `data/nhefs_imputed_BMI.rds`: Saved multiple imputation object.
- `data/nhefs_cox_imputed_BMI.rds`: Saved Cox regression models from the 20 imputed datasets.
- `README.md`: This file.

## What the Code Does

- Imports, cleans and merges the NHEFS datasets.
- Applies eligibility criteria and defines study variables.
- Generates descriptive statistics.
- Performs Kaplan–Meier survival analysis and log-rank tests.
- Fits unadjusted and adjusted Cox regression models.
- Assesses model assumptions and effect modification.
- Conducts sensitivity analyses, including multiple imputation.
- Summarizes the main and sensitivity analysis results.

## How to Run the Code

1. Download the project folder and preserve its folder structure.
2. Open RStudio and set the working directory to the project folder.
3. Install the required R packages if they are not already installed.
4. Open and knit `01_data_management.Rmd`.
5. Open and knit `02_data_analysis.Rmd`.

The saved imputation and Cox regression model files are included to reduce computation time. If these files are unavailable, the analysis code will regenerate them.

R and package versions are documented in the session information section of the analysis file.

## Author

- Name: Dagmawi Shibeshi
- Course: Advanced Data Analysis
- Date: December 5 2026
