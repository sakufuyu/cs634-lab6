# MSCS 634 Lab 6 - Association Rule Mining

## Overview
This lab applies Apriori and FP-Growth to a retail transaction dataset to find frequent itemsets and association rules.

## Dataset
The dataset contains over 500,000 retail transactions. After cleaning, about 485,000 records were used. Each record includes invoice number, product description, quantity, price, and country.

## Methods
- Data cleaning (remove missing values, cancellations, invalid values)
- Basket transformation (transaction-item matrix)
- Apriori algorithm
- FP-Growth algorithm
- Association rule generation

## Key Results
- Frequent itemsets: 145
- Association rules: 15
- Apriori runtime: ~0.47 seconds
- FP-Growth runtime: ~0.31 seconds

FP-Growth was faster while producing the same results.

## Conclusion
Both algorithms successfully identified patterns in the data. FP-Growth is more efficient and better suited for larger datasets.