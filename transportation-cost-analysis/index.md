
---
layout: default
title: Transportation Cost Estimation and Forecasting
---

# Transportation Cost Estimation and Forecasting

**OM 621 – Advanced Visual Analytics**  
Master of Science in Business Analytics  
California State University San Marcos | Fall 2026

[Return to Homepage](../) | [View GitHub Repository](https://github.com/cmireya/OM621-Advanced-Visual-Analytics)

---

## Project Overview

This project demonstrates how visual analytics, exploratory data analysis, and interactive dashboards can support transportation cost estimation, financial planning, and operational decision-making.

Using historical transportation data from 2022 through 2024, I examined transportation expenses, invoice delays, and seasonal spending patterns across manufacturing sites, geographic regions, and transportation modes.

The project combines visual storytelling, Python-based exploratory data analysis, and Microsoft Power BI dashboard development.

## Business Problem

Transportation invoices are frequently received days or weeks after shipments occur. Consequently, monthly financial reports may not accurately reflect the transportation expenses incurred during a particular accounting period.

This creates challenges for management when evaluating financial performance, estimating accrued expenses, and forecasting future transportation costs.

### Business Question

**How can historical transportation data and visual analytics be used to improve transportation cost estimation, identify invoice delay patterns, and forecast future transportation expenses?**

## Tools and Technologies

- Python
- Pandas and NumPy
- Plotnine
- Jupyter Notebook
- Microsoft Power BI
- Power Query
- DAX
- GitHub and Markdown

---

## Visual Storytelling

The first phase of the project focused on developing a visual narrative to communicate the business problem and proposed analytical solution to management.

The storyboard illustrates how delayed transportation invoices affect monthly financial reporting and how visual analytics could provide greater visibility into transportation expenses.

![Transportation Cost Storyboard](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/images/storyboard.png)

---

## Exploratory Data Analysis

Using Python, Pandas, and Plotnine, I developed and refined visualizations to identify meaningful patterns in transportation activity, invoice delays, and historical expenses.

### Invoice Delays by Transportation Mode

The analysis revealed considerable differences in invoice delays across transportation modes.

Less-than-container-load transportation experienced an average invoice delay of approximately 60 days, compared with approximately 31 days for full-container-load transportation.

These differences highlight the importance of considering transportation mode when estimating accrued expenses.

![Invoice Delay by Transportation Mode](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/plots/Invoice_Delay_by_Transportation_Mode.png)

### Historical Transportation Cost Trends

Monthly transportation expenses demonstrated an overall upward trend between 2022 and 2024.

Recurring seasonal patterns were also identified, with transportation expenses generally peaking in November and declining in December.

![Monthly Transportation Cost Trends](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/plots/Monthly_Transportation_Cost_Trends.png)

### Transportation Costs by Mode

Transportation modes demonstrated different long-term spending trends and seasonal patterns.

Analyzing expenses separately by mode provides management with a more detailed understanding of the factors contributing to overall transportation costs.

![Transportation Cost Trends by Mode](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/plots/Transportation_Cost_Trends_by_Mode.png)

[View Complete Python Notebook](https://github.com/cmireya/OM621-Advanced-Visual-Analytics/blob/main/notebook/assignment_2.ipynb)

---

## Interactive Power BI Dashboard

The final phase of the project focused on developing an interactive Power BI dashboard to communicate analytical findings and support management decision-making.

Three datasets were integrated using Power Query and relational data modeling.

### Overview

The Overview page summarizes transportation expenses and average invoice delays across manufacturing cities, transportation modes, and geographic regions.

![Power BI Overview](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/images/overview.png)

### Delay Analysis

The Delay Analysis page examines average invoice delays, variability, and delay distributions across transportation modes.

Interactive slicers allow users to explore results by manufacturing city, division, and year.

![Power BI Delay Analysis](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/images/delay_analysis.png)

### Forecasting by Mode

The Forecasting by Mode page uses historical monthly transportation expenses to generate a 12-month forecast incorporating annual seasonality.

This analysis supports transportation budgeting, expense estimation, and financial planning.

![Power BI Forecasting](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/images/forecasting.png)

### Data, Terms, and Definitions

The final dashboard page provides project background, data sources, metric definitions, references, and contact information.

![Power BI Data and Definitions](https://raw.githubusercontent.com/cmireya/OM621-Advanced-Visual-Analytics/main/images/data_terms_definitions.png)

[Download Power BI Dashboard](https://github.com/cmireya/OM621-Advanced-Visual-Analytics/blob/main/pbi/Transportation_Cost_Dashboard.pbix)

---

## Key Findings

| Finding | Business Implication |
|---|---|
| Invoice delays vary across transportation modes. | Expense accrual estimates should consider transportation mode. |
| Container transportation experiences longer invoice delays. | Management should prioritize monitoring outstanding container transportation invoices. |
| Transportation expenses increased between 2022 and 2024. | Historical spending trends should be incorporated into budgeting. |
| Transportation expenses exhibit recurring seasonality. | Forecasting should account for seasonal fluctuations. |
| Spending patterns differ across transportation modes. | Mode-specific forecasting may provide more targeted financial insights. |

## Business Recommendations

- Estimate transportation expenses based on shipment activity rather than relying exclusively on received invoices.
- Monitor invoice delays by transportation mode.
- Incorporate seasonal patterns into transportation budgeting and forecasting.
- Evaluate transportation expenses separately by manufacturing site, division, and transportation mode.
- Use interactive dashboards to improve management visibility into transportation activity.

## Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning and Transformation
- Visual Storytelling
- Data Visualization
- Relational Data Modeling
- Dashboard Development
- Time Series Analysis
- Seasonal Forecasting
- Financial Analytics
- Business Decision Support

## Project Limitations

The analysis is based on historical course-provided transportation data. Forecasted expenses represent estimates rather than guaranteed future costs.
---

## Project Resources

- [Complete GitHub Repository](https://github.com/cmireya/OM621-Advanced-Visual-Analytics)
- [Project Executive Summary](https://github.com/cmireya/OM621-Advanced-Visual-Analytics/blob/main/README.md)
- [Python Notebook](https://github.com/cmireya/OM621-Advanced-Visual-Analytics/blob/main/notebook/assignment_2.ipynb)
- [Python Visualizations](https://github.com/cmireya/OM621-Advanced-Visual-Analytics/tree/main/plots)
- [Power BI Dashboard](https://github.com/cmireya/OM621-Advanced-Visual-Analytics/tree/main/pbi)

---

[Return to Homepage](../)
