# 🛡️ DataSentinel
## Data Quality & Anomaly Detection Platform

Working with datasets made me realize that collecting data is only one part of the process. Before using data for analysis or building pipelines, we also need to make sure it is reliable.

That's the idea behind **DataSentinel**.

DataSentinel is a Python-based data quality monitoring platform that I developed to identify common data quality issues and unusual patterns in customer data.

It analyzes datasets for missing values, duplicate records, schema inconsistencies and behavioral anomalies, then presents the results through an interactive Streamlit dashboard.

I built this project to understand how data quality monitoring works in practical data engineering workflows.

The main goal is simple: identify data problems early, understand their impact and make datasets more reliable for further processing.

---

## ✨ Features

### 1. Completeness Analysis

DataSentinel checks datasets for missing values and calculates the percentage of available data.

It reports:

- Total rows
- Total columns
- Missing values
- Completeness score
- Quality status

Example:

```text
Dataset: customers_corrupted.csv
Rows: 5,000
Columns: 7
Missing values: 500
Completeness Score: 98.57/100
Status: WARNING
```

### 2. Duplicate Detection

The duplicate detection module identifies repeated records and calculates the duplicate rate.

Example:

```text
Dataset: customers_duplicates.csv
Rows: 5,250
Duplicate rows: 250
Duplicate rate: 4.76%
Status: WARNING
```

### 3. Schema Validation

DataSentinel checks whether a dataset follows the expected customer schema.

It identifies:

- Expected columns
- Actual columns
- Missing columns
- Unexpected columns

Example:

```text
Dataset: customers_schema_broken.csv
Expected columns: 7
Actual columns: 6
Missing columns: ['state']
Status: CRITICAL
```

### 4. Behavioral Anomaly Detection

The anomaly detection module looks for unusual customer behavior using customer-level behavioral features.

The system analyzes information such as:

- Number of orders
- Total spending
- Average order value

Example:

```text
Dataset: customers_anomalies.csv
Rows: 5,000
Anomaly Rate: 0.80%
Status: WARNING
```

### 5. Feature Engineering

DataSentinel creates customer-level behavioral features from customer and order data.

Generated features include:

```text
number_of_orders
total_spent
average_order_value
```

These features are used by the anomaly detection pipeline.

### 6. Issue Simulation

To test the quality checks, DataSentinel includes scripts that introduce controlled data problems.

These scripts can simulate:

- Missing email values
- Duplicate records
- Schema changes
- Artificial behavioral anomalies

This helps test whether the detection modules identify known data quality problems.

### 7. SQLite Reporting Database

DataSentinel uses SQLite to store quality reports.

The reporting layer records information such as:

- Dataset name
- Report date
- Overall status
- Quality metrics

This provides a way to maintain and display previous quality reports.

### 8. Interactive Streamlit Dashboard

The Streamlit dashboard provides a visual interface for exploring dataset quality.

It displays:

- Number of reports generated
- Latest report
- Overall quality status
- Report date
- Dataset quality score
- Completeness
- Duplicate rate
- Schema status
- Anomaly rate
- Quality metrics
- Dataset information

Users can select different datasets and explore their quality results through the dashboard.

---

## 🏗️ Project Architecture

