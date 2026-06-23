# SQL Data Cleaning Project

## Project Overview

This project focuses on cleaning and preparing raw data using SQL Server.

The main objective of this project is to transform raw and unorganized data into a clean and structured dataset that can be used for further analysis.

The project demonstrates real-world data cleaning techniques commonly used by Data Analysts.

---

## Dataset Used

The project uses a housing dataset containing property-related information.

The dataset includes:

- Property Address
- Owner Address
- Sale Date
- Sale Price
- Parcel ID
- Property Details
- Vacant Property Information

---

## Tools Used

- SQL Server
- SQL Server Management Studio (SSMS)
- Excel / CSV
- GitHub

---

## Data Cleaning Tasks Performed

### 1. Date Format Standardization

Converted date values into a proper date format for consistency and analysis.

---

### 2. Handling Missing Values

Identified missing property address values and populated them using related records.

---

### 3. Data Transformation

Split address columns into separate fields:

- Address
- City
- State

This improved data readability and usability.

---

### 4. Data Standardization

Converted inconsistent values into a standard format.

Example:

Before:
- Y
- N

After:
- Yes
- No

---

### 5. Removing Duplicate Records

Used SQL window functions to identify and remove duplicate records.

---

### 6. Removing Unused Columns

Removed unnecessary columns to create a cleaner dataset.

---

## SQL Concepts Used

- SELECT Statements
- WHERE Clause
- UPDATE Queries
- ALTER TABLE
- JOIN
- CASE Statements
- String Functions
- SUBSTRING
- CHARINDEX
- PARSENAME
- CTE (Common Table Expression)
- ROW_NUMBER()
- Window Functions
