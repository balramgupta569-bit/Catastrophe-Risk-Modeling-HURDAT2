# Catastrophe Risk Modeling of Atlantic Hurricane Landfalls Using NOAA HURDAT2 Data

## Project Overview

This project analyzes historical Atlantic hurricane landfalls using NOAA's HURDAT2 database (1851–2025). The objective is to estimate catastrophe risk by analyzing hurricane frequency and severity, then simulating future hurricane seasons using Monte Carlo techniques to estimate potential financial losses.

---

## Objectives

- Parse raw NOAA HURDAT2 hurricane data
- Identify hurricane landfall events
- Analyze historical hurricane frequency and severity
- Classify storms using the Saffir-Simpson Hurricane Wind Scale
- Simulate future hurricane seasons using Monte Carlo simulation
- Estimate Expected Annual Loss (EAL)
- Measure tail risk and loss exceedance probabilities

---

## Dataset

**Source:** NOAA HURDAT2 Atlantic Hurricane Database

Coverage:

- Atlantic Basin
- 1851–2025
- Six-hourly hurricane observations
- Hurricane location
- Maximum sustained wind speed
- Storm status
- Landfall indicators

---

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Methodology

### 1. Data Parsing

- Read raw HURDAT2 text file
- Parse hurricane headers and observation records
- Convert data into a structured Pandas DataFrame

### 2. Landfall Identification

- Extract landfall events using the HURDAT2 landfall indicator (`L`)

### 3. Hurricane Classification

Storms were classified into:

- Tropical Depression
- Tropical Storm
- Category 1
- Category 2
- Category 3
- Category 4
- Category 5

based on maximum sustained wind speed.

### 4. Historical Analysis

- Annual landfall frequency
- Hurricane category distribution
- Wind speed distribution

### 5. Monte Carlo Simulation

Two simulation approaches were implemented:

- Fixed annual landfalls
- Poisson-based annual landfall frequency

Each simulation generated **10,000 synthetic hurricane seasons**.

### 6. Risk Metrics

Calculated:

- Expected Annual Loss (EAL)
- Tail Risk (90th, 95th and 99th percentiles)
- Loss Exceedance Probabilities
- Loss Exceedance Curve

---

## Key Results

### Historical Statistics

- Total Landfall Events: **1,175**
- Mean Annual Landfalls: **7.39**
- Median Annual Landfalls: **6**

### Landfall Categories

- Tropical Storm: **44.6%**
- Category 1: **21.5%**
- Category 2: **12.3%**
- Category 3: **10.5%**
- Category 4: **5.6%**
- Category 5: **1.7%**

### Monte Carlo Results

- Expected Annual Loss (EAL): **$887.6 Million**
- Median Annual Loss: **$578.5 Million**
- 95th Percentile Loss: **$2.82 Billion**
- 99th Percentile Loss: **$4.02 Billion**

### Loss Exceedance Probabilities

- P(Loss > $500M) = **53.78%**
- P(Loss > $1B) = **32.00%**
- P(Loss > $2B) = **13.72%**
- P(Loss > $3B) = **3.64%**
- P(Loss > $4B) = **1.02%**

---

## Project Structure

```
Catastrophe-Risk-Project/
│
├── data/
├── figures/
├── notebooks/
├── reports/
└── README.md
```

---

## Future Improvements

- Use real insured loss data
- Include exposure and vulnerability models
- Model storm tracks and landfall locations
- Implement return period analysis
- Build a complete catastrophe risk model

---

## Author

**Balram Gupta**

M.A. Economics | Data Analytics | Catastrophe Risk Modeling | Python | SQL | Econometrics
