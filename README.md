# SQL Data Warehouse Project

**An End-to-End Data Warehouse Solution Using SQL Server**

## 📌 Project Overview

This project demonstrates the design and implementation of an end-to-end Data Warehouse using Microsoft SQL Server.

The solution integrates data from multiple business sources (CRM and ERP), processes and transforms raw data through an ETL pipeline, and organizes it into a structured Data Warehouse using Medallion Architecture and Star Schema modeling.

The project aims to transform raw business data into clean, reliable, and analysis-ready information to support business intelligence and data-driven decision-making.

## 🎯 Project Objectives

- Design and build a Data Warehouse from scratch.
- Integrate data from CRM and ERP systems.
- Implement ETL processes using SQL Server.
- Apply Medallion Architecture (Bronze, Silver, Gold).
- Design a Star Schema with Fact and Dimension Tables.
- Develop Stored Procedures and SQL Views.
- Implement Data Quality Checks and validation.
- Prepare structured data for analytical reporting.

## 🏗️ Data Architecture

The project follows the **Medallion Architecture**, dividing the data processing workflow into three layers:

### 1. Bronze Layer – Raw Data

- Stores raw data extracted from CRM and ERP systems.
- Preserves the original source data.
- Acts as the initial landing layer.

### 2. Silver Layer – Cleaned Data

- Cleans and standardizes raw data.
- Handles duplicates and data inconsistencies.
- Applies data transformation and validation.
- Prepares data for analytical modeling.

### 3. Gold Layer – Business-Ready Data

- Contains business-ready data.
- Implements dimensional modeling.
- Organizes data into Fact and Dimension Tables.
- Supports analytical queries and reporting.

### Architecture Workflow

```mermaid
flowchart TD
    A[CRM Source] --> B[Bronze Layer]
    C[ERP Source] --> B
    B --> D[Silver Layer]
    D --> E[Gold Layer]
    E --> F[Star Schema]
    F --> G[Analytical Queries]
    G --> H[Business Insights]
```

## ⭐ Data Modeling

The Gold Layer uses **Star Schema** to organize data for efficient analytical querying.

The model consists of:

- **Fact Tables:** Store measurable business transactions and numerical metrics.
- **Dimension Tables:** Provide descriptive context for analyzing business activities.

This structure simplifies analytical queries and supports flexible reporting.

## 🔄 ETL Pipeline

The ETL process consists of three main stages:

1. **Extract:** Retrieve data from CRM and ERP source systems.
2. **Transform:** Clean, standardize, validate, and integrate the data.
3. **Load:** Load transformed data into the appropriate Data Warehouse layers.

SQL Server Stored Procedures are used to manage and execute data processing operations.

## ⚙️ SQL Development

The project utilizes different SQL Server components:

| Component | Purpose |
|---|---|
| Stored Procedures | Execute ETL and data processing operations |
| SQL Views | Provide reusable and structured data access |
| Data Quality Checks | Validate data accuracy and consistency |
| Fact Tables | Store measurable business data |
| Dimension Tables | Store descriptive business attributes |

## 🧪 Data Quality & Validation

Data quality checks are implemented to improve the reliability of the Data Warehouse.

These checks cover:

- Duplicate record detection.
- NULL value validation.
- Data consistency.
- Data integrity.
- Data validation across processing stages.

## 📂 Repository Structure

```text
Sql_DWH_Project/
│
├── datasets/       # Source datasets
│
├── docs/           # Project documentation
│
├── scripts/        # SQL scripts for ETL and Data Warehouse
│
├── tests/          # Data quality checks and testing
│
├── .gitignore
├── LICENSE
└── README.md
```

## 🛠️ Technologies & Tools

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- SQL / T-SQL
- ETL Development
- Medallion Architecture
- Star Schema
- Data Warehousing
- Data Quality & Validation

## 🚀 Getting Started

### Prerequisites

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/mmashraff/Sql_DWH_Project.git
   ```

2. Open the project using SQL Server Management Studio.

3. Review the documentation in the `docs/` directory.

4. Explore the SQL scripts in the `scripts/` directory.

5. Execute the scripts according to the documented implementation workflow.

## 📸 Project Screenshots

Screenshots of the Data Warehouse architecture, data model, and SQL implementation can be added here.

## 👨‍💻 Author

**Mohamed Ashraf**

GitHub: [@mmashraff](https://github.com/mmashraff)

---

⭐ If you find this project useful, feel free to explore the repository!
