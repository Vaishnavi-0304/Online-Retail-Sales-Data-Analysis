# Online Retail Sales Data Analysis Using Python

## Project Overview
This project analyzes a real-world online retail transaction dataset from the UCI Machine Learning Repository. The analysis explores sales performance, product trends, country-wise sales, and monthly patterns.

## Tools
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Dataset
The notebook downloads the original `Online Retail.xlsx` workbook from UCI when it runs. The dataset contains 541,909 transaction records from a UK-based online retailer, covering 1 December 2010 to 9 December 2011.

Official source: https://archive.ics.uci.edu/dataset/352/online+retail  
Citation: Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33  
License: CC BY 4.0.

## How to Run
1. Open the notebook in Google Colab.
2. Select Runtime → Run all.
3. The notebook downloads the dataset from UCI automatically.
4. Wait for all cells and charts to finish.

## Analysis Included
- Dataset exploration and descriptive statistics
- Missing-value and duplicate checks
- Data cleaning with documented rules
- Filtering, sorting, grouping, and aggregation
- Revenue and product analysis
- Monthly and country-wise sales analysis
- Correlation analysis
- Visualizations and business summary

## Important Cleaning Notes
For the main positive-sales analysis, the notebook removes duplicate rows, records without Description or CustomerID, cancelled invoices, non-positive quantities, and non-positive unit prices. These are explicit analysis choices; the original downloaded workbook is not changed.
