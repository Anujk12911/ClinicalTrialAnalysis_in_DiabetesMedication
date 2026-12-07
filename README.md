# ClinicalTrialAnalysis_in_DiabetesMedication

# Clinical Trial Analysis: A New Diabetes Medication

**Author:** Anuj Kumar  
**Project Type:** Clinical Trial Data Analysis  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels and Jupyter Notebook

---

An exploratory data analysis examining HbA1c measurements, participant characteristics and recorded adverse-event categories in a clinical trial comparing a new diabetes medication against a placebo.

This project uses Python and Jupyter Notebook to investigate clinical trial data from **200 participants across a 24-week follow-up period**, exploring treatment and placebo groups through descriptive statistics, data visualisation and statistical hypothesis testing.

---

## Project Overview

The analysis investigates the potential impact of a new diabetes medication using a clinical trial dataset containing **1,400 records across 9 attributes**.

The dataset includes repeated HbA1c measurements collected from participants assigned to either a treatment or placebo group at seven measurement points.

The exploratory data analysis (EDA) examines participant characteristics, changes in HbA1c measurements, differences between study groups and recorded adverse-event categories.

### What this project covers

- Loading and exploring clinical trial data using Python.
- Examining dataset structure, data types and missing values.
- Assessing participant demographics and baseline characteristics.
- Calculating average HbA1c measurements across treatment and placebo groups.
- Investigating participant-level HbA1c changes from baseline.
- Exploring HbA1c patterns across the 24-week follow-up period.
- Comparing HbA1c distributions between treatment and placebo groups.
- Examining recorded adverse-event categories.
- Statistical hypothesis testing using Welch's independent samples t-test.
- Exploratory ANOVA to investigate differences in HbA1c measurements.
- Chi-square testing to examine associations between study groups and recorded adverse-event categories.
- Pearson correlation analysis to investigate relationships between numerical variables.
- Developing visual summaries using bar charts, line graphs, boxplots and scatterplots.
- Documenting the analytical methodology, statistical interpretation and limitations.

---

## Repository Structure

```text
Clinical-Trial-Diabetes-Analysis/
│
├── Dataset/
│   └── diabetes_medication_clinical_trial.csv
│
├── Assets/                   # Screenshots and visual outputs
│
├── Notebooks/                        # Full Jupyter Notebook analysis
│   └── Clinical_Trial_Analysis_Professional.ipynb
│
├── Docs/                             # Additional project documentation
│
├── .gitignore                        # Git ignore rules
├── LICENSE                           # Project licence, if included
├── README.md                         # Project overview and documentation
└── requirements.txt                  # Python dependencies
```

---

## Analysis Approach

The project follows a structured analytical workflow, beginning with data exploration and preparation before progressing to visualisation and statistical investigation.

### 1. Data Loading and Exploration

- Importing the required Python libraries.
- Loading the clinical trial CSV dataset.
- Examining the first and last records.
- Reviewing dataset dimensions and variable information.
- Generating descriptive statistics for numerical and categorical variables.

### 2. Data Quality and Preparation

- Identifying missing values.
- Examining variable data types.
- Preparing numerical and categorical variables.
- Preserving the original dataset.
- Retaining missing adverse-event entries rather than automatically treating them as confirmed absences.

### 3. Exploratory Data Analysis

- Calculating average HbA1c measurements by study group.
- Comparing treatment and placebo group measurements.
- Calculating participant-level HbA1c changes from baseline.
- Investigating HbA1c trends across follow-up periods.
- Examining recorded adverse-event categories.

### 4. Statistical Analysis

- Applying Welch's independent samples t-test to compare final available HbA1c measurements between groups.
- Using exploratory OLS ANOVA to investigate differences in HbA1c measurements.
- Applying a chi-square test to examine associations between study group and recorded adverse-event categories.
- Calculating Pearson correlation coefficients to explore relationships between numerical variables.

### 5. Data Visualisation

- Line charts illustrating HbA1c trends.
- Boxplots comparing treatment and placebo distributions.
- Bar charts displaying recorded adverse-event categories.
- Scatterplots exploring relationships between numerical variables.
- Age-group comparisons using boxplots.

---

## Dataset Information

**File:** `diabetes_medication_clinical_trial.csv`

