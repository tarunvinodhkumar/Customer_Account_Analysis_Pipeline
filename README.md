# Customer_Account_Analysis_Pipeline
End-to-end Azure Data Engineering pipeline using Azure Data Factory, implementing Medallion Architecture, REST API ingestion, on-prem SQL integration, and SCD Type 1 &amp; Type 2 transformations with secure Key Vault integration.

📌 Overview

This repository contains an end-to-end Azure Data Engineering project built using Azure Data Factory (ADF).
The project demonstrates how to ingest, transform, and manage data from REST APIs and On-Premises SQL Server using a Medallion Architecture, while implementing Slowly Changing Dimensions (SCD) Type 1 and Type 2.

The solution focuses on scalability, data integrity, performance optimization, and secure credential management using Azure-native services.

🏗️ Architecture

The pipeline follows the Medallion Architecture pattern:

Bronze Layer – Raw data ingestion from REST APIs and On-Prem SQL Server

Silver Layer – Cleaned and transformed data

Gold Layer – Curated data ready for analytics and reporting

Azure Services Used

Azure Data Factory

Azure SQL Database

Azure Data Lake Storage Gen2

Azure Key Vault

Self-Hosted Integration Runtime

🔹 Scenario 1: REST API Ingestion
Description

Raw JSON data is ingested from a public REST API into Azure SQL Database using Azure Data Factory.

API Source:
https://jsonplaceholder.typicode.com/

Key Features

Dynamic ingestion using ForEach activity

Multiple endpoints processed in parallel:

posts

comments

albums

photos

todos

users

REST Linked Service with parameterized relative URLs

Automatic table creation in Azure SQL

Secure credential management via Azure Key Vault

🔹 Scenario 2: On-Prem SQL Server to Azure (SCD Implementation)
Description

Data is extracted from an On-Premises SQL Server using a Self-Hosted Integration Runtime, loaded into ADLS Gen2 (Bronze), and transformed using ADF Mapping Data Flows.

Tables Processed

Customers

Addresses

Orders

SupportTickets

LoyaltyPoints

Key Steps

Configure Self-Hosted IR on a VM

Dynamically fetch table names using Lookup activity

Use ForEach to copy tables into ADLS Gen2 (Bronze layer)

Apply transformations and SCD logic in Data Flows

🔁 Slowly Changing Dimensions
✅ SCD Type 1 – Customers

Purpose: Maintain only the latest version of records.

Logic Implemented:

Hash-based change detection (crc32)

Lookup between source (CSV) and target (Azure SQL)

Conditional Split:

Insert new records

Update existing records when changes are detected

✅ SCD Type 2 – Addresses

Purpose: Preserve historical data.

Logic Implemented:

Active/inactive record tracking (IsActive flag)

Hash-based comparison

Expire old records and insert new versions

Surrogate key usage for historical tracking

⚡ Performance Optimization

The following Azure Data Factory optimizations are applied:

Data Integration Units (DIU) tuning

Degree of Copy Parallelism

Retry policies for fault tolerance

Staging enabled for large datasets

Controlled logging to reduce overhead

🔐 Security

All credentials are stored in Azure Key Vault

No hardcoded secrets

Secure Linked Services configuration
