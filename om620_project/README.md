
# Inventory Analysis and Safety Stock Optimization

## Introduction

This project was developed as part of my OM 620 coursework in the Master of Science in Business Analytics (MSBA) program at California State University San Marcos.

The project combines Assignments 1 and 2 into a single analysis focused on data cleaning, data transformation, inventory management, and safety stock calculations using Python.

The purpose of this project is to understand how historical inventory transactions can be used to support inventory planning and business decision-making.

## Project Objectives

The main objectives of this project are to:

- Identify and correct inconsistencies within inventory transaction data.
- Handle missing values while minimizing unnecessary data loss.
- Analyze inventory transactions across SKUs, manufacturing sites, and divisions.
- Calculate descriptive statistics for made-to-stock products.
- Estimate safety stock requirements at different service levels.
- Explore empirical quantiles as an alternative to assuming normally distributed demand.

## Dataset Overview

The original dataset contains 772,807 inventory transactions, including information related to:

- Stock Keeping Units (SKUs)
- Manufacturing sites
- Divisions
- Inventory types
- Stocking types
- Order quantities
- Unit prices
- Lead times

The project uses two CSV files:

- `transaction_data.csv` — Contains the inventory transaction records.
- `meta_data.csv` — Provides information about the variables included in the transaction dataset.

## Assignment 1: Data Cleaning and Exploration

The first assignment focused on preparing the inventory transaction dataset for further analysis.

### Data Cleaning

Several data cleaning procedures were performed, including:

- Renaming columns to match the metadata.
- Correcting negative unit prices and order quantities.
- Identifying and correcting lead-time anomalies.
- Replacing missing categorical values with an "Unknown" category.
- Creating a country variable based on manufacturing site information.

The data cleaning process was revised based on instructor feedback to improve data quality and preserve transaction records.

### Exploratory Data Analysis

The dataset was filtered to focus on transactions classified as Make to Stock (MTS) and Finished Good (FG).

The analysis included identifying the number of unique SKUs, manufacturing sites, and divisions, as well as examining the top and bottom 10 transactions based on order quantity and total sales value.

### Key Findings

| Metric | Result |
|---|---:|
| Original inventory transactions | 772,807 |
| MTS and FG transactions | 264,327 |
| Unique identified SKUs | 353 |
| Unique manufacturing sites | 18 |
| Unique divisions | 54 |
| Percentage of original transactions | 34.2% |

The results demonstrate how filtering and preparing data can help narrow the scope of an analysis to inventory transactions relevant to a specific business objective.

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

[View the Inventory Analysis Notebook](./notebooks/inventory_analysis.ipynb)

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

## References

- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [NumPy Documentation](https://numpy.org/doc/)

## Author

Mireya Cervantes

Master of Science in Business Analytics

California State University San Marcos

[Professional E-Portfolio](https://cmireya.github.io/)

