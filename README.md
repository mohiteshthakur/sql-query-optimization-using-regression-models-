# MySQL Query Performance Prediction and Index Optimization

A Python, machine-learning, and MySQL project for exploring SQL query performance. The project uses MySQL execution plans to extract query characteristics, applies a previously trained Linear Regression model to predict query execution time, compares saved benchmark and index-experiment results, and provides a notebook workflow for analyzing new read-only SQL queries.

## Project Overview

The project focuses on understanding and analyzing SQL query performance through two complementary activities:

1. **Query performance prediction:** extract features from MySQL's JSON execution plan and use a saved Linear Regression pipeline to estimate query execution time.
2. **Index optimization analysis:** load and visualize previously recorded index benchmark results to compare query timings before and after candidate index tests.

The arranged notebook, `ml_final_arranged-checkpoint.ipynb`, is primarily a **project demonstration and analysis workflow**. It reconnects to an existing MySQL database, loads an existing trained model and saved CSV results, displays tables and charts, and lets users analyze new read-only `SELECT` queries. It does not retrain the model or automatically create or modify indexes.

## Key Features

- Connects to an existing MySQL database.
- Lists and verifies the database tables.
- Loads a saved Linear Regression model using Joblib.
- Reads previously generated model, benchmark, and index-result CSV files.
- Displays saved model evaluation metrics.
- Visualizes actual versus predicted execution time.
- Summarizes measured execution time by query template.
- Displays saved index optimization experiment results.
- Analyzes a new read-only SQL query using `EXPLAIN FORMAT=JSON`.
- Extracts query-plan features and predicts execution time.
- Measures query execution plus result-fetch time.
- Saves query results, summaries, SQL text, and execution plans.

## Technology Stack

| Technology | Role |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Interactive project workflow |
| MySQL | Relational database and query execution |
| MySQL Connector/Python | Connects Python to MySQL |
| Pandas | Loads, processes, displays, and exports tabular data |
| NumPy | Numerical operations |
| Scikit-learn | Trained regression pipeline |
| Matplotlib | Benchmark and prediction visualizations |
| Joblib | Loads the serialized model |
| IPython | Notebook display utilities |

## Machine Learning Approach

### Model

The arranged notebook loads a previously trained **Linear Regression pipeline** from a Joblib artifact. It does not train the model again.

### Input features

The model expects these features, in the saved feature order:

| Feature | Description |
|---|---|
| `estimated_rows` | Sum of MySQL's estimated rows examined per scan across table entries in the execution plan |
| `table_count` | Number of table entries found while traversing the execution plan |
| `index_used_count` | Number of table entries that report an index key |

The notebook obtains these values from `EXPLAIN FORMAT=JSON` and passes them to the loaded model.

### Target and prediction

The model was developed to estimate query execution time in seconds. During live query analysis, the notebook displays both the model's predicted time and the measured client-observed time.

### Saved evaluation metrics

The notebook loads the existing `final_model_metrics.csv` file and displays the following recorded result:

| Model | MAE (seconds) | RMSE (seconds) | R² |
|---|---:|---:|---:|
| Linear Regression | 0.080039 | 0.116693 | 0.184116 |

**Interpretation:** the recorded R² of approximately 0.184 indicates limited predictive power. Treat the output as an experimental estimate, not a guaranteed or production-grade latency prediction.

## Query Analysis Workflow

The `analyze_query()` helper provides an end-to-end analysis for a single read-only `SELECT` statement:

1. Accepts a SQL query.
2. Requests its execution plan using `EXPLAIN FORMAT=JSON`.
3. Traverses the JSON plan and extracts `estimated_rows`, `table_count`, and `index_used_count`.
4. Passes the extracted features to the saved Linear Regression model.
5. Executes the query and measures elapsed time, including fetching the result rows into Python.
6. Displays the extracted features, predicted time, measured time, returned-row count, query results, and JSON execution plan.
7. Saves the query, summary, complete result rows, and execution plan in the output folder.

The helper is intended for one read-only `SELECT` statement at a time. It rejects statements that do not begin with `SELECT` and queries containing internal semicolons. This is a basic guard, not a complete SQL security mechanism; only run trusted queries.

## Database Requirements

The notebook connects to a local MySQL database with these settings:

| Setting | Default in notebook |
|---|---|
| Host | `localhost` |
| Port | `3306` |
| User | `root` |
| Database | `sql_optimizer` |

The notebook verifies the presence of the following tables:

- `customers`
- `orders`

The example query joins these tables using `customer_id`, filters orders by date and amount, groups the results by city, and sorts by total revenue.

**Important:** the notebook expects the database and its data to exist already. It does not include a database schema or a data-generation script.

## Project Files

Keep the arranged notebook, saved model artifact, and required CSV files together in the project folder unless you update the paths in the notebook.

### Required model and saved input files

| File | Purpose |
|---|---|
| `linear_query_time_model(1).joblib` | Saved model artifact expected by the initial path configuration; contains the model and feature list |
| `final_model_metrics.csv` | Saved model evaluation metrics |
| `linear_regression_predictions.csv` | Actual and predicted execution-time values |
| `mysql_benchmark_features.csv` | Saved MySQL benchmark measurements and extracted features |
| `final_optimization_summary.csv` | Saved index optimization summary |
| `isolated_index_results.csv` | Saved isolated index experiment results |
| `index_optimization_results.csv` | Additional saved index experiment results |

The notebook also checks for other CSV files in the project folder. Missing optional result CSVs are skipped with a message.

