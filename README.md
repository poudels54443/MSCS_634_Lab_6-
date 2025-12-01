# MSCS 634 – Lab 6: Association Rule Mining with Apriori and FP-Growth
# Name: Safal Poudel
# Course: Advanced Big Data and Data Mining (MSCS-634-B01) - Second Bi-term
# Instructor: Prof. Satish Penmatsa

## Overview

This lab explores association rule mining techniques on a real-world transactional dataset using the Apriori and FP-Growth algorithms.  
The Online Retail dataset from the UCI Machine Learning Repository contains invoice-level transactions for a UK-based online gift retailer.  
The goal of the lab is to identify frequent itemsets, generate association rules, and use visualizations to interpret patterns and support data-driven decision making.

## Dataset

- **Name:** Online Retail  
- **Source:** UCI Machine Learning Repository  
- **Description:** Contains invoice-level records with fields such as InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, and CustomerID.  
- In this lab, only the invoice identifier and product description were used to build market basket style transactions.

## Steps Performed

1. **Data Preparation**
   - Loaded the Online Retail Excel file into a pandas DataFrame.
   - Selected and cleaned the `InvoiceNo` and `Description` columns.
   - Removed cancelled invoices and rows with missing values.
   - Grouped products by invoice to build a list of items per transaction.
   - Converted the transaction list into a one hot encoded matrix using `TransactionEncoder`.

2. **Exploratory Data Analysis**
   - Plotted the top most frequent items using Seaborn barplots.
   - Built a co-occurrence heatmap for the top ten items to visualize correlations between products.

3. **Frequent Itemset Mining with Apriori**
   - Applied the Apriori algorithm with a chosen minimum support threshold.
   - Computed frequent itemsets and sorted them by support.
   - Visualized the top frequent itemsets using Seaborn barplots.

4. **Frequent Itemset Mining with FP-Growth**
   - Applied the FP-Growth algorithm using the same minimum support.
   - Compared the number of itemsets and runtime with Apriori.
   - Visualized the top frequent itemsets discovered by FP-Growth.

5. **Association Rule Mining**
   - Generated association rules from the frequent itemsets using confidence as the primary metric.
   - Calculated support, confidence, and lift for each rule.
   - Visualized confidence versus lift to highlight strong and interesting rules.

6. **Comparative Analysis**
   - Compared the efficiency and outputs of Apriori and FP-Growth.
   - Discussed which algorithm performed faster on the dataset and why.
   - Interpreted several high-confidence, high-lift rules and their potential business implications.

## Key Insights

- A small number of items appear very frequently, indicating a core set of popular products.
- Frequent itemsets often consist of related products that are likely purchased together, which can be used for product bundling and promotions.
- Association rules with high confidence and lift highlight strong cross-selling opportunities and pairs of items that co-occur significantly more often than random chance.
- FP-Growth was more efficient than Apriori in mining frequent patterns on this dataset, due to its use of a compact FP-tree representation instead of generating many candidate itemsets.

## Challenges and Decisions

- **Choosing thresholds:** Selecting an appropriate minimum support and confidence required experimentation. Too high a threshold produced very few patterns, while too low a threshold produced too many.
- **Data cleaning:** Handling cancelled invoices, missing descriptions, and noisy product names was necessary to obtain meaningful patterns.
- **Performance:** The size of the dataset required attention to memory usage and runtime, especially for the Apriori algorithm. FP-Growth mitigated this issue by avoiding candidate explosion.
