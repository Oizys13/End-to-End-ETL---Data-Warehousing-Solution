# Data Warehouse

## Description
This project is an ETL (Extract, Transform, Load) solution designed to populate an Operational Data Store (ODS) from various CSV source files. It utilizes Talend Open Studio for Data Integration to manage the data flow and transformation logic.

## Prerequisites
- **Talend Open Studio for Data Integration**: Version 8.0.1 or compatible.
- **PostgreSQL Database**: The SQL scripts are written for PostgreSQL. Ensure you have a PostgreSQL instance running.

## Project Structure
The project is organized into the following directories:

- **`DATA WAREHOUSE`**: Contains the Talend project files, including jobs, metadata, and context variables.
- **`Data source files`**: Contains the source CSV files used for data ingestion (e.g., `ICOM_20230308_CUSTOMER.csv`, `ICOM_20230308_VENTE.csv`).
- **`scriptSQL`**: Contains SQL scripts for setting up the database schema and tables.
    - `1-script_create_schema.sql`: Creates the `VENTE_ODS` and `PARAMS_LOG` schemas.
    - `2-script_create_table_ods.sql`: Creates the ODS tables (e.g., `ODS_CLIENT`, `ODS_VENTE`).
    - Other scripts for data manipulation and maintenance.

## Database Schema
The project populates the `VENTE_ODS` schema with the following tables:
- `ODS_TYPE_CLIENT`
- `ODS_CATEGORIE`
- `ODS_SOUS_CATEGORIE`
- `ODS_PRODUIT`
- `ODS_CLIENT`
- `ODS_VENTE`
- `ODS_REJET` (for handling rejected data)

## Usage
1. **Database Setup**:
   - Execute the scripts in `scriptSQL` in the correct order (starting with schema creation, then table creation) to set up your PostgreSQL database.

2. **Talend Setup**:
   - Import the `DATA WAREHOUSE` folder as a project into Talend Open Studio.
   - Update the database connection settings in the Talend Metadata to point to your local PostgreSQL instance.
   - Update the file paths in the jobs or context variables to point to the `Data source files` directory.

3. **Running Jobs**:
   - Open the main job (check the `process` folder in Talend) and run it to start the ETL process.