**Dataset size:** 1,400 records  
**Attributes:** 9  
**Unique participants:** 200  
**Study groups:** Treatment and Placebo  
**Follow-up period:** 24 weeks

### Dataset Variables

| Column | Description |
|---|---|
| subject_id | Unique participant identifier |
| group | Treatment or placebo group |
| age | Participant age |
| gender | Participant gender |
| duration_diabetes | Duration of diabetes |
| initial_hba1c | Baseline HbA1c measurement |
| hba1c | HbA1c measurement at each follow-up |
| time | Follow-up measurement time |
| adverse_event | Recorded adverse-event category |

The dataset contains repeated measurements for each participant at seven follow-up points:

**0, 4, 8, 12, 16, 20 and 24 weeks.**

There are 100 participants in each study group.

The original CSV file is retained unchanged in the `Dataset/` folder.

**Data quality consideration:** Missing values are present in the `adverse_event` column. These entries are not automatically interpreted as evidence that no adverse event occurred. They are retained as missing values in the main dataset.

---

## Statistical Analysis and Methodology

The project applies several statistical techniques to investigate differences and relationships within the clinical trial dataset.

| Statistical Method | Purpose |
|---|---|
| Descriptive Statistics | Summarising numerical and categorical variables |
| Welch's Independent Samples t-test | Comparing final available HbA1c measurements between treatment and placebo participants |
| OLS ANOVA | Exploratory investigation of HbA1c differences across study groups |
| Chi-square Test | Examining associations between study groups and recorded adverse-event categories |
| Pearson Correlation | Investigating linear relationships between numerical variables |

### Important Methodological Considerations

- Participants contribute repeated measurements, meaning observations are not statistically independent.
- The final-measurement Welch's t-test uses one final available HbA1c measurement per participant.
- The exploratory OLS ANOVA and row-level correlation do not fully account for within-participant dependence.
- The chi-square analysis compares recorded adverse-event categories rather than confirmed adverse-event incidence rates.
- Statistical associations should not be interpreted as proof of causation.

---

## How to Run the Analysis

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   cd Clinical-Trial-Analysis
   ```

2. Install the required dependencies:

   ```bash
   pip install -r Requirements.txt
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open the analysis notebook:

   ```text
   Notebooks/Clinical_Trial_Analysis_.ipynb
   ```

5. Run the notebook cells sequentially, from top to bottom.

The notebook uses a relative file path to load the dataset from the `Dataset/` directory. Maintain the repository folder structure when running the analysis.

---

## Technologies Used

- **Python** . Main programming language for data analysis.
- **Pandas** . Data loading, manipulation and preparation.
- **NumPy** . Numerical operations and calculations.
- **Matplotlib** . Data visualisation and graphical representation.
- **Seaborn** . Statistical visualisation and distribution analysis.
- **SciPy** . Statistical hypothesis testing.
- **Statsmodels** . Regression analysis and ANOVA.
- **Jupyter Notebook** . Interactive analysis, code execution and documentation.

---

## Visual Outputs

Visualisations generated during the analysis are intended to be stored in the `Visualisations/` folder.

These include:

- HbA1c trends across treatment and placebo groups.
- HbA1c distribution comparisons.
- Recorded adverse-event category distributions.
- Relationships between numerical variables.
- HbA1c comparisons across participant age groups.

The executed Jupyter Notebook contains the complete analytical workflow, code, visualisations, statistical outputs and interpretations.

---

## Limitations and Interpretation

This project is an educational data analytics exercise rather than a formal clinical evaluation.

The repeated-measures structure of the dataset presents an important statistical consideration. Analyses that treat every measurement as independent may produce misleading estimates of uncertainty.

Furthermore, missing adverse-event entries cannot be assumed to represent the absence of adverse events.

The statistical results should therefore be interpreted cautiously and should not be used as evidence of clinical effectiveness, medication safety or treatment recommendations.

---

## License

This project is intended for educational and portfolio purposes.

A licence should be added to the repository if the project is distributed under specific reuse terms. The dataset's original licence and redistribution permissions should also be respected.

---

## Author

**Anuj Kumar**

MSc Information Technology | Data Analyst | Business Analyst

Interested in data analytics, business intelligence, statistical analysis and transforming complex datasets into meaningful insights.

**GitHub:** [Anuj Kumar](https://github.com/Anujk12911)

---
