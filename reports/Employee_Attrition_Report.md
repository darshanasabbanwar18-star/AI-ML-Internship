Employee Attrition Analysis Report

1. Introduction

Employee attrition refers to the situation in which employees leave an organization. High employee attrition can increase recruitment costs, affect productivity, and create challenges for organizations.

This project explores employee attrition using the IBM HR Analytics Employee Attrition dataset.

2. Objectives

- Understand the employee dataset.
- Identify patterns related to employee attrition.
- Analyze attrition across departments.
- Study the relationship between overtime and attrition.
- Explore job satisfaction and employee age.
- Visualize numerical relationships using a correlation heatmap.

3. Dataset Description

The dataset contains employee-related information, including:

- Age
- Department
- Job Role
- Monthly Income
- Job Satisfaction
- Work Experience
- OverTime
- Attrition

The target variable is Attrition, which indicates whether an employee left the organization.

4. Data Cleaning and Preparation

The following activities were performed:

- Loaded the CSV dataset using Pandas.
- Examined the dataset structure and column names.
- Checked for missing values.
- Checked for duplicate records.
- Selected numerical columns for correlation analysis.

5. Exploratory Data Analysis

5.1 Employee Attrition Distribution

A count plot was created to compare employees who left the organization with those who stayed.

5.2 Attrition by Department

A bar chart was created to examine employee attrition across different departments.

5.3 Overtime Analysis

Employees were grouped according to overtime status to examine its relationship with attrition.

5.4 Job Satisfaction Analysis

Job satisfaction levels were compared with employee attrition to identify possible patterns.

5.5 Age Distribution Analysis

The age distributions of employees who left and employees who stayed were compared using histograms.

5.6 Correlation Analysis

A correlation heatmap was created using numerical columns to examine relationships among employee attributes.

6. Key Observations

1. Overall Attrition: Out of 1,470 employees, 237 employees left the organization, representing an attrition rate of 16.12%. The remaining 1,233 employees (83.88%) stayed.
2. Department Analysis: Research & Development recorded 133 employees leaving, Sales recorded 92, and Human Resources recorded 12. These are raw counts; department sizes differ.
3. Overtime Analysis: Among employees who worked overtime, 127 left and 289 stayed. Among employees who did not work overtime, 110 left and 944 stayed. This suggests a higher attrition proportion among overtime workers.
4. Age Analysis: The average age of employees who left was 33.61 years, compared with 37.56 years for employees who   stayed.
5. Job Satisfaction: Job satisfaction was explored across four levels to compare employees who left and stayed.
6. Correlation Analysis: A correlation heatmap was created to examine relationships among numerical employee attributes.

7. Conclusion

The exploratory data analysis identified several patterns associated with employee attrition. The dataset shows an overall attrition rate of 16.12%. Employees working overtime had a higher attrition proportion than employees not working overtime, and employees who left had a lower average age than those who stayed.

These findings are exploratory and do not establish that any factor causes employees to leave. Further statistical analysis and machine learning can help investigate these patterns.
8. Tools and Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

9. Conclusion

This project demonstrates how Python libraries can be used to load, explore, analyze, and visualize employee data.

The exploratory analysis provides an initial understanding of employee attrition patterns and can serve as a foundation for developing an employee attrition prediction model in a future project.

10. Future Scope

- Perform deeper statistical analysis.
- Identify important factors associated with attrition.
- Apply machine learning classification algorithms.
- Build an employee attrition prediction system.
- Evaluate model performance using appropriate metrics.