# 📊 Interactive Sales Dashboard

A beginner-friendly Python data visualization project that analyzes monthly sales performance using **Pandas and Matplotlib**.

The project loads sales data from a CSV file, calculates key business metrics such as total sales, profit, and customers, and generates visualizations to understand monthly performance trends.

---

## 📌 Project Overview

The goal of this project is to transform simple sales data into useful business insights through Python-based data analysis and visualization.

The dataset contains monthly information about:

* Sales
* Profit
* Customers

The project then processes this data and generates visual representations of sales and profit performance.

---

## ✨ Features

### 📈 Monthly Sales Trend

A line chart is generated to visualize how sales change across the months.

### 💰 Profit Analysis

A bar chart shows monthly profit performance and makes it easier to compare profitability across months.

### 👥 Customer Analysis

The project calculates the total number of customers represented in the dataset.

### 📊 Business Metrics

The program calculates:

* Total Sales
* Total Profit
* Total Customers

### 💾 Processed Data Export

The processed dataset is exported as:

```text
dashboard_result.csv
```

---

## 🛠️ Tech Stack

* **Python**
* **Pandas** — data loading, processing, and aggregation
* **Matplotlib** — data visualization
* **CSV** — dataset storage

---

## 🔄 Workflow

```text
Sales CSV Data
      ↓
Load using Pandas
      ↓
Data Inspection
      ↓
Calculate Business Metrics
      ↓
      ├── Total Sales
      ├── Total Profit
      └── Total Customers
      ↓
Generate Visualizations
      ↓
      ├── Monthly Sales Trend
      └── Monthly Profit Performance
      ↓
Export Processed Dataset
```

---

## 📂 Project Structure

```text
Interactive-Dashboard-Development/
│
├── interactive_dashboard.py
├── sales_dashboard.csv
├── dashboard_result.csv
└── README.md
```

---

## 📊 Dataset

The dataset contains monthly sales information from **January to June**.

| Month    |  Sales | Profit | Customers |
| -------- | -----: | -----: | --------: |
| January  | 50,000 | 12,000 |       200 |
| February | 45,000 | 10,000 |       180 |
| March    | 60,000 | 15,000 |       240 |
| April    | 55,000 | 13,000 |       210 |
| May      | 70,000 | 18,000 |       300 |
| June     | 65,000 | 17,000 |       270 |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/sathwik-131/Interactive-Dashboard-Development.git
```

### 2. Navigate into the project

```bash
cd Interactive-Dashboard-Development
```

### 3. Install dependencies

```bash
pip install pandas matplotlib
```

### 4. Run the project

```bash
python interactive_dashboard.py
```

The program will:

1. Load the sales dataset.
2. Display the initial data.
3. Calculate total sales, profit, and customers.
4. Display the monthly sales trend.
5. Display monthly profit performance.
6. Export the processed data to `dashboard_result.csv`.

---

## 📈 Example Insights

Based on the included dataset:

* **Total Sales:** ₹345,000
* **Total Profit:** ₹85,000
* **Total Customers:** 1,400
* **Highest Monthly Sales:** May — ₹70,000
* **Highest Monthly Profit:** May — ₹18,000

These metrics demonstrate how basic Python data analysis can be used to identify business performance trends.

---

## 🧠 Skills Demonstrated

This project demonstrates foundational skills in:

* Python programming
* Pandas DataFrame operations
* CSV data handling
* Data aggregation
* Basic exploratory data analysis
* Data visualization
* Business metric calculation
* Exporting processed datasets

---

## 🔮 Future Improvements

The current project is intentionally simple. Possible improvements include:

* Interactive Plotly visualizations
* Streamlit dashboard interface
* Monthly filtering
* KPI cards
* Category-wise analysis
* Customer segmentation
* Sales forecasting
* Interactive charts and filters
* Deployment as a web application

---

## 👨‍💻 Author

**Sathwik B**

GitHub: [@sathwik-131](https://github.com/sathwik-131)

---

## 📌 Project Status

**Completed — Foundational Data Visualization Project**
