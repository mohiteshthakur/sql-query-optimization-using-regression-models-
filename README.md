# MySQL Query Performance Prediction and Index Optimization Using Machine Learning

A reproducible Jupyter Notebook project that benchmarks SQL queries in MySQL, extracts approximate query-plan features, compares Linear Regression with Random Forest, and experiments with database indexes.

## Project overview

Database queries can have very different execution costs depending on filters, joins, sorting, aggregation, data volume, and indexes. This project explores whether simple machine-learning models can estimate query elapsed time from features extracted from MySQL execution plans. It also measures how selected indexes affect a small read-only query workload.

**This is a prototype for analysis and learning. It is not an automatic SQL optimiser.** It does not rewrite SQL or automatically select and deploy production indexes.

## Features

- MySQL 8 connection and schema verification
- Diverse read-only SQL benchmark workload
- Repeated query timing with warm-up runs
- `EXPLAIN FORMAT=JSON` plan parsing
- Feature extraction:
    - `estimated_rows`
    - `table_count`
    - `index_used_count`
- Linear Regression and Random Forest comparison
- Query-template grouped train/test split using `GroupShuffleSplit`
- MAE, RMSE, and R² evaluation
- Slow-query template analysis
- Candidate date and amount index experiments
- Measured-versus-predicted and index-improvement plots
- Reusable function to analyse a new read-only SELECT query

## Technology stack

- Python
- Jupyter Notebook
- MySQL 8
- pandas and NumPy
- scikit-learn
- Matplotlib
- mysql-connector-python
- joblib

## Repository structure

```
.
├── mysql_query_performance_optimization.ipynb
├── README.md
├── requirements.txt
├── models/
│   └── query_performance_model.joblib   # generated after training
└── artifacts/
    ├── mysql_benchmark_features.csv
    ├── query_timing_summary.csv
    ├── model_comparison.csv
    ├── heldout_predictions.csv
    ├── slow_query_templates.csv
    ├── index_optimization_results.csv
    └── *.png                               # generated plots
```

The `models/` and `artifacts/` contents are generated when the notebook is executed. They do not need to exist before the first run.

## Database setup

The notebook expects a MySQL database named `sql_optimizer` with two tables:

```
CREATE DATABASE IF NOT EXISTS sql_optimizer;
USE sql_optimizer;

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    city VARCHAR(50),
    age INT,
    salary DECIMAL(10,2)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    amount DECIMAL(10,2),
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

Populate these tables with representative data before running the benchmark. The notebook checks that both tables exist but does not generate or overwrite your data.

## Installation

Create and activate a virtual environment (recommended), then install the dependencies:

```
python -m venv .venv
```

Windows:

```
.venv\Scripts\activate
```

macOS/Linux:

```
source .venv/bin/activate
```

Install packages:

```
pip install -r requirements.txt
```

Launch Jupyter:

```
jupyter notebook
```

Open `mysql_query_performance_optimization.ipynb` and run the cells from top to bottom.

## MySQL connection configuration

The notebook prompts for the MySQL password using `getpass`, so the password is not written into the notebook output. It uses these defaults:

- Host: `localhost`
- Port: `3306`
- User: `root`
- Database: `sql_optimizer`

You can override host, port, user, and database using environment variables:

```
MYSQL_HOST
MYSQL_PORT
MYSQL_USER
MYSQL_DATABASE
```

Never commit database passwords, API keys, or other credentials to GitHub. If a real password was previously committed or exposed, rotate it.

## How the notebook works

1. **Connect and inspect:** verifies the database tables and row counts.
2. **Build workload:** defines read-only SQL templates covering filters, date/amount conditions, joins, sorting, and aggregation.
3. **Benchmark:** warms up each query and records repeated elapsed times.
4. **Extract plan features:** reads MySQL JSON plans and derives approximate row, table, and index counts.
5. **Train models:** compares Linear Regression and Random Forest on the same query-template grouped split.
6. **Evaluate:** reports MAE, RMSE, and R² and saves held-out predictions.
7. **Index experiments:** measures selected queries before and after candidate indexes.
8. **Live analysis:** predicts and measures a new read-only SELECT query.

## Understanding the evaluation

- **MAE:** average absolute prediction error, in seconds.
- **RMSE:** square root of mean squared error, in seconds; larger errors receive more weight.
- **R²:** proportion of target variance explained on the test set. A low or negative value indicates weak predictive performance on that split.

The notebook uses `GroupShuffleSplit` with query template names as groups. This prevents repeated measurements of the same template from appearing in both training and test sets. This is a more meaningful test of generalisation to unseen query templates than a random row split.

## Important measurement limitation

The timing code measures the elapsed duration around:

```
cursor.execute(query)
rows = cursor.fetchall()
```

Therefore, the recorded time includes query execution, result fetching, and Python–MySQL communication overhead. It is not a pure server-side execution-time measurement. `EXPLAIN FORMAT=JSON` provides estimated plan information; it does not provide the measured execution time used as the target.

## Index experiment safety

Index creation changes the database schema and can affect storage and write performance. Run index experiments only on a development or test database. Review existing indexes and foreign-key dependencies before creating or dropping indexes. The notebook does not automatically drop existing indexes.

An index improvement observed in one benchmark run is workload- and environment-dependent. Caching, server load, data distribution, and query-plan changes can affect results.

## Limitations and future work

- The feature set is intentionally small and may not capture all causes of query latency.
- `EXPLAIN` estimates are not actual row counts or execution times.
- Query timings vary with caching, server load, hardware, and result size.
- A modest R² should be reported honestly; it does not support claims of highly accurate prediction.
- Future work could add more representative query templates, richer plan features, controlled repeated benchmark sessions, and further model comparisons such as gradient boosting.
- The current system provides analysis and prediction; it does not automatically optimise or rewrite queries.

## 

## Author

Name = Mohitesh Thakur

E-mail= thakurmohitesh@gmail.com
