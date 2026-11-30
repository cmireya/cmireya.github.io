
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

Unlike the final analysis in Assignment 1, this assignment includes all Make to Stock (MTS) transactions, regardless of inventory type.

### Data Transformation

The inventory transactions were grouped by SKU to calculate descriptive statistics, including:

- Average order quantity
- Average lead time
- Minimum order quantity
- Maximum order quantity
- Median order quantity
- Variance
- Standard deviation

These statistics provided the necessary inputs for calculating safety stock requirements.

### Safety Stock Calculation

Safety stock represents additional inventory maintained to help reduce the risk of stockouts caused by uncertainty in demand.

Safety stock was calculated at three different service levels:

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

The following table compares the safety stock requirements of the two identified SKUs across the three service levels.

| SKU | 75% | 90% | 95% |
|---|---:|---:|---:|
| 7D640DC9 | 148 | 281 | 361 |
| 16A11D4A | 12 | 24 | 31 |

The results demonstrate that higher service levels require additional safety stock. They also show that safety stock requirements vary across products, depending on demand variability and lead time.

## Business Implications

The findings from this project demonstrate how data analytics can support inventory management decisions.

Understanding demand variability, lead times, and service levels can help businesses:

- Identify products that may require additional inventory.
- Evaluate inventory requirements at different service levels.
- Reduce the potential risk of running out of inventory.
- Finding a balance between product availability and inventory costs.

## Limitations

Although this analysis provides useful insights, several limitations should be considered:

- Historical order quantity is used as a proxy for demand.
- The traditional safety stock formula assumes normally distributed demand.
- Safety stock values were converted to integers through truncation. In practice, rounding up may be more appropriate.
- The empirical quantile approach is exploratory and has not been validated against actual lead-time demand.

## Tools and Technologies

The following tools and technologies were used throughout this project:

| Tool | Purpose |
|---|---|
| Python | Data analysis and statistical calculations |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical calculations |
| Jupyter Notebook | Code execution and documentation |
| Visual Studio Code | Code development |
| GitHub | Version control and project documentation |

## Repository Structure

The repository is organized as follows:

```text
OM620-Inventory-Analysis/
│
├── README.md
│
├── data/
│   ├── meta_data.csv
│   └── transaction_data.csv
│
└── notebooks/
    └── inventory_analysis.ipynb
```

## How to Access the Analysis

The complete analysis, including Python code, Markdown explanations, calculations, and results, is available in the combined Jupyter Notebook.

[View the Inventory Analysis Notebook](https://github.com/cmireya/OM620-Inventory-Analysis/blob/main/notebooks/inventory_analysis.ipynb)

To reproduce the analysis locally:

1. Clone or download this repository.
2. Ensure that Python and Jupyter Notebook are installed.
3. Install the required Python packages:

   ```bash
   pip install pandas numpy jupyter
   ```

4. Open `inventory_analysis.ipynb` from the notebooks folder.
5. Run all cells in sequential order.

## Conclusion

Through these assignments, I developed a better understanding of how Python can be used to transform raw business data into meaningful information.

Assignment 1 established the foundation for the analysis by focusing on data cleaning, preparation, and exploration. Assignment 2 expanded on this foundation by applying statistical methods to estimate safety stock requirements. Combining these assignments demonstrates the importance of data quality, statistical analysis, and business knowledge when developing analytical solutions to inventory management problems.

This project also helped me incorporate feedback, improve existing analysis, and communicate analytical findings through coding.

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
