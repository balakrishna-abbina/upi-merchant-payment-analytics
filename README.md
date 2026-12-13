# upi-merchant-payment-analytics
## Project Overview
The UPI Merchant & Payment Analytics project focuses on analyzing merchant performance and payment transaction data using Microsoft Power BI.
The objective of this project is to transform raw merchant, customer, and transaction datasets into an interactive business intelligence dashboard that provides insights into merchant activity, Gross Merchandise Value (GMV), transaction performance, payment success rates, category-wise performance, and geographical transaction distribution.
The dashboard helps understand payment trends, identify top-performing merchants, evaluate transaction success rates, and monitor business performance across different categories and states.

## Business Objectives
- Analyze total merchant registrations and active merchant performance.
- Monitor merchant GMV and identify top-performing merchants.
- Evaluate overall transaction volume and payment performance.
- Analyze successful and failed transactions.
- Calculate transaction success rates across different categories.
- Identify categories with higher and lower transaction performance.
- Analyze monthly transaction trends and business growth
- Compare transaction performance across different states.
- Provide interactive business insights through KPI cards, charts, and filters.

## Dataset used

-<a href="https://github.com/balakrishna-abbina/upi-merchant-payment-analytics/blob/main/customers%20(1).xlsx">Customers</a>

-<a href="https://github.com/balakrishna-abbina/upi-merchant-payment-analytics/blob/main/merchants.xlsx">Merchants/a>

-<a href="https://github.com/balakrishna-abbina/upi-merchant-payment-analytics/blob/main/transactions_with_merchant.xlsx">transactions_merchant/a>

## Tools & Technologies

- Microsoft Power BI: Interactive dashboard development and business reporting.
- DAX: KPI calculations, transaction measures, merchant performance metrics, and time-based calculations.
- Power Query: Data preparation and transformation.
- Data Modeling: Relationships between Customers, Merchants, Transactions, and Calendar tables.
- Excel / CSV: Source data handling and dataset preparation.

## Data Modeling
Designed a relational data model to connect the business datasets and support cross-table analysis.

-<a href="https://github.com/balakrishna-abbina/upi-merchant-payment-analytics/blob/main/Screenshot%202026-12-13%20181309.png">image</a>

Relationship design

The intended analytical model uses:

- Customers (1) → (*) Transactions
- Merchants (1) → (*) Transactions
- Calendar (1) → (*) Transactions

The transaction table acts as the central fact table, while Customers, Merchants, and Calendar provide descriptive information for analysis.

## DAX Measures & Calculations
