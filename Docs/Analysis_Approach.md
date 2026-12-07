# Analysis Approach. Clinical Trial Analysis: A New Diabetes Medication

**Author:** Anuj Kumar  
**Project:** Clinical Trial Analysis: A New Diabetes Medication  
**Dataset:** `diabetes_medication_clinical_trial.csv`  
**Tools:** Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, SciPy and Statsmodels

---

## 1. Objective

The objective of this project was to conduct an exploratory data analysis (EDA) of a clinical-trial dataset comparing participants assigned to a diabetes medication treatment group with those assigned to a placebo group.

The analysis focused on changes in HbA1c measurements over a 24-week follow-up period, differences between treatment and placebo groups, participant characteristics, and recorded adverse-event categories.

The project aimed to identify patterns in the dataset, explore potential differences between the two groups, and apply statistical methods to investigate the observed relationships.

The analysis is exploratory and is not intended to establish clinical effectiveness or medication safety.

---

## 2. Dataset Overview

- **Source File:** `diabetes_medication_clinical_trial.csv`
- **Total Records:** 1,400
- **Total Columns:** 9
- **Unique Participants:** 200
- **Study Groups:** Treatment and Placebo
- **Measurement Period:** 0–24 weeks
- **Measurement Intervals:** 0, 4, 8, 12, 16, 20 and 24 weeks

### Key Variables

| Variable | Description |
|---|---|
| `subject_id` | Unique participant identifier |
| `group` | Treatment or placebo assignment |
| `age` | Participant age |
| `gender` | Participant gender |
| `duration_diabetes` | Duration of diabetes |
| `initial_hba1c` | Participant's initial HbA1c measurement |
| `hba1c` | Recorded HbA1c measurement at each time point |
| `time` | Follow-up time in weeks |
| `adverse_event` | Recorded adverse-event category |

The dataset contains repeated measurements for each participant across seven time points.

**Data quality observation:**

- The `adverse_event` column contains 1,123 missing values.
- The remaining columns are complete.
- Missing adverse-event entries were not automatically interpreted as an absence of adverse events.
- The original CSV was retained unchanged throughout the analysis.

---

## 3. Analysis Workflow

### Step 1: Environment Setup and Library Imports

The required Python libraries were imported to support data manipulation, visualisation and statistical analysis.

- `pandas` and `numpy` → Data manipulation and numerical operations.
- `matplotlib` and `seaborn` → Data visualisation.
- `scipy.stats` → Statistical testing.
- `statsmodels` → Statistical modelling and analysis of variance.

### Step 2: Data Loading

The dataset was imported into the Jupyter Notebook using `pd.read_csv()`.

A relative file path was used to make the notebook easier to run when the repository is downloaded, provided the original folder structure is maintained.

### Step 3: Initial Data Exploration

Initial exploratory checks were conducted to understand the dataset's structure and contents.

The following methods were used:

- `.head()` to inspect the first records.
- `.info()` to examine column names, data types and non-null values.
- `.describe()` to review descriptive statistics.
- `.shape` to identify the number of rows and columns.
- `.nunique()` to examine unique values.
- `.value_counts()` to inspect categorical distributions.

This stage established the dataset's structure before further analysis.

### Step 4: Missing Value Assessment

Missing values were examined across all columns.

The analysis identified missing entries in the `adverse_event` column.

Rather than automatically filling these values or treating them as evidence that no adverse event occurred, the missing entries were retained.

This approach avoided introducing unsupported assumptions into the dataset.

The HbA1c analysis was not restricted to participants with recorded adverse-event categories.

### Step 5: Data Preparation and Integrity

The original dataset was preserved, and a separate working copy was used for analytical operations.

This ensured that transformations and calculated variables did not modify the source CSV.

The participant identifiers and follow-up time points were also important when preparing the data for participant-level comparisons.

### Step 6: Descriptive Analysis of HbA1c

Descriptive statistics were used to examine HbA1c measurements across the treatment and placebo groups.

The analysis explored:

- Average HbA1c measurements.
- Distribution of HbA1c values.
- Differences between treatment and placebo groups.
- Changes in measurements across follow-up periods.

These comparisons provided an initial understanding of how HbA1c values varied throughout the study.

### Step 7: HbA1c Change from Baseline

Participant-level HbA1c changes were calculated by comparing each participant's follow-up measurements with their baseline measurement.

The calculation followed:

**HbA1c Change = Follow-up HbA1c − Baseline HbA1c**

A negative value represents a reduction in HbA1c relative to baseline, while a positive value represents an increase.

Calculating changes at participant level allowed the analysis to examine individual measurement patterns rather than relying exclusively on overall group averages.

### Step 8: Visualisation of HbA1c Trends

Visualisations were created to compare HbA1c measurements across the treatment and placebo groups.

The visual analysis focused on:

