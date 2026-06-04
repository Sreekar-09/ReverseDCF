# Reverse DCF Valuation Using SEC EDGAR and Yahoo Finance Data

## Project Overview

This project implements a Reverse Discounted Cash Flow (Reverse DCF) valuation framework using publicly available SEC EDGAR financial statement data and Yahoo Finance market data.

Unlike traditional DCF valuation, which estimates a firm's intrinsic value from projected future cash flows, Reverse DCF starts with the observed market price and determines the future cash flow performance implied by that valuation.

The objective of this project was to replicate the methodology presented in the reference research paper while using publicly available data sources and Python-based data processing workflows.

---



## Project Workflow

SEC EDGAR Data

↓

Ticker Mapping (CIK → Ticker)

↓

Yahoo Finance Price Retrieval

↓

Market Capitalization Calculation

↓

ROE Calculation

↓

ECF/P₀ Calculation

↓

Reverse DCF Implementation

↓

Pricing Error Analysis

---



## Repository Structure

```text
Reverse-DCF-Project/
│
├── notebooks/
│   ├── ticker.ipynb
│   ├── yahoo_finance.ipynb
│   └── reverse_dcf_analysis.ipynb
│
├── data/
│   ├── reverse_dcf_final.xlsx
│   ├── sector_summary.xlsx
│   └── critical_cashflow_matrix.xlsx
│
└── README.md
```



## Files

### Notebooks

| Notebook                   | Purpose                                               |
| -------------------------- | ----------------------------------------------------- |
| ticker.ipynb               | SEC data processing and ticker mapping                |
| yahoo_finance.ipynb        | Historical price retrieval and market cap calculation |
| reverse_dcf_analysis.ipynb | Reverse DCF implementation and pricing error analysis |

### Data Files

| File                          | Description                                |
| ----------------------------- | ------------------------------------------ |
| reverse_dcf_final.xlsx        | Final cleaned dataset used in the analysis |
| sector_summary.xlsx           | Sector-level summary statistics            |
| critical_cashflow_matrix.xlsx | Reverse DCF sensitivity matrix             |

---

## Technologies Used

* Python
* pandas
* NumPy
* yfinance
* Matplotlib
* Jupyter Notebook

---

## Author

Sreekar Reddy

University Project: Reverse Discounted Cash Flow Valuation Using Public Financial Data
