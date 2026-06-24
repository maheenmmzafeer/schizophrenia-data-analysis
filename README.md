# Schizophrenia Data Analysis

Academic project exploring patterns related to schizophrenia diagnosis in a 10,000-record patient dataset.

## Project Overview

This repository presents an exploratory data analysis of patient-level records to understand how schizophrenia diagnosis relates to age, gender, family history and substance use. The analysis uses pandas-based data preparation, frequency tables, visual summaries and chi-square testing to highlight the strongest relationships in the dataset.

## Problem Statement

Determining which patient characteristics are associated with schizophrenia diagnosis and which groups show the clearest differences in diagnosis rates.

## Objectives

- Explore the overall diagnosis distribution
- Compare diagnosis rates across gender and age
- Assess family history and substance use as potential factors
- Summarize the findings with charts, tables and statistical tests

## Dataset Description

- 10,000 patient records
- 20 columns
- Key fields used in the analysis include age, gender, family history, substance use and diagnosis status

## Tools and Technologies

- Python
- Jupyter Notebook
- pandas
- matplotlib
- seaborn
- SciPy

## Exploratory Data Analysis

The analysis includes:

- overall diagnosis counts
- gender-based diagnosis comparisons
- age-based diagnosis comparisons
- family history comparisons
- substance use comparisons
- percentage tables for the main categorical variables

## Statistical Analysis Performed

The notebook applies chi-square testing to the categorical relationships explored in the project, including gender, age, family history and substance use.

## Visualizations Generated

The generated figures are stored in `visuals/`:

- [Diagnosis Distribution](visuals/diagnosis_distribution.png)
- [Diagnosis by Gender](visuals/diagnosis_by_gender.png)
- [Diagnosis by Age](visuals/diagnosis_by_age.png)
- [Diagnosis by Family History](visuals/diagnosis_by_family_history.png)
- [Diagnosis by Substance Use](visuals/diagnosis_by_substance_use.png)
- [Diagnosis Tables](visuals/diagnosis_tables.png)
- [Chi-square Results](visuals/chi_square_results.png)

## Key Findings

- 2,887 patients were diagnosed with schizophrenia and 7,113 were not.
- Diagnosis rates were very similar by gender: 28.7% for females and 29.1% for males.
- Family history showed a strong difference in diagnosis rates: 16.7% for patients without family history and 54.7% for patients with family history.
- Substance use also showed a strong difference in diagnosis rates: 22.5% for patients without substance use and 51.6% for patients with substance use.
- Age did not show a meaningful association in the chi-square test used in the notebook.

## Skills Demonstrated

- Data cleaning and preparation
- Exploratory data analysis
- Statistical testing with chi-square analysis
- Data visualization and interpretation
- Organizing reproducible notebook-based analysis
- Communicating findings clearly for a non-technical audience

## Project Structure

- `notebook/` - main analysis notebook
- `data/` - shared dataset used in the analysis
- `visuals/` - exported PNG charts and figures
- `archive/legacy/` - original coursework folders kept for reference

## Notes

The repository preserves the original coursework materials in `archive/legacy/`, while the cleaned portfolio project is presented in the folders listed above.