### Generated output folder

The notebook creates a `project_outputs/` directory and writes tables, charts, and query-analysis artifacts there. Depending on which cells and queries are run, it can contain:

| Output | Description |
|---|---|
| `database_tables.csv` | Names of tables found in the MySQL database |
| `model_metrics_table.csv` | Copy of the displayed model metrics |
| `predictions_table.csv` | Copy of the prediction data displayed by the notebook |
| `actual_vs_predicted.png` | Scatter plot of measured versus predicted execution time |
| `benchmark_summary.csv` | Mean, median, and standard deviation of time by query template |
| `benchmark_mean_time_by_query.png` | Bar chart of mean execution time by query template |
| `index_improvement_comparison.png` | Visualization of saved index experiment results |
| `query_result_summary.csv` | Example query summary (filename depends on `save_prefix`) |
| `query_result_rows.csv` | Complete query result rows (filename depends on `save_prefix`) |
| `query_result_explain.json` | MySQL JSON execution plan |
| `query_result_sql.txt` | SQL statement analyzed |

The exact query-analysis filenames depend on the `save_prefix` supplied to `analyze_query()`.

## Installation and Setup

### 1. Prerequisites

- Python 3.9 or later.
- Jupyter Notebook or JupyterLab.
- A running MySQL server.
- The existing `sql_optimizer` database with the `customers` and `orders` tables.
- The saved model artifact and project CSV files listed above.

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn mysql-connector-python joblib jupyter
```

### 3. Arrange the project folder

Place the following files in the same folder:

```text
project/
├── ml_final_arranged-checkpoint.ipynb
├── linear_query_time_model(1).joblib
├── final_model_metrics.csv
├── linear_regression_predictions.csv
├── mysql_benchmark_features.csv
├── final_optimization_summary.csv
├── isolated_index_results.csv
├── index_optimization_results.csv
└── project_outputs/                  # created by the notebook
```

If your model file has a different name, update `MODEL_PATH` in the notebook. Also update the hardcoded model path in the model-loading cell so both locations point to the correct file.

### 4. Configure MySQL

The notebook requests the MySQL password at runtime using `getpass`, rather than requiring the password to be typed into the code.

If your MySQL host, port, username, or database name differs from the defaults, update the connection settings in the notebook. Ensure the `customers` and `orders` tables are available.

### 5. Run the notebook

Start Jupyter:

```bash
jupyter notebook
```

Open `ml_final_arranged-checkpoint.ipynb` and run the cells from top to bottom. When prompted, enter the MySQL password.

## Running a New SQL Query

Find the **Run and save a new query** section in the notebook. Edit the SQL assigned to `query`, then execute the cell.

Example query included in the notebook:

```sql
SELECT
    c.city,
    COUNT(o.order_id) AS total_orders,
    ROUND(SUM(o.amount), 2) AS total_revenue,
    ROUND(AVG(o.amount), 2) AS average_order_amount
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_date >= '2025-01-01'
  AND o.amount > 1000
GROUP BY c.city
HAVING COUNT(o.order_id) >= 5
ORDER BY total_revenue DESC
LIMIT 10;
```

The notebook displays the prediction, measured time, extracted features, returned rows, and MySQL execution plan. It saves the outputs in `project_outputs/`.

Use a different `save_prefix` for each query if you want to preserve multiple query runs.

## Important Notes and Limitations

- **This is an arranged workflow notebook:** it loads an existing model and saved experiment results; it does not reproduce model training or the original index-creation experiments.
- **Model artifact is required:** the notebook cannot make predictions if the Joblib model file is missing or its structure does not contain both `model` and `features`.
- **Path configuration:** the notebook contains a machine-specific Windows path in its model-loading cell. Update it for your own system. Prefer paths relative to the notebook directory for portability.
- **Database dependency:** the existing MySQL database and required tables must be configured separately.
- **Benchmark variability:** measured query times can vary with hardware, data volume, cache state, server load, and MySQL configuration.
- **Prediction limitations:** the saved model's R² is approximately 0.184, so predictions have limited explanatory power.
- **Timing definition:** live measured time includes query execution and fetching all result rows into Python. It is not a pure server-side execution-time measurement.
- **Index experiments:** the notebook displays previously saved index results; it does not create, drop, or modify indexes automatically.
- **Security:** the read-only query helper uses basic input checks, not a full SQL parser or security boundary. Run only trusted SQL and do not expose database credentials.

## Future Improvements

- Make all file paths relative to the notebook directory.
- Add a reproducible database schema and sample-data setup script.
- Add grouped cross-validation and evaluate the model on more query templates.
- Extract additional execution-plan features, such as access type, full table scans, sorting, temporary tables, and join operations.
- Collect repeated measurements under controlled cache and server-load conditions.
- Compare additional regression models and tune their hyperparameters.
- Improve prediction accuracy with a larger and more representative benchmark dataset.
- Add a user interface for query analysis and performance recommendations.

## Suggested Repository Structure

```text
mysql-query-performance-optimization/
├── ml_final_arranged-checkpoint.ipynb
├── linear_query_time_model(1).joblib
├── final_model_metrics.csv
├── linear_regression_predictions.csv
├── mysql_benchmark_features.csv
├── final_optimization_summary.csv
├── isolated_index_results.csv
├── index_optimization_results.csv
├── project_outputs/
└── README.md
```

## Author

**[Your Name]**

---

*This README describes the arranged notebook and its actual workflow. The model metrics and benchmark results are loaded from saved project files rather than recomputed by this notebook.*