```text
DataSentinel/
│
├── dashboard/
│   └── app.py
│
├── data/
│   ├── raw/
│   │   └── customer and transaction datasets
│   │
│   └── processed/
│       ├── customer_features.csv
│       ├── customers_anomalies.csv
│       ├── customers_corrupted.csv
│       ├── customers_duplicates.csv
│       └── customers_schema_broken.csv
│
├── database/
│   └── database.py
│
├── src/
│   ├── anomaly/
│   │   ├── detector.py
│   │   ├── features.py
│   │   └── inject_anomalies.py
│   │
│   ├── ingestion/
│   │   └── generate_data.py
│   │
│   ├── quality/
│   │   ├── completeness.py
│   │   ├── duplicates.py
│   │   ├── inject_issues.py
│   │   └── schema.py
│   │
│   └── reporting/
│       └── quality_report.py
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🔄 DataSentinel Workflow

The project follows a simple data quality monitoring workflow:

1. Load raw customer and transaction datasets.
2. Analyze completeness, duplicates and schema consistency.
3. Generate customer-level behavioral features.
4. Detect unusual customer behavior.
5. Store quality results in SQLite.
6. Display the results through the Streamlit dashboard.

```text
             ┌──────────────────┐
             │   Raw Datasets   │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Quality Analysis │
             └────────┬─────────┘
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     Completeness  Duplicates   Schema
          │           │           │
          └───────────┼───────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Feature Creation │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ Anomaly Detection│
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │ SQLite Reporting │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │    Streamlit     │
             │    Dashboard     │
             └──────────────────┘
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application and analysis |
| Pandas | Data processing and analysis |
| SQLite | Quality report storage |
| Streamlit | Interactive dashboard |
| NumPy | Numerical analysis |
| Pathlib | File and directory management |
| Git | Version control |
| GitHub | Source code hosting |

---

## 📊 Example Quality Results

DataSentinel was tested using intentionally corrupted datasets to check whether the quality modules identify known data problems.

| Dataset | Test | Result |
|---|---|---|
| `customers_corrupted.csv` | Missing values | 🟡 Warning |
| `customers_duplicates.csv` | Duplicate records | 🟡 Warning |
| `customers_schema_broken.csv` | Schema violation | 🔴 Critical |
| `customers_anomalies.csv` | Behavioral anomalies | 🟡 Warning |

### Completeness Test

```text
Dataset: customers_corrupted.csv
Rows: 5,000
Columns: 7
Completeness: 98.57%
Status: WARNING
```

### Duplicate Test

```text
Dataset: customers_duplicates.csv
Rows: 5,250
Duplicate rows: 250
Duplicate rate: 4.76%
Status: WARNING
```

### Schema Test

```text
Dataset: customers_schema_broken.csv
Expected columns: 7
Actual columns: 6
Missing columns: ['state']
Status: CRITICAL
```

### Anomaly Test

```text
Dataset: customers_anomalies.csv
Rows: 5,000
Anomaly rate: 0.80%
Status: WARNING
```

---

## 🚀 Getting Started

Follow these steps to run DataSentinel locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Aniketh026/DataSentinel.git
```

Navigate to the project directory:

```bash
cd DataSentinel
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Dashboard

```bash
python -m streamlit run dashboard/app.py
```

The dashboard will open locally in your browser.

---

## 🧪 Running the Quality Checks

Run individual modules from the project root.

### Completeness Analysis

```bash
python src/quality/completeness.py
```

### Duplicate Detection

```bash
python src/quality/duplicates.py
```

### Schema Validation

```bash
python src/quality/schema.py
```

### Behavioral Anomaly Detection

```bash
python src/anomaly/detector.py
```

### Feature Engineering

```bash
python src/anomaly/features.py
```

### Quality Reporting

```bash
python src/reporting/quality_report.py
```

---

## 🎯 Project Goals

I developed DataSentinel to explore how data quality monitoring can be included in practical data processing workflows.

The project focuses on:

- Identifying data quality issues
- Automating quality validation
- Detecting unusual customer behavior
- Calculating data quality scores
- Maintaining quality reports
- Visualizing dataset health

---

## 🔮 Future Improvements

There are several features I would like to add as the project develops:

- PDF and CSV quality report downloads
- Automated data cleaning
- Scheduled dataset monitoring
- Email or Slack alerts for critical issues
- Additional anomaly detection techniques
- Machine learning-based data quality prediction
- REST API integration
- Cloud deployment
- Historical quality trend visualization

---

## 👨‍💻 Author

**Aniketh Reddy**

B.Tech – Computer Science and Engineering  
Lovely Professional University, Punjab, India

GitHub: [Aniketh026](https://github.com/Aniketh026)

---

## 📄 License

This project is intended for educational and portfolio purposes.
