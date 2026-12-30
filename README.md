# Exploratory Data Analysis (EDA) – Titanic Dataset

## Project Overview

Exploratory Data Analysis (EDA) is a data analysis process used to understand datasets, identify patterns, examine data quality, calculate statistical summaries, and visualize information.

This project performs EDA on a Titanic passenger dataset using Python. It focuses on understanding passenger survival information through data cleaning, statistical analysis, and data visualization.

## Project Objectives

- Understand the structure of the dataset.
- Identify missing values and duplicate records.
- Perform data cleaning.
- Calculate statistical summaries.
- Analyse passenger survival information.
- Create meaningful data visualizations.
- Generate an HTML EDA report.
- Extract useful insights from the available data.

## Dataset Information

**Dataset:** Titanic Passenger Dataset

**Records:** 418

**Columns:** 2

The dataset contains the following columns:

| Column | Description |
|---|---|
| PassengerId | Unique passenger identification number |
| Survived | Passenger survival status (0 = No, 1 = Yes) |

**Dataset limitation:** This project uses a two-column Titanic dataset containing 418 records. Therefore, analysis of passenger age, gender, passenger class, fare, and other unavailable variables is not included.

## Technologies Used

- Python 3.14
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code

## Project Structure

```text
EDA Project/
│
├── dataset/
│   ├── original_dataset.csv
│   └── cleaned_dataset.csv
│
├── charts/
│   ├── survival_chart.png
│   ├── survival_pie_chart.png
│   ├── passenger_id_distribution.png
│   └── correlation_heatmap.png
│
├── notebooks/
│   └── EDA_Analysis.ipynb
│
├── reports/
│   └── eda_profile_report.html
│
├── src/
│   └── data_cleaning.py
│
├── README.md
└── requirements.txt
```

## Installation and Setup

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Open the project in VS Code and select the appropriate Python environment.

Open the notebook:

```text
notebooks/EDA_Analysis.ipynb
```

Run the notebook cells in sequential order.

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the Titanic CSV dataset using Pandas.
- Displayed the first five records.

### 2. Data Understanding
- Checked dataset dimensions.
- Examined column names and data types.
- Inspected dataset information.

### 3. Data Cleaning
- Checked missing values.
- Checked duplicate records.
- Removed duplicate rows.
- Created and saved a cleaned dataset.

### 4. Statistical Analysis
- Generated descriptive statistics.
- Calculated total passenger count.
- Analysed survival counts.
- Calculated survival and non-survival percentages.
- Checked unique passenger IDs.

### 5. Data Visualization
Created the following visualizations:

- Passenger Survival Count Chart
- Survival Percentage Pie Chart
- Passenger ID Distribution
- Correlation Heatmap

### 6. HTML Report
Generated a custom HTML report containing:
- Dataset overview
- Statistical summary
- Missing value information
- Survival analysis

**Note:** The HTML report is a custom Python-generated report, not a YData Profiling report.

## Key Insights

1. The dataset contains 418 passenger records.
2. Two variables are available for analysis.
3. PassengerId represents passenger identification.
4. Survived represents the passenger survival status.
5. Missing values were examined.
6. Duplicate records were checked and handled.
7. Survival counts and percentages were calculated.
8. Charts were created to understand the available information.

## Advantages

- Helps understand dataset structure.
- Identifies missing and duplicate records.
- Provides statistical summaries.
- Makes data easier to understand through visualization.
- Helps develop practical Python data analysis skills.

## Limitations

- Only two columns are available.
- Passenger demographic analysis cannot be performed.
- The dataset does not support a complete Titanic survival analysis.
- PassengerId is an identifier and does not provide meaningful passenger characteristics.

## Conclusion

This project demonstrates the fundamental process of Exploratory Data Analysis using Python.

Data cleaning, statistical analysis, visualization, and HTML report generation were performed using Pandas, NumPy, Matplotlib, and Seaborn.

The project helped develop practical knowledge of data preparation, data exploration, and visualization.


Exploratory Data Analysis Project | Python | Data Analytics
