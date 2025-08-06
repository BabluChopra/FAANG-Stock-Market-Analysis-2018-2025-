# FAANG-Stock-Market-Analysis-2018-2025

<img width="1370" height="774" alt="image" src="https://github.com/user-attachments/assets/759d265b-c4aa-4144-882c-77a6283d8e38" />



1. Introduction
This project presents a comprehensive analysis of FAANG stocks (Facebook, Apple, Amazon, Netflix, Google) from 2018 to 2025 using Python (Jupyter Notebook) and Power BI. The goal is to explore stock trends, calculate risk metrics, and visualize relationships such as correlations and cumulative returns.

2. Data Source
We used the Yahoo Finance API (yfinance) to pull daily historical stock data including Open, High, Low, Close, Adjusted Close, and Volume. The data spans from 2018 to 2025 and covers five key stocks:

Facebook (FB)

Apple (AAPL)

Amazon (AMZN)

Netflix (NFLX)

Google (GOOG)

No manual downloads were necessary.

3. Python Analysis in Jupyter Notebook
Key analysis steps:

a. Data Cleaning & Preparation

Removed nulls

Restructured and merged data into a clean format

Calculated daily returns, moving averages, and cumulative returns

b. Metrics Calculated

CAGR (Compound Annual Growth Rate)

Annualized Volatility

Sharpe Ratio

Maximum Drawdown

YTD Return %

c. Visualizations

Stock Price Trends (with SMA 20 and SMA 50)

Cumulative Return ($1 investment growth)

Risk vs Return Scatter Plot

Volume Chart

Correlation Heatmap

4. Power BI Dashboard
A dynamic and interactive dashboard was created with slicers for Ticker, Date Range, and Metrics. Tooltip pages were also added for deeper stock analysis.

Key components:

KPI Cards (CAGR, Volatility, Sharpe Ratio, Max Drawdown, YTD Return)

Line Chart: Price with SMA overlays

Scatter Plot: Risk vs Return

Bar Chart: Volume Analysis

Correlation Matrix

Cumulative Return Chart

Ticker Slicer

Metric Slicer

Tooltip Pages

Optional Pie Chart: Proportional metrics

5. Technologies Used
Python Libraries: yfinance, pandas, numpy, matplotlib, seaborn, plotly

Business Intelligence Tool: Power BI Desktop

Development Platforms: Jupyter Notebook, Power BI

6. Conclusion
This project successfully combines data analysis in Python and data visualization in Power BI to evaluate FAANG stock performance over time. It serves as a valuable resource for identifying stock trends, risk-reward ratios, and inter-stock relationships. Both investors and analysts can use this to make informed decisions.




# 📈 FAANG Stock Market Analysis (2018–2025)

This project provides an in-depth analysis and visualization of FAANG stock performance between 2018 and 2025 using Python and Power BI.

FAANG = Facebook (Meta), Apple, Amazon, Netflix, Google

---

## 📌 Project Overview

This project is designed to:

- Analyze historical stock performance of FAANG companies
- Calculate key financial indicators such as CAGR, Sharpe Ratio, Volatility, and Max Drawdown
- Visualize stock price trends, risk-return tradeoffs, and correlations
- Build a powerful and interactive Power BI dashboard with tooltips and dynamic filters

---

## 📊 Tools & Technologies

| Tool            | Purpose                                   |
|-----------------|--------------------------------------------|
| `yfinance`      | Download historical FAANG stock data       |
| `pandas`        | Data manipulation                          |
| `numpy`         | Financial metric calculations              |
| `matplotlib`    | Basic plotting in Python                   |
| `seaborn`       | Correlation heatmaps                       |
| `Power BI`      | Advanced dashboard and interactive visuals |
| `Jupyter Notebook` | Exploratory analysis and preprocessing |



FAANG-Stock-Analysis/
│
├── data/ # Collected data (if exported)
├── notebooks/ # Jupyter Notebooks
│ └── faang_analysis.ipynb # Full data analysis pipeline
├── powerbi_dashboard.pbix # Final Power BI dashboard file
├── assets/ # Images/screenshots of visuals
├── README.md # Project overview (this file)
└── LICENSE

## 📁 Project Structure


---

## 📈 Key Metrics Computed

- **CAGR (Compound Annual Growth Rate)**
- **Annualized Volatility**
- **Sharpe Ratio** *(risk-adjusted return)*
- **Maximum Drawdown**
- **YTD Return (%)**

---

## 📉 Visualizations Created

### In Python (Jupyter Notebook):
- Price trend with SMA (20 & 50)
- Cumulative return chart
- Risk vs Return scatter plot
- Volume bar chart
- Correlation heatmap

### In Power BI:
- KPI Cards (CAGR, Sharpe Ratio, etc.)
- Price trend with slicers
- Risk vs Return colored by Sharpe Ratio
- Correlation matrix (interactive)
- Cumulative returns
- Volume chart (by ticker/date)
- Tooltips on hover for detailed views
- Optional pie chart for metric proportions

---

## 🚀 How to Run the Project

### 📌 Step 1: Clone the Repository
pip install yfinance pandas numpy matplotlib seaborn
jupyter notebook notebooks/faang_analysis.ipynb
📌 Step 4: Open Power BI Dashboard
Open powerbi_dashboard.pbix using Power BI Desktop to explore the interactive visuals.

💡 Project Highlights
Real-time data pulled from Yahoo Finance

Advanced data preprocessing in Python

Investment-grade visualizations in Power BI

Modular and scalable design for future enhancements

🙌 Acknowledgements
Yahoo Finance for stock data

Power BI for business intelligence tools

OpenAI for guidance and support