- HbA1c patterns across follow-up weeks.
- Differences between the two study groups.
- Distribution of HbA1c measurements.
- Changes relative to baseline.

Matplotlib and Seaborn were used to produce charts that communicate the analytical findings clearly.

### Step 9: Adverse-Event Exploration

The recorded adverse-event categories were examined to understand their distribution within the dataset.

The analysis used categorical frequency counts and visual comparisons to explore recorded adverse-event information.

Missing entries were excluded from analyses requiring a recorded adverse-event category.

**Important:** These results describe recorded categories only. They should not be interpreted as confirmed adverse-event incidence rates or as evidence that participants with missing entries experienced no adverse events.

### Step 10: Statistical Hypothesis Testing. Welch's Independent-Samples T-Test

Welch's independent-samples t-test was used to investigate whether the final available HbA1c measurements differed between the treatment and placebo groups.

To avoid treating all repeated measurements as independent observations, the comparison used one final available HbA1c measurement per participant.

Welch's t-test was selected because it does not require the two groups to have equal population variances.

The test examined whether the observed difference in group means was statistically significant.

### Step 11: Analysis of Variance (ANOVA)

An exploratory OLS-based analysis of variance was conducted to investigate variation in HbA1c measurements in relation to the study groups.

This provided an additional statistical perspective on potential group differences.

However, the dataset contains repeated observations from the same participants. The exploratory OLS analysis does not fully account for within-participant dependence and should therefore be interpreted cautiously.

### Step 12: Correlation Analysis

Pearson correlation was used to explore the relationship between diabetes duration and HbA1c change.

The correlation coefficient was calculated to examine the direction and strength of the linear relationship between these variables.

**Key Observation:**

- Pearson correlation between diabetes duration and HbA1c change: approximately **0.0012**.

This indicates an almost negligible linear relationship in the analysed data.

Correlation does not establish causation.

### Step 13: Conclusion and Interpretation

The findings were brought together to provide an overview of the dataset and the analytical patterns identified.

The project demonstrated how Python can be used to:

- Examine repeated clinical-trial measurements.
- Compare treatment and placebo groups.
- Calculate participant-level changes from baseline.
- Explore recorded adverse-event categories.
- Apply descriptive and inferential statistical methods.
- Communicate findings through visualisations.

The results remain exploratory and should not be interpreted as clinical recommendations or proof of medication effectiveness or safety.

---

## 4. Tools and Techniques Used

| Technique | Purpose |
|---|---|
| Data Profiling | Understand dataset structure and quality |
| Missing Value Assessment | Identify and assess incomplete records |
| Descriptive Statistics | Summarise HbA1c measurements |
| GroupBy Aggregation | Compare treatment and placebo groups |
| Baseline Change Calculation | Examine participant-level HbA1c changes |
| Bar Charts and Line Graphs | Visualise group comparisons and trends |
| Adverse-Event Frequency Analysis | Explore recorded adverse-event categories |
| Welch's Independent-Samples T-Test | Compare final available HbA1c measurements between groups |
| OLS-Based ANOVA | Conduct an exploratory analysis of group differences |
| Pearson Correlation | Examine the relationship between diabetes duration and HbA1c change |

---

## 5. Key Takeaways from the Approach

1. **Data Integrity First:** The original dataset was preserved, and missing adverse-event entries were not assigned unsupported meanings.

2. **Participant-Level Analysis:** Repeated measurements were considered when calculating changes from baseline and selecting the final-measurement comparison.

3. **Progressive Analysis:** The workflow moved from initial data exploration to descriptive analysis, visualisation and statistical testing.

4. **Visualisation and Statistics:** Graphical analysis was combined with statistical methods to explore patterns and potential group differences.

5. **Responsible Interpretation:** Statistical findings were interpreted within the limitations of the dataset and the analytical methods used.

---

## 6. Limitations and Considerations

- The dataset contains repeated measurements from the same participants. Statistical methods that assume independent observations may not fully represent this structure.
- The OLS-based ANOVA and row-level correlation are exploratory and do not fully account for within-participant dependence.
- The Welch's t-test compares one final available HbA1c measurement per participant rather than treating every repeated observation as independent.
- Missing adverse-event entries cannot automatically be interpreted as an absence of adverse events.
- Recorded adverse-event category counts do not establish confirmed adverse-event incidence.
- The dataset and analysis do not provide sufficient evidence to make clinical recommendations or establish medication effectiveness and safety.

---

## 7. Files Related to This Analysis

- **Full Interactive Analysis:** `Notebooks/Clinical_Trial_Analysis_.ipynb`
- **Original Dataset:** `Dataset/diabetes_medication_clinical_trial.csv`
- **Project Documentation:** `README.md`
- **Dependencies:** `requirements.txt`
- **Visual Outputs:** `Assets/`

---

*This document outlines the analytical workflow, statistical methods and data-handling decisions followed throughout the Clinical Trial Analysis project.*
