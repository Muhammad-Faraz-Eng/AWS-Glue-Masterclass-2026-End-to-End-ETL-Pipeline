# AWS Glue Full Course

## Overview

This repository contains a complete, practical implementation of an AWS Glue ETL pipeline. From setting up S3 data lakes and Glue Data Catalogs to building production-ready, event-driven orchestration workflows.

## 📁 Repository Structure

### `/Scripts`
Contains all ETL scripts and SQL queries for data processing:
- **CTAS_External.sql** - Create Table As Select (CTAS) for external tables
- **CTAS_Managed.sql** - CTAS for managed tables
- **ddl_demo.sql** - Data Definition Language (DDL) demonstrations
- **ETL_Custom_Python_function.py** - Custom Python functions for ETL operations
- **External_Table.sql** - SQL scripts for external table creation
- **pyspark_notebook.ipynb** - PySpark Jupyter notebook for interactive development
- **pyspark_script.py** - PySpark script for batch processing

### `/Data`
Sample datasets used in the course:
- **orders.csv** - Order transaction data
- **order_new.csv** - Additional order data

## 🎯 Key Topics Covered

- **S3 Data Lakes**: Setting up and organizing data in AWS S3
- **Glue Data Catalog**: Creating and managing data catalogs
- **ETL Pipelines**: Building robust Extract, Transform, Load workflows
- **PySpark Development**: Using PySpark for distributed data processing
- **SQL Queries**: Advanced SQL for data manipulation and transformation
- **Event-Driven Orchestration**: Creating production-ready, event-driven workflows

## 🚀 Getting Started

1. Review the scripts in `/Scripts` to understand different ETL patterns
2. Explore the PySpark examples for distributed processing techniques
3. Use sample data from `/Data` for testing and development
4. Follow the SQL queries to learn Glue Data Catalog operations

## 📝 Prerequisites

- AWS Account with Glue service access
- Apache Spark/PySpark installed locally (optional for testing)
- Basic knowledge of SQL and Python

## 💡 Use Cases

This course covers practical implementations for:
- Data transformation and cleaning
- Data catalog management
- ETL pipeline orchestration
- Real-world production workflows
