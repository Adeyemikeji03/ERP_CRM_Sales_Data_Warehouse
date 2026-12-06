# SQL Data Warehouse and Business Intelligence Analytics

## 1. Project Overview

This project involves building a SQL Server data warehouse that integrates data from CRM (Customer Relationship Management) and ERP (Enterprise Resource Planning) source systems to support business intelligence and reporting.

The project follows a three-layer Medallion Architecture consisting of Bronze, Silver, and Gold layers. Raw data is loaded into the Bronze layer, cleaned and transformed in the Silver layer, and organized into business-ready dimension and fact views in the Gold layer.

The final data model supports business analysis, ad-hoc SQL queries, and Power BI reporting.

## 2. Project Objectives

- Build a structured data warehouse using Microsoft SQL Server.
- Integrate data from CRM and ERP source systems.
- Implement Bronze, Silver, and Gold data layers.
- Clean, standardize, and transform raw data using SQL.
- Develop customer and product dimension views and a sales fact view.
- Apply dimensional modeling using a star schema design.
- Prepare business-ready datasets for analytics and reporting.
- Support analysis of sales performance, customer behavior, and product performance.

## 3. Data Warehouse Architecture

The project follows a three-layer Medallion Architecture.

```text
       CRM and ERP Source Data
              (CSV Files)
                   |
                   v
          +----------------+
          |  BRONZE LAYER  |
          |    Raw Data    |
          |  SQL Tables    |
          +----------------+
                   |
                   v
          +----------------+
          |  SILVER LAYER  |
          | Data Cleaning  |
          | Transformation |
          |  SQL Tables    |
          +----------------+
                   |
                   v
          +----------------+
          |   GOLD LAYER   |
          | Business-Ready |
          |     Views      |
          +----------------+
                   |
                   v
          +----------------+
          | BUSINESS       |
          | INTELLIGENCE   |
          | SQL / Power BI |
          +----------------+
```

### Bronze Layer — Raw Data

The Bronze layer stores raw data loaded from CRM and ERP CSV files into SQL Server tables.

Key operations:
- Batch data ingestion.
- Full data loading.
- Truncation and reloading of existing tables.
- Preservation of source data before transformation.

### Silver Layer — Cleansed and Transformed Data

The Silver layer contains cleaned and standardized data derived from the Bronze layer.

Key operations:
- Data cleaning and standardization.
- Duplicate handling.
- Data type and date validation.
- Handling missing and inconsistent values.
- Data enrichment and derivation of additional columns.

### Gold Layer — Business-Ready Data

The Gold layer organizes the transformed data into views designed for business intelligence and reporting.

It contains three main views:

- **`gold.dim_customers`** — Combines customer details with ERP demographic and location information.
- **`gold.dim_products`** — Combines product details with ERP category information and retains current product records.
- **`gold.fact_sales`** — Connects sales transactions to customer and product dimensions and provides sales measures for analysis.

The Gold layer uses dimensional modeling to make data easier to query and analyze.

### Data Consumption

The Gold layer supports downstream analytical use cases, including:
- Power BI dashboards and reports.
- Ad-hoc SQL queries.
- Business performance analysis.
- Machine learning applications using prepared analytical datasets.

## 4. Data Flow

The following diagram illustrates how data moves from the CRM and ERP source files through the Bronze, Silver, and Gold layers.

```text
                 DATA FLOW
                     |
                     v
          +----------------------+
          |     SOURCE FILES     |
          +----------------------+
             CRM          ERP
              |            |
              v            v
    +----------------+  +----------------+
    | BRONZE: CRM    |  | BRONZE: ERP    |
    | crm_cust_info  |  | erp_cust_az12  |
    | crm_prd_info   |  | erp_loc_a101   |
    | crm_sales_     |  | erp_px_cat_    |
    | details        |  | g1v2           |
    +----------------+  +----------------+
              |            |
              v            v
    +----------------+  +----------------+
    | SILVER: CRM    |  | SILVER: ERP    |
    | crm_cust_info  |  | erp_cust_az12  |
    | crm_prd_info   |  | erp_loc_a101   |
    | crm_sales_     |  | erp_px_cat_    |
    | details        |  | g1v2           |
    +----------------+  +----------------+
              |            |
              +------+-----+
                     |
                     v
          +----------------------+
          |      GOLD LAYER      |
          +----------------------+
          | gold.fact_sales      |
          | gold.dim_customers   |
          | gold.dim_products    |
          +----------------------+
                     |
                     v
          +----------------------+
          | ANALYTICS & REPORTING|
          +----------------------+
          | SQL Queries          |
          | Power BI Dashboards  |
          +----------------------+
```

