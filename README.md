# 📊 Big Data Analysis with Python

A Python-based data analysis project exploring **XML data ingestion, cleaning, validation, and visualisation** using Pandas, NumPy, and Matplotlib. The project works with real-world Twitter and city population datasets to perform end-to-end data engineering and analysis tasks.

---

## 📋 Project Overview

This project demonstrates a full data analysis pipeline in Python — from fetching raw XML data via API, through cleaning and validation, to statistical analysis and visualisation. A freestyle section also applies the same skills to a self-chosen Kaggle dataset.

---

## 🔍 What This Project Covers

| Task | Description |
|------|-------------|
| **Mathematical Modelling** | Geometric distance calculations with graph visualisation |
| **API Data Fetching** | Fetching XML data using `requests` |
| **XML Parsing** | Parsing XML trees with `xml.etree.ElementTree` |
| **Data Structuring** | Converting XML branches into lists of dictionaries |
| **Pandas DataFrames** | Building typed DataFrames from raw data |
| **Data Cleaning** | Handling missing values, standardising formats, removing bad records |
| **Data Validation** | Cross-referencing city/country/lat/lon mismatches |
| **Grouping & Aggregation** | Mean, median, standard deviation by country |
| **Data Visualisation** | Box plots with confidence intervals using Matplotlib |
| **Freestyle Analysis** | Custom dataset chosen from Kaggle with full analysis |

---

## 🧩 Key Analysis Tasks

### 1. Mathematical Problem — Crossing a Road at an Angle
- Calculates distance saved when crossing diagonally vs. via a crosswalk
- Finds the exact crossover point where risk exceeds gain
- Visualised with graphs

### 2. XML Data Pipeline (Twitter + Cities Dataset)
- Fetches live XML data from an API endpoint
- Parses into two branches: **tweets** and **cities**
- Converts to Pandas DataFrames with proper data types

### 3. Data Cleaning
- Standardises IDs to `XXXXXXXX-XXXX` format
- Removes records with missing critical fields (name, age, tweet, city, location)
- Phone numbers stripped to digits only; missing replaced with `'000'`
- Missing countries inferred from matching city records

### 4. Data Validation
- Detects lat/lon mismatches vs. city names
- Identifies cities placed in wrong countries
- Corrects or removes invalid records using `cities_data` as ground truth

### 5. Statistical Analysis & Visualisation
- Age stats (mean, median, std) per country
- Most active tweeting country
- City with highest tweeters per capita
- Box plot of age distribution per country

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Requests | HTTP API calls |
| xml.etree.ElementTree | XML parsing |
| Jupyter Notebook | Interactive development environment |

---

## 📁 Project Structure

```
big-data-analysis-python/
├── README.md
├── .gitignore
├── requirements.txt
└── notebooks/
    └── big-data-analysis.ipynb    # Full analysis notebook
```

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install -r requirements.txt
```

### Run the Notebook
```bash
jupyter notebook notebooks/big-data-analysis.ipynb
```

---

## 👤 Author

**Hashir Tariq** — Data Analysis / Software Engineering  
*Created: March 2022*

---

## 📄 License

MIT License — Open for educational and portfolio reference.
