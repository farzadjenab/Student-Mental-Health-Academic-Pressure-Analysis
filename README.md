# Student Mental Health and Academic Pressure Analysis (2025 Survey)

## Overview

This project analyzes a dataset collected from students regarding their mental health and the pressures they experience due to their academic journey. The data highlights several aspects such as sleep patterns, causes of academic stress, academic pressure levels, and personal demographics (age, gender, education level). This analysis uses basic statistical techniques and visualizations to provide insights into the trends and correlations in the data.

## Dataset Description

The dataset consists of **35 records** and includes the following columns:

1. **Timestamp**: The timestamp of when the survey was completed.
2. **Age Group**: The age range of the respondent.
3. **Gender**: The gender of the respondent.
4. **Current Education Level**: The educational stage of the respondent (e.g., College, University).
5. **How much academic pressure do you feel?**: A self-reported measure of academic pressure on a scale from 1 to 5.
6. **How often do you feel stressed due to studies?**: The frequency with which the respondent feels stressed due to studies (e.g., "Sometimes," "Often").
7. **How many hours do you sleep on average per night?**: The average number of sleep hours per night.
8. **What is the main cause of your academic stress?**: The primary cause of stress, which may include factors like exams, financial issues, and others.

## Objective

The goal of this project is to:
- Explore and clean the data.
- Analyze the relationship between academic pressure, sleep patterns, and the causes of academic stress.
- Visualize the data to understand trends, such as how sleep influences academic pressure or which causes of stress are most commonly reported.

## Methodology

### Data Cleaning:
1. **Handling Missing Data**: We will identify and handle missing values in key columns.
2. **Standardization**: Textual data will be cleaned by stripping extra spaces, ensuring consistency (e.g., converting all text to lowercase), and dealing with common variations in text entries.

### Data Analysis:
1. **Descriptive Statistics**: Mean, median, and mode of key variables such as academic pressure and sleep patterns.
2. **Group Comparisons**: We will analyze how academic pressure varies across different groups (e.g., gender, age group, education level).
3. **Correlation Analysis**: We will explore the correlation between sleep patterns and academic pressure levels.

### Visualization:
We will use bar charts and histograms to:
1. Visualize the distribution of academic pressure.
2. Examine the relationship between sleep hours and academic pressure.
3. Identify the most common causes of stress as reported by students.

## Tools and Libraries Used

- **Python**: Primary programming language.
- **Pandas**: For data manipulation and analysis.
- **Matplotlib**: For visualizing the results.
- **NumPy**: For numerical operations and handling missing data.

## Getting Started

To replicate the analysis, follow these steps:

### Prerequisites

Ensure you have Python installed along with the required libraries:
bash
pip install pandas matplotlib numpy

### Running the Analysis

1. Download the dataset from the attached file and place it in the same directory as the Jupyter notebook.
2. Open the notebook and run the code blocks sequentially to clean, analyze, and visualize the data.
3. Make sure to check the results and explore different sections for insights into the relationships between academic pressure, sleep, and stress causes.

## Results and Insights

This dataset allows for a deeper understanding of how academic pressure impacts students' mental health. We will explore trends and patterns such as:
- The relationship between sleep duration and stress levels.
- The prevalence of financial stress versus exam-related pressure.
- Gender and age-based variations in stress and academic pressure.

## Conclusion

Through the analysis of this data, we aim to uncover valuable insights that can be used by educational institutions, mental health professionals, and policymakers to better support students in managing academic stress and improving their overall well-being.

## License

This project is licensed under the MIT License.

---