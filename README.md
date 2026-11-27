
# Second-Hand Marketplace Data Analysis

> Data integration, data quality assessment, cleaning, exploratory data analysis, and insight discovery on a second-hand marketplace dataset.

## Overview

This project analyzes a second-hand marketplace dataset collected from individual student submissions. The main objective is to transform multiple heterogeneous datasets into a unified, consistent, and analysis-ready dataset, followed by exploratory analysis to investigate marketplace characteristics and relationships between item attributes and prices.

The project covers the complete data preparation and exploratory analysis pipeline, including data integration, missing-value handling, duplicate detection, inconsistency correction, invalid-value treatment, outlier detection, machine-learning-based imputation, and statistical analysis.

## Objectives

- Integrate multiple individual datasets into a unified dataset.
- Standardize column names, data types, categories, currencies, and text representations.
- Assess data quality and identify missing values, duplicates, inconsistencies, invalid values, and outliers.
- Apply appropriate cleaning and preprocessing techniques.
- Use machine-learning models to impute missing values.
- Perform univariate, bivariate, and multivariate exploratory data analysis.
- Investigate relationships between item characteristics and marketplace prices.
- Discover meaningful patterns and generate data-supported insights.

## Dataset

The dataset represents second-hand marketplace listings and contains information about items, including attributes such as:

- Item title
- Description
- Category
- Age
- Condition
- Price
- Currency

### Dataset Summary

| Metric | Value |
|---|---:|
| Initial observations | 1,801 |
| Student contributors | 120 |
| Initial unique categories | 126 |
| Records after duplicate removal | 1,800 |

The original dataset was assembled from individual student submissions and integrated into a unified dataset.

> **Data availability:** The original marketplace data and associated images may contain content that cannot be publicly redistributed. Data files are therefore included only where sharing is permitted. See `data/README.md` for details.

## Project Workflow

### 1. Data Integration

The integration process involved:

- Extracting and organizing submitted files.
- Processing CSV and Excel files.
- Standardizing column names.
- Assigning unique item and image identifiers.
- Organizing datasets and images.
- Verifying image-to-item relationships.
- Resolving mixed data types using custom preprocessing functions.
- Combining the individual submissions into a unified dataset.

The integrated dataset was saved as:

`marketplace_raw.csv`

### 2. Data Quality Assessment

The dataset was investigated for the following quality issues:

- Missing values
- Duplicate records
- Inconsistent categories and text representations
- Mixed data types
- Invalid values
- Unusually high or low prices and ages

### 3. Data Cleaning and Preprocessing

The following techniques were applied:

- Standardization of missing-value representations.
- Duplicate detection and removal.
- Category normalization and mapping.
- Currency standardization.
- Brand-name normalization.
- Invalid condition-score correction.
- Outlier detection using group-wise IQR.
- Machine-learning-based imputation of missing values.

### 4. Machine-Learning-Based Imputation

Machine-learning models were used to estimate missing values using information from other available features.

#### Numerical Features

Ridge Regression was used to impute:

- Age
- Price

Configuration:

- Alpha: `3`

#### Categorical Features

Logistic Regression was used to impute:

- Condition
- Currency
- Category

Configuration:

- Maximum iterations: `3000`

#### Feature Representation

The imputation pipeline incorporated:

- TF-IDF text features
- One-hot encoding for categorical features
- Median imputation for numerical flags

A total of **537 missing cells** were imputed.

The cleaned dataset was saved as:

`marketplace_cleaned.csv`

## Exploratory Data Analysis

The exploratory data analysis investigated the distributions of marketplace variables and relationships between item characteristics.

### Descriptive Statistics

#### Price

| Statistic | Value |
|---|---:|
| Minimum | 0.50 |
| Maximum | 800,000.00 |
| Mean | 2,942.07 |
| Median | 99.87 |
| Standard deviation | 27,256.46 |

#### Item Age

| Statistic | Value |
|---|---:|
| Mean age | 6.87 years |
| Median age | 3.87 years |

#### Condition Distribution

| Condition | Number of Items |
|---|---:|
| 1 | 41 |
| 2 | 144 |
| 3 | 453 |
| 4 | 769 |
| 5 | 393 |

#### Most Common Categories

| Category | Number of Items |
|---|---:|
| Electronics | 391 |
| Clothing and Accessories | 255 |
| Kitchen and Household Items | 248 |
| Furniture | 190 |

### Bivariate Analysis

The analysis investigated relationships between:

- Item condition and price
- Item age and price
- Item category and price
- Item category and condition

#### Condition and Price

The Spearman correlation between condition and price was:

- Correlation coefficient: `0.1078`
- p-value: `7.28 × 10⁻⁶`

Median prices across condition ratings:

| Condition | Median Price |
|---|---:|
| 1 | 40.00 |
| 2 | 52.50 |
| 3 | 70.00 |
| 4 | 100.00 |
| 5 | 106.97 |

These results indicate a weak positive association between item condition and price.

### Multivariate Analysis

Multivariate analysis was used to investigate relationships involving multiple item characteristics, including category, condition, age, and price.

The analysis aims to identify patterns that may not be apparent when examining individual variables independently.

## Visualizations

Visualizations are generated throughout the analysis notebook.

<!-- Add exported visualizations below when available -->

<!-- Example:
![Price Distribution](figures/price_distribution.png)
-->

## Tools and Technologies

- **Python**
- **Pandas** — data manipulation and integration
- **NumPy** — numerical operations
- **Matplotlib** — visualization
- **Seaborn** — statistical visualization
- **Scikit-learn** — machine-learning preprocessing and imputation
- **Jupyter Notebook** — interactive analysis

## Repository Structure

```text
second-hand-marketplace-data-analysis/
│
├── README.md
├── assignment2_analysis.ipynb
├── assignment2_report.pdf
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── README.md
│   └── processed/
│       └── marketplace_cleaned.csv
│
├── figures/
│   └── ...
│
└── src/
    └── ...
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/second-hand-marketplace-data-analysis.git
cd second-hand-marketplace-data-analysis
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook assignment2_analysis.ipynb
```

Alternatively, open the notebook using JupyterLab or VS Code.

## Results and Insights

The analysis provides an overview of marketplace prices, item ages, condition ratings, category representation, and relationships between item characteristics.

The results highlight the importance of careful data integration and preprocessing when working with real-world data. The cleaned dataset provides a foundation for further analysis of pricing patterns and marketplace behavior.

Additional insights and visualizations are documented in the analysis notebook and report.

## Limitations

Potential limitations include:

- Missing information in some item attributes.
- Unequal representation across categories.
- Subjectivity in item-condition ratings.
- Estimated item ages.
- Potential influence of extreme price observations.
- Limitations associated with machine-learning-based imputation.

These limitations should be considered when interpreting the analysis results.

## Academic Context

**Course:** ENCS5341 – Machine Learning and Data Science  
**Department:** Electrical and Computer Engineering  
**University:** Birzeit University  
**Assignment:** Assignment #2 – Data Integration, Cleaning, Exploratory Data Analysis, and Insight Discovery

## Author

**Othman Katout**

Computer Engineering Student  
Birzeit University

---

*This project was completed as part of the ENCS5341 Machine Learning and Data Science course.*
