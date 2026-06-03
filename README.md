# Customer Churn Prediction Using Machine Learning

## Dataset Generation

### Objective

The objective of this step is to generate a synthetic customer churn dataset for analysis and machine learning model development.

### Dataset Description

A dataset containing 100,000 customer records is created with demographic, financial, and behavioral information.

### Features Included

* Customer ID
* Age
* Gender
* Tenure
* Balance
* Credit Score
* Estimated Salary
* Number of Products
* Active Member Status
* Churn Status

### Importance

The generated dataset serves as the foundation for performing exploratory data analysis and building predictive models.

---

## Missing Value Analysis

### Objective

To identify whether the dataset contains any missing or null values.

### Description

Each column is examined to determine the number of missing values present. This ensures that the dataset is complete and ready for analysis.

### Importance

Handling missing values is essential for improving data quality and model performance.

### Conclusion

A dataset without missing values is more reliable for machine learning and statistical analysis.

---

## Data Type Inspection

### Objective

To examine the data types of all features in the dataset.

### Description

The data type of each column is analyzed to determine whether it is numerical or categorical.

### Importance

Understanding data types helps in selecting appropriate preprocessing and modeling techniques.

### Conclusion

Proper data type identification ensures accurate analysis and model implementation.

---

## Statistical Summary

### Objective

To obtain an overview of the numerical features.

### Description

Statistical measures such as count, mean, standard deviation, minimum value, maximum value, and quartiles are calculated.

### Importance

These statistics help understand data distribution and detect unusual values.

### Conclusion

The statistical summary provides a quick understanding of the dataset characteristics.

---

## Churn Distribution Analysis

### Objective

To analyze the distribution of customers who have churned and those who have remained.

### Description

The number of retained and churned customers is calculated and displayed.

### Importance

Understanding class distribution helps determine whether the dataset is balanced.

### Conclusion

The churn distribution provides insight into customer retention and attrition patterns.

---

## Churn Rate by Age

### Objective

To study the relationship between customer age and churn behavior.

### Description

Customers are grouped by age, and the average churn rate is calculated for each age group.

### Importance

This analysis helps identify age groups that are more likely to leave the organization.

### Conclusion

Age-based churn analysis supports targeted customer retention strategies.

---

## Churn Count Visualization

### Objective

To visually represent the number of churned and retained customers.

### Description

A bar chart is used to compare the frequency of churn and non-churn customers.

### Importance

Visual representation makes it easier to understand class distribution.

### Conclusion

The chart provides a clear overview of customer churn status.

---

## Age Distribution Analysis

### Objective

To understand the age distribution of customers.

### Description

A histogram is used to display the frequency of customers across different age groups.

### Importance

Age distribution analysis helps identify the dominant customer segments.

### Conclusion

The histogram provides insights into the demographic composition of customers.

---

## Balance vs Churn Analysis

### Objective

To examine the relationship between account balance and customer churn.

### Description

A scatter plot is used to compare customer balances with churn status.

### Importance

This analysis helps determine whether account balance influences customer decisions to leave.

### Conclusion

The visualization highlights patterns between customer balance and churn behavior.

---

## Correlation Heatmap

### Objective

To identify relationships among numerical variables in the dataset.

### Description

A correlation matrix is calculated and visualized using a heatmap. The heatmap displays the strength and direction of relationships between variables.

### Importance

Correlation analysis helps identify influential features and potential multicollinearity issues.

### Analyze Feature Relationships

The heatmap shows how strongly variables are related to one another.

### Identify Strong and Weak Correlations

High correlation values indicate strong relationships, while values near zero indicate weak relationships.

### Feature Selection for Machine Learning

Features with meaningful correlations can be selected for model training.

### Detect Multicollinearity

Highly correlated features can create redundancy and affect model performance.

### Conclusion and Insights

The correlation heatmap provides valuable insights into feature relationships and supports effective feature engineering and model development.



<img width="815" height="575" alt="image" src="https://github.com/user-attachments/assets/2cd8480e-c456-445b-852e-6dae9952cd6c" />



<img width="816" height="552" alt="image" src="https://github.com/user-attachments/assets/8a3be85d-1bdc-4b0b-92e7-d18a26dd8ba4" />


<img width="796" height="566" alt="image" src="https://github.com/user-attachments/assets/1ce95db1-e2bc-4ff2-956d-a0e951b70b6a" />



<img width="829" height="641" alt="image" src="https://github.com/user-attachments/assets/d3c93b38-2da1-4e14-a61d-659d047e2ff9" />


The Customer Churn Prediction project focuses on understanding customer behavior through data analysis and visualization techniques. Exploratory Data Analysis (EDA) helps uncover patterns, relationships, and factors influencing churn. The insights obtained from these analyses can be used to develop accurate machine learning models that support customer retention strategies and improve business decision-making.
