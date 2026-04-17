# Retail Market Basket Analysis

A data analysis project that applies the **Apriori algorithm** to discover association rules between products purchased together, using a real-world online retail transaction dataset.

## Project Overview

This project analyzes over 500,000 retail transactions from an online store to uncover purchasing patterns and product affinities. Using the Apriori algorithm from `mlxtend`, the analysis identifies which items are frequently bought together, quantified by support, confidence, and lift metrics. These insights can inform cross-selling strategies, store layout optimization, and targeted promotions.

## Dataset

- **Source**: `Assignment-1_Data.csv` — a semicolon-delimited CSV with 522,064 transaction records
- **Columns**: `BillNo`, `Itemname`, `Quantity`, `Date`, `Price`, `CustomerID`, `Country`
- **Time Period**: December 2010 – December 2011
- **Geography**: Transactions across 29+ countries, with the United Kingdom accounting for the vast majority of sales

## Project Structure

1. **Data Loading & Cleaning**
   - Loaded and parsed the CSV with semicolon delimiter
   - Removed records with negative or zero quantity (returns/cancellations)
   - Removed records with zero price
   - Dropped non-product entries (`POSTAGE`, `DOTCOM POSTAGE`, `Adjust bad debt`, `Manual`)
   - Filled null `CustomerID` values
   - Extracted `Year` and `Month` from the `Date` column
   - Converted European-style price format (comma decimal) to float and computed a `Total price` column
   - Filtered to a full 12-month period (Jan–Dec 2011) by excluding partial Dec 2010 data

2. **Exploratory Data Analysis**
   - **Monthly sales trends**: Bar charts of total sales amount and quantity by month
   - **Country-level sales**: Interactive Plotly bar charts showing sales distribution across countries (UK dominates)
   - **Top items by revenue**: REGENCY CAKESTAND 3 TIER leads with ~24,654 in total price
   - **Top items by quantity**: PAPER CRAFT LITTLE BIRDIE and MEDIUM CERAMIC TOP STORAGE JAR top the list
   - **Most frequently purchased items**: WHITE HANGING HEART T-LIGHT HOLDER is the most frequently appearing item in transactions

3. **Market Basket Analysis (Apriori)**
   - Built a one-hot encoded basket matrix for UK transactions (largest market)
   - Applied the Apriori algorithm with a minimum support threshold of 3%
   - Generated association rules filtered by lift ≥ 1
   - Key findings:
     - **Highest Support**: JUMBO BAG PINK POLKADOT and JUMBO BAG RED RETROSPOT appear together in 5% of all transactions
     - **Highest Confidence**: 82% of customers who bought PINK REGENCY TEACUP AND SAUCER also bought GREEN REGENCY TEACUP AND SAUCER
     - **Highest Lift**: Customers buying PINK REGENCY TEACUP AND SAUCER are 15.5x more likely to also buy GREEN REGENCY TEACUP AND SAUCER
     - **Best combinations**: The Regency Teacup and Saucer variants (Pink, Green, Roses) form the strongest product affinity group, with lift values above 13 and confidence above 70%

## Technologies & Libraries

- **Python 3**
- **pandas** — data manipulation and cleaning
- **numpy** — numerical operations
- **matplotlib** & **seaborn** — static visualizations
- **plotly** — interactive charts
- **mlxtend** — Apriori algorithm and association rules mining

## Key Metrics Explained

| Metric | Definition |
|--------|-----------|
| **Support** | Proportion of transactions containing the item(s) |
| **Confidence** | Probability of purchasing the consequent given the antecedent was purchased |
| **Lift** | How much more likely the consequent is purchased with the antecedent vs. independently (lift > 1 indicates positive association) |

## How to Run

1. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

2. Open and run the notebook:
   ```bash
   jupyter notebook "Retail Market Basket Analysis.ipynb"
   ```

3. Ensure `Assignment-1_Data.csv` is in the same directory, or update the file path in the notebook accordingly.

## Business Implications

- **Cross-selling**: Items with high confidence and lift (e.g., Regency Teacup variants, Jumbo Bag variants) should be recommended together on the product page
- **Bundle offers**: Create promotional bundles for item pairs with strong associations (lift > 10)
- **Store layout**: Place highly associated items near each other in physical stores
- **Inventory planning**: Stock associated items proportionally since they tend to sell together
