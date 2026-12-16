
# 🛒 Market Basket Analysis and Customer Segmentation Using Machine Learning

##  Project Overview

This project focuses on analyzing retail transaction data using **Unsupervised Machine Learning** techniques.

It combines two major concepts:

- **Customer Segmentation:** Groups customers based on their purchasing behaviour using Clustering Algorithms.
- **Market Basket Analysis:** Identifies products that are frequently purchased together using the Apriori Algorithm.

The main goal is to discover useful customer patterns and product relationships that can help businesses improve marketing strategies and make better business decisions.

---

##  Problem Statement

Retail businesses generate a large amount of transaction data every day.

- It is difficult to manually identify products that are frequently purchased together.
- Customer purchasing behaviour varies from one customer to another.
- Without proper segmentation, businesses cannot easily understand different customer groups.
- Businesses need better insights to improve product recommendations and marketing strategies.

This project uses Machine Learning techniques to discover product associations and meaningful customer segments.

---

##  Project Objectives

- To analyze retail transaction data and understand customer purchasing patterns.
- To clean and preprocess the retail dataset.
- To perform Exploratory Data Analysis (EDA).
- To identify frequently purchased product combinations.
- To generate Association Rules using Support, Confidence, and Lift.
- To apply Clustering Algorithms for customer segmentation.
- To identify meaningful customer groups.
- To support targeted marketing and better retail decision-making.

---

##  Dataset Information

**Dataset Name:** Online Retail Dataset  
**Source:** UCI Machine Learning Repository  
**File Format:** Excel (.xlsx)  
**Domain:** Retail / E-commerce

### Dataset Details

| Description | Information |
|---|---|
| Original Records | 541,909 |
| Original Attributes | 8 |
| Records after initial cleaning | 397,884 |
| Records after duplicate removal | 392,692 |
| Final Attributes | 9 |

### Important Dataset Attributes

| Column Name | Description |
|---|---|
| InvoiceNo | Unique transaction number |
| StockCode | Unique product code |
| Description | Product name |
| Quantity | Number of products purchased |
| InvoiceDate | Date and time of transaction |
| UnitPrice | Price of one product |
| CustomerID | Unique customer identification |
| Country | Customer's country |

### Feature Engineering

A new column named **TotalAmount** is created.

`TotalAmount = Quantity × UnitPrice`

---

##  Data Preprocessing

The following preprocessing steps are performed:

1. Handling missing Customer IDs.
2. Removing duplicate records.
3. Removing invalid Quantity values.
4. Removing invalid UnitPrice values.
5. Handling outliers using the IQR Method.
6. Creating the TotalAmount feature.

---

##  Exploratory Data Analysis (EDA)

EDA is performed to understand the retail dataset and discover useful patterns.

The analysis includes:

- Top Products Analysis
- Country-wise Sales Analysis
- Quantity Distribution
- Correlation Analysis
- Sales Trend Analysis

Visualizations are used to understand customer purchasing behaviour and product performance.

---

##  Machine Learning Techniques

This project uses two major techniques:

### 1. Customer Segmentation – Clustering

Clustering is used to group customers with similar purchasing behaviour.

**Algorithms Used:**

- Hierarchical Clustering
- K-Means Clustering

**K-Means Process:**

1. Customer-level data preparation.
2. Feature scaling using StandardScaler.
3. Finding the optimal number of clusters using the Elbow Method.
4. Applying K-Means Clustering.
5. Evaluating the model using the Silhouette Score.

**Final Number of Clusters:** 4

### Model Comparison

| Algorithm | Silhouette Score |
|---|---:|
| Hierarchical Clustering | 0.6620 |
| K-Means Clustering | 0.7858 |

**Result:** K-Means achieved a higher Silhouette Score and performed better than Hierarchical Clustering in this project.

---

### 2. Market Basket Analysis – Apriori Algorithm

Market Basket Analysis identifies products that are frequently purchased together.

**Steps Performed:**

1. Grouping products by InvoiceNo.
2. Creating customer transaction lists.
3. Applying TransactionEncoder.
4. Generating frequent itemsets using the Apriori Algorithm.
5. Generating Association Rules.
6. Sorting rules according to Lift.

### Association Rule Metrics

| Metric | Description | Threshold |
|---|---|---:|
| Support | Frequency of an itemset in all transactions | 0.02 |
| Confidence | Probability of purchasing B when A is purchased | 0.30 |
| Lift | Strength of association between products | Greater than 1 |

### Example Result

The analysis identifies associations between Regency Teacup products, such as:

**PINK REGENCY TEACUP AND SAUCER → GREEN REGENCY TEACUP AND SAUCER**

This indicates a strong relationship between these products in the analyzed transactions.

---

##  Business Applications

The results of this project can help businesses in:

- **Product Recommendations:** Suggesting related products to customers.
- **Cross-Selling:** Encouraging customers to purchase associated products.
- **Targeted Marketing:** Creating marketing strategies for different customer segments.
- **Product Bundling:** Offering frequently purchased products together.
- **Inventory Planning:** Understanding product demand and purchasing patterns.

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Mlxtend
- Joblib
- Jupyter Notebook

---

##  Project Limitations

- Apriori may require high memory when processing large transaction datasets.
- Guest customers without Customer IDs cannot be tracked in customer segmentation.
- The project uses historical transaction data rather than real-time data.
- Association rules depend on selected Support and Confidence thresholds.
- Customer segmentation uses limited purchasing features.

---

##  Future Scope

- Adding more customer-related features for better segmentation.
- Implementing RFM Analysis.
- Developing a personalized product recommendation system.
- Exploring other clustering algorithms.
- Creating an interactive dashboard using Power BI, Tableau, or Streamlit.
- Extending the analysis to real-time retail transaction data.

---

##  Conclusion

This project demonstrates how Machine Learning techniques can transform raw retail transaction data into meaningful business insights.

By using Hierarchical Clustering and K-Means, customers are grouped according to their purchasing behaviour.

The Apriori Algorithm identifies frequently purchased product combinations and generates useful Association Rules.

The results can support product recommendations, cross-selling, targeted marketing, and better retail decision-making.

---

##  References

- UCI Machine Learning Repository – Online Retail Dataset
- Python Documentation
- Pandas Documentation
- NumPy Documentation
- Matplotlib Documentation
- Seaborn Documentation
- Scikit-learn Documentation
- Mlxtend Documentation

---

##  Project Team

**Project Title:** Market Basket Analysis and Customer Segmentation Using Machine Learning

**Team Members:**

1. Maisuriya Diya Arjunbhai (8293)
2. Ahir Diya Bhartbhai (8186)
3. Dhole Neha Bhartbhai (8200)

**Course:** BCA Data Science  
**College:** Vidya Bharti Trust College

---

##  Acknowledgement

We would like to thank our college faculty and everyone who supported us in completing this project.

Thank you for visiting our project repository!
