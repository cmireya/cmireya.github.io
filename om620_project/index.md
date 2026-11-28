
---
layout: default
title: Inventory Analysis and Safety Stock Optimization
---

# Inventory Analysis and Safety Stock Optimization

**Course:** OM 620

**Program:** Master of Science in Business Analytics

**University:** California State University San Marcos

---

## Introduction

As part of my OM 620 coursework, I completed a series of assignments focused on using Python to analyze inventory transaction data and support business decision-making.

This project combines Assignments 1 and 2 into a single comprehensive analysis. The first assignment focused on data cleaning and exploration, while the second assignment expanded on the prepared data through data transformation, statistical analysis, and safety stock calculations.

Through this project, I was able to apply the concepts learned in class to better understand how historical inventory data can support inventory management and planning.

## Business Problem

Businesses must maintain sufficient inventory to meet customer demand while avoiding unnecessary inventory holding costs.

However, determining the appropriate amount of inventory can be challenging due to variations in demand, lead times, and product characteristics.

The purpose of this project is to explore historical inventory transactions and calculate safety stock requirements at different service levels to support more informed inventory planning decisions.

## Project Objectives

- Clean and prepare raw inventory transaction data.
- Identify and correct data inconsistencies and anomalies.
- Handle missing values while minimizing data loss.
- Explore inventory transactions across SKUs, manufacturing sites, and divisions.
- Calculate SKU-level descriptive statistics.
- Estimate safety stock at different service levels.
- Explore alternative statistical approaches to safety stock estimation.

## Dataset Overview

The original dataset contains 772,807 inventory transactions.

The analysis uses two datasets:

- **Transaction Data:** Historical inventory transaction records.
- **Metadata:** Descriptions of the variables included in the transaction dataset.

The main variables used throughout the analysis include:

| Variable | Description |
|---|---|
| SKU | Stock Keeping Unit |
| Manufacturing Site | Location associated with manufacturing |
| Division | Business division |
| Stocking Type | Inventory stocking classification |
| Inventory Type | Inventory classification |
| Order Quantity | Quantity ordered |
| Unit Price | Price per unit |
| Lead Time | Time required to fulfill an order |

## Assignment 1: Data Cleaning and Exploration

The first assignment focused on understanding the inventory dataset and preparing it for further analysis.

### Data Cleaning and Preparation

The following procedures were performed:

- Standardized column names using the metadata.
- Corrected negative unit prices and order quantities.
- Identified and corrected lead-time anomalies.
- Replaced missing categorical values with an "Unknown" category.
- Created a country variable using manufacturing site information.

After receiving feedback on my initial assignment, I revised the data cleaning process to address additional anomalies and reduce unnecessary data loss.

### Exploratory Data Analysis

The dataset was filtered to focus on products classified as Make to Stock (MTS) and Finished Good (FG).

The analysis included identifying unique SKUs, manufacturing sites, and divisions. Additionally, the top and bottom 10 transactions were examined based on order quantity and total sales value.

### Key Findings

| Metric | Result |
|---|---:|
| Original inventory transactions | 772,807 |
| MTS and FG transactions | 264,327 |
| Unique identified SKUs | 353 |
| Unique manufacturing sites | 18 |
| Unique divisions | 54 |
| Percentage of original transactions | 34.2% |

The results demonstrate the importance of preparing and filtering data based on the specific objectives of an analysis.

## Assignment 2: Data Transformation and Safety Stock

The second assignment expanded on the data preparation completed in Assignment 1 by focusing on inventory management and safety stock estimation.

For this portion of the project, the analysis focused on all Make to Stock (MTS) transactions, regardless of inventory type.

### SKU-Level Descriptive Statistics

The data was grouped by SKU to calculate descriptive statistics, including:

- Average order quantity
- Average lead time
- Minimum and maximum order quantities
- Median order quantity
- Variance
- Standard deviation

These statistics were used as inputs for calculating safety stock requirements.

### Safety Stock Calculation

Safety stock is additional inventory maintained to help reduce the risk of stockouts caused by uncertainty in demand.

The following formula was used to calculate safety stock:

**SS = z<sub>α</sub> × σ<sub>D</sub> × √L**

