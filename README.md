[[https://roadmap.sh/projects/titanic-eda-python](https://roadmap.sh/projects/titanic-eda-python)
](https://roadmap.sh/projects/titanic-eda-python)

Titanic Survival Analysis using Python
📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn. The primary objective is to investigate passenger survival patterns and understand how factors such as gender, passenger class, and age influenced survival outcomes.

The analysis involves inspecting dataset structure, identifying missing values, handling incomplete records, grouping passengers into age categories, calculating survival rates, and visualizing distributions through charts and histograms.

🎯 Project Objectives

The project addresses the following analytical tasks:

1. Inspect the dataset using shape, data types, and missing value analysis.
2. Identify and handle missing values in relevant columns.
3. Analyze survival rates based on gender.
4. Compare survival rates across different passenger classes.
5. Evaluate survival patterns across different age groups.
6. Compare survivor and non-survivor distributions using relative frequencies.
7. Create bar charts and histograms to communicate analytical findings.
8. Document observations and interpret results.

📂 Dataset Information

- **Dataset:** Titanic Passenger Dataset
- **Total Records:** 891
- **Total Columns:** 12
- **Target Variable:** Survived
- **Survival Encoding:** 1 = Survived, 0 = Did Not Survive

Key Dataset Columns

| Column | Description |
|---|---|
| PassengerId | Unique passenger identifier |
| Survived | Survival status |
| Pclass | Passenger class (1st, 2nd, 3rd) |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin identification |
| Embarked | Port of embarkation |

🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

🔍 Analysis & Methodology

1. Data Inspection
- Examined dataset dimensions using `shape`.
- Identified column data types using `dtypes`.
- Inspected records using `head()`.
- Evaluated missing values using `isnull().sum()`.

2. Missing Value Treatment
- Identified missing values in Age, Cabin, and Embarked columns.
- Used median imputation to handle missing passenger ages.
- Preserved missing values in columns not required for the survival analysis.

3. Survival Analysis by Gender
- Calculated survival percentages for male and female passengers.
- Compared survival rates using Pandas aggregation.
- Visualized differences using bar charts.

4. Survival Analysis by Passenger Class
- Grouped passengers into first, second, and third classes.
- Calculated class-wise survival rates.
- Compared survival outcomes across passenger classes.

5. Age Group Analysis
- Created age categories using `pd.cut()`.
- Classified passengers into Child, Teenager, Young Adult, Adult, and Senior groups.
- Calculated survival rates for each age group.

 6. Relative Frequency Analysis
- Used `pd.crosstab()` with `normalize='columns'` to compare passenger distributions among survivors and non-survivors.
- Evaluated gender, passenger class, and age group distributions.
- Presented comparisons using percentage-based visualizations.

7. Data Visualization
Created bar charts and histograms to analyze:
- Survival rates by gender.
- Survival rates by passenger class.
- Survival rates by age group.
- Relative frequency distributions of survivors and non-survivors.
- Age distribution among survivors and non-survivors.

📊 Key Findings

 Survival Rate by Gender

| Gender | Survival Rate |
|---|---:|
| Female | 74.20% |
| Male | 18.89% |

Female passengers had considerably higher survival rates than male passengers.

 Survival Rate by Passenger Class

| Passenger Class | Survival Rate |
|---|---:|
| First Class | 62.96% |
| Second Class | 47.28% |
| Third Class | 24.24% |

First-class passengers experienced the highest survival rate, while third-class passengers had the lowest.

### Survival Rate by Age Group

| Age Group | Survival Rate |
|---|---:|
| Child | 57.97% |
| Teenager | 42.86% |
| Young Adult | 35.33% |
| Adult | 40.00% |
| Senior | 22.73% |

Children recorded the highest survival rate among the defined age groups.

## 💡 Key Business Insights

1. Gender was strongly associated with survival outcomes, with female passengers recording substantially higher survival rates.
2. Passenger class showed a clear relationship with survival, as first-class passengers had better survival outcomes than third-class passengers.
3. Children demonstrated higher survival rates compared with most other age groups.
4. Relative frequency analysis highlighted differences in passenger composition between survivors and non-survivors.
5. Age, gender, and passenger class were important variables for understanding survival patterns.

## 📚 Pandas Concepts Demonstrated

- Data inspection and exploration
- Missing value identification and treatment
- Data filtering and grouping
- Aggregation using `groupby()` and `mean()`
- Age categorization using `pd.cut()`
- Categorical analysis using `value_counts()`
- Relative frequency analysis using `pd.crosstab()`
- Data visualization using Matplotlib and Seaborn

## 🚀 Conclusion

This project demonstrates practical applications of Exploratory Data Analysis using Python. By examining passenger demographics, class distribution, age groups, and survival outcomes, the analysis identifies meaningful patterns within the Titanic dataset.

The project strengthens practical skills in data manipulation, statistical analysis, categorical comparisons, relative frequency calculations, and data visualization. It also demonstrates how exploratory analysis can transform raw datasets into meaningful insights that support data-driven decision-making.

---

**Author:** Tanmay Harde

**Project Domain:** Data Analytics | Exploratory Data Analysis

**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn | Google Colab
