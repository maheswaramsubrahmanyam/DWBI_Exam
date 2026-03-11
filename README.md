# DWBI_Exam
### 6 a Bring out major issues in data mining.
ans 
https://www.geeksforgeeks.org/data-analysis/challenges-of-data-mining/

### b What is a data warehouse? Explain its functionalities.

https://www.geeksforgeeks.org/dbms/characteristics-and-functions-of-data-warehouse/

### 7 a Outline the concept related to data reduction.

A data warehouse is a centralized repository that aggregates structured, historical data from multiple disparate sources into a single, consistent system. Designed specifically for querying, reporting, and analysis rather than transaction processing, it acts as the foundation for business intelligence and strategic decision-making. [1, 2, 3, 4, 5, 6]  
Key Characteristics (W.H. Inmon Definition) 

• Subject-Oriented: Data is organized around specific business subjects (e.g., sales, customers, products) rather than functional application areas. 
• Integrated: Data from various sources (CRM, ERP, spreadsheets) is cleansed, combined, and standardized to ensure consistency. 
• Time-Variant: Data is stored as a series of snapshots, maintaining historical context to analyze trends over time. 
• Non-Volatile: Once entered into the warehouse, data is not updated or deleted; it is only loaded and accessed, ensuring a stable, read-only environment. [1, 3, 4, 6, 7]  

Core Components & Purpose 

• ETL/ELT Processes: Extract, Transform, and Load procedures ensure data quality and structure before it is stored. 
• Structure: Typically uses dimensional modeling (star/snowflake schemas) with fact and dimension tables. 
• Goal: To provide a single version of the truth to support analytical reporting, data mining, and dashboards. [5, 6, 8, 9, 10]  

Classic examples include IBM DB2 Warehouse (https://www.youtube.com/watch?v=DWBSM47aLY8), Teradata (https://www.sap.com/products/data-cloud/datasphere/what-is-a-data-warehouse.html), and more modern implementations like Amazon Redshift or Google BigQuery (https://cloud.google.com/learn/what-is-a-data-warehouse). [5, 11, 12]  


### 


