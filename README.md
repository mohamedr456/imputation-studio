# Imputation Studio

### An interactive data science laboratory for understanding missing data

**Data Science · Statistical Analysis · Data Visualization · AI-Assisted Development**

[Launch the interactive dashboard](https://mohamedr456.github.io/imputation-studio/) · [Explore the methodology](#experimental-methodology) · [Run locally](#getting-started)

Imputation Studio is an interactive educational web application that explores how missing-value imputation affects the **distribution, statistical properties, and reconstruction accuracy of real-world-style data**. Instead of treating missing-data handling as a mechanical preprocessing step, the project makes its consequences visible through reproducible experiments, connected visualizations, and live Python/pandas examples.

Developed by **Mohamed Rabea** as an independent practical project during the **Data Science & Machine Learning (AI)** training program at the **Egyptian Banking Institute (EBI)**.

## Table of contents

- [Learning and professional context](#learning-and-professional-context)
- [Problem and objectives](#problem-and-objectives)
- [Core capabilities](#core-capabilities)
- [Experimental methodology](#experimental-methodology)
- [Example experiment and findings](#example-experiment-and-findings)
- [Technical architecture](#technical-architecture)
- [AI-assisted engineering approach](#ai-assisted-engineering-approach)
- [Getting started](#getting-started)
- [Validation and limitations](#validation-and-limitations)
- [Author and acknowledgments](#author-and-acknowledgments)

## Learning and professional context

This project was developed during the 80-hour **Data Science & Machine Learning (AI)** training program at the [Egyptian Banking Institute (EBI)](https://ebi.gov.eg/) in December 2026. The program connects statistical foundations, data preparation, machine learning, and modern AI development with practical applications, including banking and financial services.

The broader course curriculum includes:

- Foundations of Data Science and Artificial Intelligence, mathematics, and statistics.
- Data manipulation, exploratory data analysis, visualization, and SQL.
- Supervised and unsupervised learning, dimensionality reduction (PCA), and deep learning.
- Natural Language Processing, Generative AI, and prompt engineering.
- Model deployment and MLOps.

Imputation Studio specifically applies the course's **data quality, statistical analysis, visualization, and prompt-engineering** concepts. It does not implement every topic in the wider curriculum, and it is an educational reconstruction experiment rather than a trained predictive ML model.

As a **Technology Presales & Delivery Consultant at Cubic Information Systems**, working with enterprise solutions in banking and financial services, I am particularly interested in connecting technical concepts to practical business problems. In customer analytics, lending, segmentation, or risk analysis, inconsistent treatment of missing income, credit scores, or customer attributes can influence subsequent model behavior and business decisions. This project uses synthetic data to demonstrate that problem safely.

## Problem and objectives

**Problem:** Missing data is common, and an imputation technique that completes a dataset may still distort its distribution, compress variance, weaken relationships, or introduce bias.

The objective is to provide a controlled, interactive environment in which learners can investigate these trade-offs and develop evidence-based intuition about preprocessing decisions.

The application enables users to:

1. Generate or import a dataset containing numerical and categorical features.
2. Simulate different missingness patterns and adjust the proportion of masked values.
3. Apply multiple statistical and group-based imputation techniques to the same missing records.
4. Examine how the techniques affect central tendency, dispersion, distribution shape, and recovery accuracy.
5. Inspect individual imputed records and reproduce the transformations using Python/pandas.
6. Select an appropriate method based on the feature, missingness assumptions, and analytical objective rather than relying on a universal rule.

## Core capabilities

| Capability | Implementation |
| --- | --- |
| Dataset laboratory | Four reproducible synthetic datasets: banking customers, retail transactions, education students, and healthcare visits; 600 records per preset. |
| Custom data | Browser-based CSV import (up to 2,000 data rows), automatic feature-type inference, grouping-column selection, and supported-variable selection. |
| Missingness simulation | MCAR, MAR, and MNAR scenarios, adjustable masking rate from 0% to 60%, deterministic seeds, and manual hide/restore controls. |
| Imputation engine | Mean, median, mode, group mean, group median, and group mode, restricted to appropriate feature types. |
| Interactive distributions | Stacked histogram columns and empirical density curves on the same probability-density scale; overlay and side-by-side views, adjustable bins, and optional known-reference and normal-guide layers. |
| Diagnostic visualizations | Method rankings, box plots, recovery scatter plots or categorical diagnostics, missingness heatmap, group-level missingness charts, and sensitivity curves. |
| Connected interactions | Hover tooltips, zoom, legend toggles, chart-to-record filtering, method selection from ranking bars, and missingness selection from sensitivity curves. |
| Statistical reporting | Mean, median, mode, sample standard deviation, sample variance, skewness, MAE, RMSE, categorical accuracy, and total variation distance, where applicable. |
| Reproducibility | Live pandas code, downloadable executable Python scripts, matching input CSVs, and imputed-data exports. |
| Learning experience | Worked examples, method explanations, missingness guidance, a mastery challenge, and prompt-engineering notes. |
| User experience | Responsive layout, persistent light/dark preference where browser storage is available, embedded visualization library, and client-side data processing. |

**Try the interface:** Open the live dashboard to explore the dark and light themes, interactive method comparisons, and responsive layout. A recorded walkthrough will be shared separately on LinkedIn.

## Experimental methodology

### 1. Understand the missingness mechanism

| Mechanism | Meaning | Simulation in this application |
| --- | --- | --- |
| MCAR | Missing Completely At Random | Randomly masks known values independently of their values or group. |
| MAR | Missing At Random, conditional on observed information | Changes masking probabilities according to an observed group. |
| MNAR | Missing Not At Random | Changes masking probabilities according to the hidden numerical value or category. |

These are **controlled simulations**, not automatic diagnoses of real-world missingness. In particular, MAR and MNAR generally cannot be distinguished from observed data alone without additional assumptions or evidence.

### 2. Compare appropriate imputation techniques

| Technique | Applicable data | Main trade-off |
| --- | --- | --- |
| Mean | Numerical | Preserves the observed mean but creates repeated central values and reduces dispersion. |
| Median | Numerical | More resistant to extreme values, but still concentrates probability mass. |
| Mode | Categorical or discrete numerical | Simple and valid for categories, but may exaggerate the dominant category. |
| Group mean | Numerical | Captures differences between observed groups; depends on adequate group data. |
| Group median | Numerical | Combines group-specific estimates with outlier resistance; sparse groups can be unstable. |
| Group mode | Categorical or discrete numerical | Uses group-specific frequent values; may overrepresent dominant categories within groups. |

Group-based techniques compute their statistics from **observed values only** and fall back to the global statistic when an applicable group has no observed target values. All applicable methods use the same masked records within each experiment for a fair comparison.

### 3. Visualize the effect rather than assume a distribution

The primary visualization combines a normalized histogram with **kernel density estimation (KDE)**. The histogram distinguishes retained observed values from newly imputed values. The density curves compare the observed, completed, and available known-reference distributions using consistent units.

KDE estimates a density from the data without assuming that the distribution is normal. A Gaussian curve is provided only as an optional reference when heuristic shape checks permit it; this is not a formal normality test. Categorical variables use frequency or proportion charts, not meaningless numerical summary statistics or bell curves.

### 4. Evaluate two different objectives

**Recovery accuracy** measures how closely the method reconstructs artificially hidden values whose true values are known. The application uses MAE and RMSE for numerical features and exact-match accuracy for categorical features.

**Distribution preservation** measures whether the completed feature retains the shape of the known reference distribution. Total variation distance compares probabilities across shared histogram bins or categorical labels; lower values indicate closer distributions on that representation.

A technique can perform well on one objective while performing worse on another. Real pre-existing blanks in uploaded data have unknown truth and are excluded from ground-truth reconstruction scoring.

## Example experiment and findings

Default reproducible banking experiment: **600 customers, annual income, 25% MCAR masking, seed 2026**.

| Statistic | Observed before | After mean imputation |
| --- | ---: | ---: |
| Available values | 450 | 600 |
| Missing values | 150 | 0 |
| Mean | $63,660.00 | $63,660.00 |
| Median | $58,900.00 | $63,660.00 |
| Sample standard deviation | $38,557.39 | $33,382.38 |
| Sample variance (USD squared) | 1,486,672,026.73 | 1,114,383,539.23 |

Mean imputation completes all 150 missing records, but the standard deviation falls by **13.42%** and the variance by approximately **25.04%**. The repeated fill value introduces a visible spike even though the observed mean stays unchanged.

The method comparison demonstrates why accuracy and distribution preservation should be evaluated separately:

| Imputation method | Recovery RMSE (lower is better) | Distribution distance (lower is better) |
| --- | ---: | ---: |
| Mean | $36,169.17 | 0.2083 |
| Median | $36,017.60 | 0.1917 |
| Mode | $36,017.60 | 0.1917 |
| **Group mean** | **$30,153.64** | 0.1450 |
| **Group median** | $30,266.37 | **0.1333** |
| Group mode | $41,628.41 | 0.1367 |

In this specific experiment, **group mean achieves the lowest RMSE**, while **group median achieves the lowest histogram-based total variation distance**. These results reflect the seeded synthetic data and selected missingness pattern; they are not universal rankings.

The values above were reproduced directly from the project's embedded numerical engine. Try another feature, seed, or missingness mechanism to see how the conclusions change.

## Technical architecture

| Technology | Role |
| --- | --- |
| HTML5 | Semantic application structure, form controls, accessible navigation, and documentation. |
| CSS3 | Responsive layouts, theme variables, component styling, and visual hierarchy. |
| Vanilla JavaScript | Seeded data generation, missingness simulation, statistical algorithms, experiment state, CSV processing, interactive filtering, and exports. |
| Plotly.js 3.3.1 | Interactive histograms, density lines, combination charts, scatter plots, box plots, heatmaps, and comparison plots. The library is embedded in the HTML. |
| Python and pandas | Exported, executable reference scripts for reproducing the browser's imputation transformations; Python is not required to run the web dashboard. |
| GitHub Pages | Intended static website deployment, with no backend or external API dependency. |

### Processing flow

```mermaid
flowchart LR
    A[Select or import dataset] --> B[Set missingness mechanism and seed]
    B --> C[Mask values and retain known reference]
    C --> D[Calculate imputers using observed data]
    D --> E[Reconstruct missing entries]
    E --> F[Calculate statistics and recovery metrics]
    F --> G[Update interactive charts and data explorer]
    G --> H[Export CSV and pandas script]
```

A shared experiment state connects the visualizations so that method comparisons, statistical metrics, and the record explorer describe the same underlying data. The application is self-contained: it runs locally in the browser without a server, API key, or runtime package installation. CSV uploads are processed on the client; no dataset is sent to an external service by the dashboard.

### Example pandas transformation

Group-based median imputation with a global fallback:

```python
import pandas as pd

df = pd.read_csv("imputation_input.csv", keep_default_na=False, na_values=[""])
col = "income"
group = "employment"

df[col] = pd.to_numeric(df[col], errors="coerce")
df[group] = df[group].astype("string")

global_fill = df[col].median()
group_fill = df.groupby(group, dropna=False)[col].transform("median")
df[col] = df[col].fillna(group_fill).fillna(global_fill)

df.to_csv("imputation_output.csv", index=False)
```

This illustrative example uses the banking column names. The application generates the exact code and matching input file for the currently selected dataset, target variable, and technique.

**Production ML consideration:** Split training and test data before fitting imputers. Learn preprocessing parameters from training data only, then apply those fitted transformations to validation and test data. The dashboard is a controlled educational experiment, not a substitute for leakage-safe model evaluation.

## AI-assisted engineering approach

A complementary objective was to apply the prompt-engineering principles covered in the EBI training to a practical software development task. The project was designed and iteratively developed with AI assistance, combining data science requirements with an explicit product and quality brief.

The workflow included defining the role, audience, objective, input, constraints, deliverables, and evaluation criteria; decomposing the work into statistical logic, visualization, interactions, and implementation; comparing alternative interface and chart designs; and refining the result through calculation checks, browser testing, visual inspection, and feedback.

The learning value is not simply generating HTML with an AI tool. It is specifying a meaningful analytical problem, assessing the validity of the implementation, identifying misleading representations, and directing the improvement of a working application against measurable requirements.

## Getting started

### Online

[Open Imputation Studio on GitHub Pages](https://mohamedr456.github.io/imputation-studio/)

### Run locally

```bash
git clone https://github.com/mohamedr456/imputation-studio.git
cd imputation-studio
```

Open `index.html` in a modern browser. Alternatively, download the HTML file directly from the repository and open it. No npm installation or Python environment is necessary for the dashboard.

### Reproduce an imputation with Python

1. Choose a dataset, variable, missingness mechanism, percentage, and imputation method.
2. Export the input CSV and Python script from **Live pandas code**.
3. Place both downloaded files in the same folder.
4. Install pandas if needed, then run the exported script (use its downloaded filename).

```bash
python -m pip install pandas
python impute.py
```

The generated output CSV can be compared with the dashboard's exported result. The browser and Python workflows use matching observed-value statistics.

### Repository structure

```text
imputation-studio/
├── index.html     # Self-contained interactive application
├── README.md      # Project documentation
├── LICENSE        # MIT license for original project code
└── .nojekyll      # Serve the static application directly on GitHub Pages
```

## Validation and limitations

Development review included statistical scenario testing, imputation invariants, independent pandas reproduction, chart interaction checks, CSV import/export, and light/dark and mobile layout inspection. The default numerical example in this README was additionally recalculated from the final embedded engine during preparation of this repository package.

Important boundaries:

- The preset datasets are synthetic and are intended to teach concepts, not estimate actual banking, retail, healthcare, or education outcomes.
- The application evaluates statistical and group-based single imputation; advanced techniques such as KNN, MICE, and model-based imputation are discussed as extensions rather than implemented.
- Recovery scores are meaningful only for masked records with known reference values. A completed real-world dataset is not evidence that its missing values were accurately recovered.
- Distribution distance depends on the representation used, including histogram binning. It cannot establish preservation of all multivariate relationships or downstream model performance.
- Uploaded CSVs are limited to 2,000 rows and supported feature types. The browser implementation is optimized for interactive teaching, not enterprise-scale preprocessing.
- This is an educational application, not a production credit-risk, clinical, or automated decision system. The development review is not formal human-participant usability testing or accessibility certification.

## References

- [Egyptian Banking Institute](https://ebi.gov.eg/) — training context.
- [pandas: Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html) — missing-data transformations.
- [scikit-learn: Imputation of missing values](https://scikit-learn.org/stable/modules/impute.html) — preprocessing methods and extensions.
- [scikit-learn: Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) — preprocessing leakage prevention.
- [Plotly.js documentation](https://plotly.com/javascript/) — interactive visualization.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — accessibility design guidance.

## Author and acknowledgments

**Mohamed Rabea**  
Technology Presales & Delivery Consultant — Cubic Information Systems  
Data Science & Machine Learning (AI) Trainee — Egyptian Banking Institute (EBI)  
[GitHub profile](https://github.com/mohamedr456)

This is an independent trainee project developed with AI assistance to demonstrate applied data science, visualization, and technical product development. It is not an official product or publication of EBI or Cubic Information Systems, and no organizational endorsement is implied. Institutional names and marks belong to their respective owners and are not licensed by this project's MIT license. Plotly.js is included under its existing MIT license. See [LICENSE](LICENSE) for the terms applicable to the original project code.

Feedback and constructive suggestions are welcome.
