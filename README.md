# Databricks + Supabase Pet Grooming Project

This project contains a Databricks notebook that connects to a Supabase PostgreSQL database, ingests core pet grooming tables with Spark JDBC, and writes them to Delta tables for analysis.

## Project Contents

- `supabase_sql_pet_grooming_connection.ipynb`: Main notebook for data ingestion and SQL validation.
- `Pet Grooming Executive Dashboard 2026-07-14 23_07_38 2026-07-16 05_27.pdf`: Dashboard/export artifact.
- `revenue.png`: Revenue visualization asset.

## What The Notebook Does

1. Builds a JDBC connection string for Supabase Postgres.
2. Reads source tables from `public` schema:
	- `users`
	- `breeds`
	- `pets`
	- `services`
	- `appointments`
	- `appointment_services`
	- `payments`
3. Validates connectivity and row counts.
4. Saves each table as a Delta table in `workspace.default`.
5. Runs sample SQL queries for quality checks and simple reporting.

## Prerequisites

- Databricks workspace with notebook access
- A running cluster with Spark
- Network access from Databricks to Supabase
- PostgreSQL JDBC driver available in the cluster
- Supabase database credentials

## Setup

Update credentials in the notebook before running:

```python
connection_properties = {
	 "user": "<SUPABASE_USERNAME>",
	 "password": "<SUPABASE_PASSWORD>",
	 "driver": "org.postgresql.Driver"
}
```

Recommended: Store secrets in Databricks secret scopes and read them at runtime instead of hardcoding.

## Run Order

1. Open `supabase_sql_pet_grooming_connection.ipynb` in Databricks.
2. Attach the notebook to a running cluster.
3. Run the cells in order:
	- Connection test and sample read (`users`)
	- Row count loop for all tables
	- Delta write loop for all tables
	- SQL validation queries

## Example SQL Checks

- Pet ownership with breed info
- Full scan of `workspace.default.users`
- Revenue totals by payment status

## Notes

- The write step currently uses `.mode("overwrite")`, which replaces existing Delta tables each run.
- If your catalog/schema differs, update targets like `workspace.default.<table>`.

## Windows Quick Start (Local Repo)

Clone and open in VS Code:

```powershell
git clone https://github.com/Bert305/databricks_project.git
cd databricks_project
code .
```

The notebook execution itself should happen in Databricks.