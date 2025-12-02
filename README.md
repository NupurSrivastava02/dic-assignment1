# DIC 587 – Assignment 1: CVE Lakehouse on Databricks  
**Student:** Nupur Srivastava  
**Course:** Data Intensive Computing (DIC 587)  
**Term:** Fall 2025  
**Instructor:** Dr Justin Del Vecchio  

---

## 📌 Overview  
This repository contains my submission for **Assignment 1: CVE Lakehouse**, implemented in a  
**single consolidated Python notebook**. 
The notebook implements the complete Medallion Architecture (Bronze → Silver → Analysis) using  
Databricks Community Edition and real-world CVE v5 JSON data for the year **2024**.

The notebook includes:  
- Bronze Layer Ingestion  
- Silver Layer Normalization  
- Exploratory SQL Analysis  
- Data quality checks  
- Screenshots of required results  

---

## 📂 Repository Contents

### ▶️ `Nupur_Srivastava_Assignment1_CVE_Lakehouse_16Nov25.ipynb`  
This notebook contains **all steps** required for Assignment 1, including:

1. **Bronze Layer**
   - Download + extract CVE v5 repository  
   - Recursive JSON ingestion using `recursiveFileLookup`  
   - Filtering by `cveMetadata.datePublished` to year 2024  
   - Delta table creation: `cve_bronze.records`  
   - Data quality assertions  
   - Screenshots of:
     - Row count (~40,000)
     - Delta files
     - `DESCRIBE DETAIL` output  

2. **Silver Layer**
   - Parsing + normalizing nested JSON  
   - `explode` operation for vendor/product arrays  
   - Creating normalized Delta tables using `saveAsTable()`  
   - Notes about CE persistence limitations  
   - Screenshots of exploded data  

3. **Exploratory SQL Analysis**
   - Severity distribution (Critical/High/Medium/Low)  
   - Vendor concentration analysis  
   - Publication trends  
   - Screenshots of SQL outputs  

---

## 📁 Screenshots  
Screenshots required for the deliverables are included in the `screenshots/` folder:

