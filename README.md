## **Exploratory Data Analysis(EDA) – Bank Marketing Analysis**

- This project performs Exploratory Data Analysis (EDA) on the Bank Marketing Analysis to understand customer behavior and identify the key factors that influence whether a customer subscribes to a term deposit.

- The analysis focuses on discovering patterns, relationships, and insights that can help banks improve marketing campaign effectiveness and customer targeting strategies.

## **Project Overview**

Banks often conduct marketing campaigns to promote financial products such as term deposits. However, not all campaigns are successful.

**This project explores the dataset to answer questions like :**

  - Which customers are more likely to subscribe to a term deposit?

  - What factors influence customer decisions?

  - How effective are marketing campaigns?

The project applies data cleaning, visualization, and statistical exploration to uncover meaningful insights.

## **Project Objectives**

- Understand customer characteristics influencing subscriptions.

- Identify patterns in marketing campaign effectiveness.

- Explore relationships between customer demographics and responses.

- Generate insights that support better business decision-making.

## **Dataset Information**

**Dataset Name :** Bank Marketing Dataset

**Source :** Kaggle

**Rows :** ~45,000+

**Columns :** 17

**Data Types :** Numerical and Categorical

## **Important Features**
- **Demographic Features**
  
    - **age** – Age of the customer.
  
    - **job** – Type of occupation of the customer.

    - **marital** – Marital status of the customer.

    - **education** – Education level of the customer.

- **Financial Features**

    - **balance** – Average yearly account balance.

    - **duration** – Call duration with the customer (seconds).

- **Campaign Features**

    - **campaign** – Number of contacts performed during the campaign.

    - **pdays** – Number of days since the client was last contacted.

    - **previous** – Number of contacts performed before the current campaign.

- **Contact Features**

    - **contact** – Type of communication (cellular or telephone).

- **Target Variable**

    - **y** – Indicates whether the customer subscribed to the term deposit (Yes / No).
  
## **Technologies Used**

- **Python** - Data Analysis Programming Language

- **Pandas** – Data manipulation

- **NumPy** – Numerical operations

- **Matplotlib** – Data visualization

- **Seaborn** – Statistical visualizations

- **Jupyter Notebook** - Interactive Coding Environment

## **Data Cleaning & Preparation**

**The following preprocessing steps were performed :**

- Checked dataset shape and structure.

- Verified data types.

- Checked for duplicate records.

- Checked for missing values.

- Identified `"unknown"` values in categorical columns.

**Findings :**

- No duplicate rows were found.

- No null values were present.

- Some categorical variables contain `"unknown"` values.

- Target variable y is imbalanced.

## **Exploratory Data Analysis**
### **1️) Univariate Analysis**

**Purpose :** Univariate analysis was used to understand the distribution of individual variables.

**Visualizations used :**

- Pie Charts

- Histograms

- Box Plots

**Key observations :**

- Most customers fall between 30–45 years.

- Call duration contains high-value outliers.

- Majority of customers did not subscribe to term deposits.

### **2️) Bivariate Analysis**

**Purpose :** This analysis explores relationships between two variables.

**Visualizations used :**

- Count Plots

- Scatter Plots

- Bar Charts

- Violin Plots

- Line Plots

**Key insights:**

- Longer call durations increase subscription probability.

- Fewer campaign contacts are more effective.

- Customers in management and technician roles show higher subscription rates.

- Students and retired customers have relatively higher success rates.

- Cellular calls lead to longer conversations than telephone calls.

### **3️) Multivariate Analysis**

**Purpose :** Multivariate analysis helps identify relationships between multiple variables.

**Visualizations used :**

- Pair Plot

- Correlation Heatmap

**Findings:**

- Most numerical variables show weak correlation.

- Call duration has the strongest relationship with subscription.

- Low multicollinearity between features.

## **Key Insights**

- Majority of customers did not subscribe, indicating class imbalance.

- Call duration is one of the strongest indicators of subscription.

- Customers with higher account balances show greater interest in term deposits.

- Most customers belong to the working-age group.

- High-balance customers appear as outliers but represent valuable segments.

## **Business Recommendations**

- Focus on high-engagement calls rather than repeated contacts.

- Prioritize mobile (cellular) communication channels.

- Target middle-aged working professionals.

- Identify and engage high-balance customers.

## **Conclusion**

Exploratory Data Analysis revealed several important patterns in customer behavior and marketing effectiveness.

**The insights generated can help banks :**

- Improve marketing campaign strategies.

- Target the right customers.

- Increase term deposit subscription rates.

The dataset is well-structured and suitable for further predictive modeling, such as building machine learning models for customer response prediction.
