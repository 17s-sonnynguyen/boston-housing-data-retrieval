# Boston Housing and Crime Analysis

## Project Overview

This project investigates the relationship between crime and housing values in Boston using the Boston Housing dataset and externally retrieved crime data from the Boston Open Data Portal.

The primary focus of this project is **data retrieval**, demonstrating how external data sources can be collected and used to enrich an existing dataset and provide additional context for analysis.

---

## Research Question

**Can externally retrieved crime data provide additional insight into housing price differences in Boston?**

---

## Datasets

### 1. Boston Housing Dataset
The Boston Housing dataset contains information on housing values and neighborhood characteristics for 506 census tracts in Boston.

Key variables include:

- `crim` – Per capita crime rate
- `rm` – Average number of rooms per dwelling
- `lstat` – Percentage of lower-status population
- `medv` – Median value of owner-occupied homes

### 2. Boston Crime Dataset
Crime data was retrieved from the Boston Open Data Portal and contains over 262,000 crime incident records from 2023–2026.

Key variables include:

- Crime type
- District
- Date and time
- Location coordinates

Source:
https://data.boston.gov

---

## Project Structure

### Part 1: Problem Statement
Define the research question and project objectives.

### Part 2: Data Retrieval
Retrieve current crime data from the Boston Open Data Portal and load the Boston Housing dataset.

### Part 3: Data Preparation
Clean both datasets, handle missing values, and create summary crime metrics.

### Part 4: Exploratory Analysis
Analyze relationships between crime and housing values using visualizations and correlation analysis.

### Part 5: Key Findings
Summarize major insights discovered during the analysis.

### Part 6: Conclusion
Discuss how external data retrieval enhanced understanding of housing values.

---

## Key Findings

- Crime rate and housing value showed a moderate negative correlation (-0.388).
- Areas with higher crime generally had lower housing values.
- Crime incidents were concentrated in a small number of Boston districts.
- Retrieved crime data provided valuable context beyond the original housing dataset.

---

## Technologies Used

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Requests
- BeautifulSoup

---

## Results

The analysis suggests that crime remains an important factor when evaluating neighborhood housing values. By incorporating externally retrieved crime data, the project demonstrates how data collection and integration can provide richer insights than a single dataset alone.

---

## Author

Created as a short data science project focused on data retrieval, data preparation, and exploratory data analysis.