%md
# Insurance Contracts & Equipment Analytics ETL Pipeline (Azure Databricks)

## Overview

This repository contains a sample ETL pipeline implemented in Spark SQL for Azure Databricks. The pipeline demonstrates best practices for data loading, enrichment, and analytics table creation in a modern data warehouse environment. All table and column names are generic for portfolio demonstration purposes.

## Features

- **Initial Data Load:** Loads insurance contract data from a raw source into a temporary view for further processing.
- **Equipment Data Enrichment:** Loads and deduplicates equipment sales and inventory data, filling missing values and standardizing categories.
- **Serial Number Mapping:** Creates a comprehensive mapping of serial numbers across contracts, sales, and inventory to ensure robust joins.
- **Unified Analytics Table:** Combines all relevant data sources into a single analytics-ready fact table, supporting dynamic filtering and reporting.

## Workflow

1. **Initial Load:**  
   Loads raw insurance contract data into a temporary view, applying basic transformations and standardizations.

2. **Equipment Tables Load:**  
   Loads and deduplicates equipment sales and inventory data, handling missing values and standardizing product lines and categories.

3. **Serial Number Mapping:**  
   Builds a mapping table to join serial numbers across contracts, sales, and inventory, ensuring no serial number is missed in downstream analytics.

4. **Final Transformations:**  
   Joins all sources to create a unified analytics fact table, applying business rules for dealer assignment, manufacturer correction, and category enrichment.

## Technologies Used

- **Azure Databricks**
- **Spark SQL**
- **Delta Lake (for table storage, if desired)**

## How to Use

1. Clone this repository and import the notebook into your Azure Databricks workspace.
2. Update the source and target table names to match your environment.
3. Run the notebook on a Databricks cluster (Spark 3.x+ recommended).
4. Review and adapt the transformation logic as needed for your data model.

## Customization

- Replace the generic table and column names with those relevant to your business domain.
- Adjust the enrichment and mapping logic to fit your data refresh patterns and business rules.
- Extend the analytics table to include additional attributes or metrics as needed.

## License

This project is provided for educational and portfolio purposes. Feel free to adapt and reuse for your own data engineering projects.

---

**Contact:**  
For questions or collaboration, please reach out via GitHub Issues or Pull Requests.