Where:

- **SS:** Safety stock
- **z<sub>α</sub>:** Z-score associated with the desired service level
- **σ<sub>D</sub>:** Standard deviation of demand
- **L:** Lead time

Safety stock requirements were calculated at three different service levels:

- 75% service level
- 90% service level
- 95% service level

### Key Findings

At the 95% service level, the following results were identified:

| Metric | Result |
|---|---:|
| SKU groups analyzed | 506 |
| Highest safety stock | 361 units |
| SKU with highest safety stock | 7D640DC9 |
| Lowest safety stock | 31 units |
| SKU with lowest safety stock | 16A11D4A |
| Average safety stock (truncated) | 118 units |

### Comparison of Service Levels

| SKU | 75% | 90% | 95% |
|---|---:|---:|---:|
| 7D640DC9 | 148 | 281 | 361 |
| 16A11D4A | 12 | 24 | 31 |

The results demonstrate that increasing the desired service level increases the amount of safety stock required.

Additionally, the difference between the two SKUs illustrates how demand variability and lead time can influence inventory requirements.

## Additional Analysis: Empirical Quantiles

As part of the optional side quest in Assignment 2, I explored empirical quantiles as an alternative approach to calculating safety stock.

The traditional safety stock calculation assumes that demand follows a normal distribution. However, this assumption may not accurately represent the demand patterns of every product.

By calculating empirical quantiles at the 75th, 90th, and 95th percentiles, I explored how alternative statistical assumptions can influence safety stock estimates.

This additional analysis allowed me to expand my understanding of probability distributions and their applications in inventory management.

## Business Implications

The findings from this project demonstrate how business analytics can support inventory management decisions.

Potential business applications include:

- Identifying products that may require additional safety stock.
- Evaluating inventory requirements at different service levels.
- Reducing the potential risk of inventory shortages.
- Supporting inventory planning across manufacturing sites.
- Balancing customer demand with inventory holding costs.

These findings provide a foundation for further analysis and the development of more informed inventory management strategies.

## Limitations

Although the analysis provides useful insights, several limitations should be considered:

- Historical order quantities were used as a proxy for demand.
- The traditional safety stock calculation assumes normally distributed demand.
- The Unknown SKU category does not represent an individually identified product.
- Safety stock quantities were truncated to integers rather than rounded up.
- The empirical quantile approach was exploratory.
- Inventory holding costs and actual stockout costs were not evaluated.

## Tools and Technologies

Throughout this project, I used the following tools:

| Tool | Application |
|---|---|
| Python | Data analysis and statistical calculations |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical calculations |
| Jupyter Notebook | Code execution and documentation |
| Visual Studio Code | Code development |
| GitHub | Version control and project documentation |
| Markdown | Communicating analytical findings |

## Skills Developed

Through the completion of these assignments, I strengthened my skills in:

- Data cleaning and preparation
- Exploratory data analysis
- Data transformation
- Statistical analysis
- Inventory management analytics
- Python programming
- Analytical problem-solving
- Technical documentation
- Communicating business findings

## Conclusion

This project provided me with an opportunity to apply the concepts learned in OM 620 to an inventory management problem.

Assignment 1 established the foundation for the analysis by focusing on data cleaning and exploration. Assignment 2 expanded on this foundation by applying statistical methods to calculate safety stock requirements.

By combining both assignments and incorporating instructor feedback, I was able to improve my analysis while developing a stronger understanding of how data analytics can support business decision-making.

This project demonstrates my ability to transform raw data into meaningful information and communicate analytical findings in a structured and reproducible manner.

## Project Repository

The complete project, including the combined Jupyter Notebook, data files, Python code, calculations, and additional documentation, is available in my GitHub repository.

**[View the Complete GitHub Repository](https://github.com/cmireya/OM620-Inventory-Analysis)**

**[View the Combined Jupyter Notebook](https://github.com/cmireya/OM620-Inventory-Analysis/blob/main/notebooks/inventory_analysis.ipynb)**

## References

- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [NumPy Documentation](https://numpy.org/doc/)

Additional references are available in the combined Jupyter Notebook.

---

[Return to My E-Portfolio Homepage](/)