### Data Flow Process

**Step 1: Source Data**

CRM and ERP CSV files provide the raw data required for the data warehouse.

**Step 2: Bronze Layer**

The raw data is loaded into corresponding Bronze tables in SQL Server.

**Step 3: Silver Layer**

The Bronze data is cleaned, standardized, validated, and transformed into structured datasets in the Silver tables.

**Step 4: Gold Layer**

The Silver datasets are integrated into three analytical views:

- `gold.dim_customers`
- `gold.dim_products`
- `gold.fact_sales`

The customer and product dimensions provide descriptive information, while the sales fact view connects transactions to the dimensions for analysis.

**Step 5: Analytics and Reporting**

The Gold views provide datasets for SQL analysis and Power BI reporting, enabling business users to examine sales, customer, and product performance.

## 5. Project Requirements

### Technical Requirements

- **Database:** Microsoft SQL Server
- **Query Language:** T-SQL
- **Database Management Tool:** SQL Server Management Studio (SSMS)
- **Data Sources:** CRM and ERP CSV files
- **Data Architecture:** Bronze, Silver, and Gold layers
- **Data Modeling:** Dimensional modeling and star schema
- **Business Intelligence:** SQL analysis and Power BI

### Functional Requirements

- Load raw CRM and ERP data into the Bronze layer.
- Clean and standardize data in the Silver layer.
- Integrate related datasets from multiple source systems.
- Create customer and product dimension views.
- Create a sales fact view linked to the dimensions.
- Prepare consistent, business-ready datasets for analysis.
- Support reporting on sales, customers, and products.

## 6. BI: Analytics and Reporting (Data Analysis)

The Gold layer provides the foundation for business intelligence and analytical reporting.

The dimensional model enables business users to analyze sales performance across customers, products, categories, and dates.

### Sales Performance Analysis

- Total sales revenue.
- Quantity sold.
- Sales trends over time.
- Sales performance by order and product.

### Customer Analysis

- Customer distribution by country.
- Customer demographic analysis.
- Customer purchasing behavior.
- Sales contribution by customer.

### Product Analysis

- Sales performance by product.
- Product category and subcategory analysis.
- Product cost and product line analysis.
- Identification of high-performing products.

### Reporting and Visualization

The Gold views can be queried directly using SQL or connected to Power BI to develop interactive dashboards and reports.

These reports can help stakeholders monitor performance, identify trends, compare business results, and make data-driven decisions.

## 7. Key Skills Demonstrated

- SQL Server database development.
- T-SQL querying and data transformation.
- Data warehouse architecture.
- ETL and data integration.
- Data cleaning and standardization.
- CRM and ERP data integration.
- Dimensional modeling.
- Fact and dimension design.
- Star schema implementation.
- Business intelligence and data analytics.
- Data preparation for Power BI.

## 8. Tools and Technologies

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- T-SQL
- CSV files
- Power BI for downstream reporting and visualization

## 9. Project Outcome

The project delivers a structured SQL Server data warehouse that transforms raw CRM and ERP data into clean, integrated, and business-ready analytical datasets.

By implementing the Bronze, Silver, and Gold layers and developing customer, product, and sales views, the project establishes a foundation for business intelligence, sales analysis, and data-driven decision-making.

---

**Project Category:** Data Engineering | Data Warehousing | Business Intelligence | Data Analytics
