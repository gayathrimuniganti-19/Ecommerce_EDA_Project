# E-commerce Sales & Customer Behaviour Analysis

## Project Overview

This project performs end-to-end exploratory data analysis (EDA) on the **UCI Online Retail** transactional dataset. It explores sales performance, product demand, customer purchasing behaviour, geographical revenue distribution, cancellations, and customer value using RFM segmentation.

A consolidated KPI dashboard summarizes the key business metrics and selected analytical findings.

## Dashboard Preview

![E-commerce Sales Dashboard](visualizations/ecommerce_final_dashboard.png)

## Dataset

- **Dataset:** Online Retail
- **Source:** UCI Machine Learning Repository
- **Period covered:** 1 December 2010 – 9 December 2011
- **Original records:** 541,909 transactions
- **File included:** `data/Online Retail.xlsx`

Dataset source: https://archive.ics.uci.edu/dataset/352/online+retail

### Main columns

| Column | Description |
|---|---|
| `InvoiceNo` | Invoice identifier; invoices beginning with `C` indicate cancellations |
| `StockCode` | Product identifier |
| `Description` | Product description |
| `Quantity` | Quantity of products in the transaction line |
| `InvoiceDate` | Transaction date and time |
| `UnitPrice` | Unit price in GBP |
| `CustomerID` | Customer identifier |
| `Country` | Customer's country |

## Objectives

- Assess overall revenue and order performance.
- Identify top-selling products and high-revenue countries.
- Explore monthly, daily, and hourly sales patterns.
- Understand customer purchase frequency and revenue contribution.
- Segment customers using Recency, Frequency, and Monetary (RFM) metrics.
- Examine cancelled invoices and cancellation values.
- Communicate key findings through a KPI dashboard.

## Analysis Workflow

1. **Data loading and exploration** – inspect dimensions, data types, summary statistics, missing values, and duplicates.
2. **Data cleaning** – remove duplicate rows, handle missing fields, parse invoice dates, and create a cleaned positive-sales dataset excluding cancellation invoices.
3. **Feature engineering** – calculate line-level `TotalAmount` as `Quantity × UnitPrice` and derive date/time features such as year, month, day, weekday, hour, and year-month.
4. **Univariate analysis** – examine distributions and individual variable patterns.
5. **Bivariate analysis** – compare sales, quantities, products, countries, and customer metrics.
6. **Time-series analysis** – investigate monthly revenue and transaction patterns.
7. **Multivariate analysis** – explore relationships and grouped patterns across multiple variables.
8. **Customer behaviour analysis** – examine customer revenue, order frequency, and repeat versus one-time purchasing.
9. **RFM customer segmentation** – calculate Recency, Frequency, and Monetary values, score customers, and assign segments.
10. **Returns and cancellation analysis** – examine cancelled invoices, cancellation value, cancellation rate, and product-level cancellation patterns.
11. **KPI dashboard** – present six headline metrics alongside revenue, product, country, customer-segment, and cancellation visuals.

## KPI Dashboard

The dashboard includes these six KPIs, calculated from the cleaned sales data:

| KPI | Definition |
|---|---|
| Revenue | Sum of `TotalAmount` |
| Orders | Number of unique invoice numbers |
| Customers | Number of unique customers |
| Products | Number of unique stock codes |
| Quantity Sold | Sum of quantities |
| Average Order Value | Revenue divided by unique orders |

The dashboard also includes:
- Monthly revenue trend
- Top 5 products by revenue
- Top 5 countries by revenue
- Customer segmentation
- Monthly cancellation value trend

**Note:** The dataset is historical (2010–2011). Cancellation invoice rate and cancellation value are calculated separately from the sales KPI dataset. The dashboard's revenue is based on the cleaned positive-quantity, positive-price transactions, excluding invoices identified as cancellations.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- openpyxl (Excel file reading)

## Repository Structure

```text
Ecommerce_EDA_Project_GitHub/
├── data/
│   └── Online Retail.xlsx
├── notebooks/
│   └── Ecommerce_EDA_Project.ipynb
├── visualizations/
│   └── ecommerce_final_dashboard.png
├── README.md
└── requirements.txt
```

## Setup and Run

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Ecommerce_EDA_Project_GitHub
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/Ecommerce_EDA_Project.ipynb` and run the cells from top to bottom.

**Path note:** The notebook expects the dataset at `data/Online Retail.xlsx` and saves the generated dashboard to `visualizations/ecommerce_final_dashboard.png`. Run the notebook with the repository root as the current working directory.

## Skills Demonstrated

- Python for data analysis
- Data cleaning and preprocessing
- Pandas and NumPy
- Exploratory Data Analysis
- Univariate, bivariate, and multivariate analysis
- Time-series analysis
- KPI calculation and dashboard design
- Data visualization with Matplotlib and Seaborn
- Customer analytics and RFM segmentation
- Business insight generation

## Conclusion

This project demonstrates a complete Python-based retail analytics workflow, from raw transaction data preparation through exploratory analysis, customer segmentation, cancellation analysis, and KPI reporting. The dashboard brings together the main sales and customer metrics to support a clear view of historical e-commerce performance.

## Acknowledgements

Dataset provided by the UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/352/online+retail
