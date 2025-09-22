# USA Regional Sales Analysis (2014-2018)

## Project Summary

This project performs an in-depth Exploratory Data Analysis (EDA) on the USA sales dataset for Acme Co. from 2014 to 2018. The analysis delves into sales patterns across different products, channels, regions, and states to uncover key business insights. The notebook covers the entire analysis pipeline from data ingestion and cleaning to feature engineering and visualization, ultimately deriving actionable recommendations for strategic growth. The findings are intended to inform the design of a future Power BI dashboard for ongoing business monitoring.

---

## Problem Statement

The goal is to analyze Acme Co.’s sales data from 2014–2018 to identify key drivers of revenue and profit across products, sales channels, and geographic regions. The analysis aims to uncover seasonal trends, identify significant outliers, and compare performance against budgets to provide data-driven recommendations for optimizing pricing, promotions, and market expansion strategies.

---

## Project Objectives

The primary objective is to deliver actionable insights that will:
* Identify top-performing products, channels, and regions that drive revenue and profit.
* Uncover seasonal trends and anomalies to optimize inventory and marketing planning.
* Spot pricing and margin risks by analyzing outlier transactions.
* Inform strategic decisions on pricing, promotions, and market expansion to foster sustainable growth.

---

## Tools & Libraries Used

* **Data Handling:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`, `plotly`
* **Environment:** Jupyter Notebook / Google Colab

---

## Setup & Configuration

To run this analysis on your local machine, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install Dependencies:**
    Make sure you have the required Python libraries installed.
    ```bash
    pip install pandas numpy matplotlib seaborn plotly openpyxl
    ```

3.  **Data Source:**
    Place the `Regional Sales Summary.xlsx` file in the project's root directory.

4.  **Run the Notebook:**
    Launch Jupyter Notebook and open the `EDA.ipynb` file.
    ```bash
    jupyter notebook EDA.ipynb
    ```

---

## Analysis Workflow

The project follows a structured approach to analysis:

1.  **Data Ingestion:** The dataset, comprising multiple sheets (`Sales Orders`, `Customers`, `Products`, etc.), was loaded from the `Regional Sales Summary.xlsx` workbook into pandas DataFrames.
2.  **Data Profiling & Cleaning:** The initial schema of each DataFrame was verified. Key cleaning steps included handling missing budget values for non-2017 data and correcting data types for dates and categorical features.
3.  **Data Wrangling:** The separate DataFrames were merged into a single, comprehensive dataset. Redundant columns were dropped, and column names were standardized for clarity.
4.  **Feature Engineering:** New columns were created to facilitate deeper analysis, including `total_cost`, `profit`, `profit_margin_pct`, and date-based features like `order_month`.
5.  **Exploratory Data Analysis:**
    * **Univariate & Bivariate Analysis:** Explored distributions of key metrics like revenue, profit margin, and unit price. Breakdowns by product, channel, region, and customer were created.
    * **Trend & Seasonality:** Charted monthly and yearly sales patterns to highlight recurring surges and dips.
    * **Outlier Detection:** Identified extreme transactions in revenue and unit price to understand pricing variability.
    * **Correlation & Segmentation:** Assessed relationships between key metrics and segmented customers by revenue vs. profit margin.

---

## Key Insights

* **Channel Performance:** The **Wholesale** channel is the primary revenue source, accounting for **54%** of total sales, followed by Distributors (31%) and Exports (15%).
* **Top Products:** **Product 26** ($118M) and **Product 25** ($110M) are the highest revenue-generating products, significantly outperforming others.
* **Geographic Sales:** **California** is the top-performing state by a large margin, generating approximately **$230M** in revenue. The **West** is the highest-grossing region overall.
* **Profitability:** The **Export** channel yields the highest average profit margin (37.93%), though all channels perform strongly with margins above 37%.
* **Seasonal Trends:** Sales data shows a consistent post-New Year surge in January, a dip in spring, and a peak in the mid-summer months of May and August.
* **Customer Concentration:** There is a high concentration of revenue among the top 10 customers, who contribute between **$9.9M and $12.5M** each, whereas the bottom 10 contribute only **$4M to $5M**.

---

## Recommendations

Based on the analysis, the following actions are recommended:

1.  **Diversify Revenue Streams:** Invest in growing the **Export channel** through targeted marketing and strategic partnerships to reduce dependency on the Wholesale channel.
2.  **Optimize Product Focus:** Prioritize inventory and marketing for top-performing products (e.g., Products 26 & 25). For mid-tier products, explore margin optimization strategies learned from top performers.
3.  **Regional Growth Strategy:** While maintaining momentum in top markets like **California**, launch targeted campaigns in under-penetrated regions, particularly the **Northeast**, to close the performance gap.
4.  **Manage Outliers:** Investigate the causes of extremely high and low unit-price outliers to either formalize them as a pricing strategy (e.g., promotional bundles) or eliminate them to stabilize margins.
5.  **Address Seasonal Dips:** Develop marketing initiatives to counteract the predictable sales dip in the spring months and capitalize on the January and mid-summer peaks.
