
# REST Countries ETL with PySpark and Apache Airflow

## Project Overview
This project implements an end-to-end ETL pipeline that extracts data from the public **REST Countries** API (`https://restcountries.com/v3.1/all`), processes it using **PySpark**, and stores both a cleaned dataset in **Parquet** format and an aggregated summary in CSV. The pipeline is orchestrated using **Apache Airflow**, allowing automated, scheduled runs.

## Architecture
The workflow consists of the following steps:

1. **Extract**: Fetch data from the REST Countries API using Python `requests` and save it as JSON in `data/raw/`.
2. **Transform**: Use PySpark to normalize nested JSON fields, cast data types, and derive additional columns (e.g., population density or small country flag).
3. **Load**: Save the processed dataset to Parquet (`data/processed/`) and a summary CSV (`data/output/`).
4. **Orchestration**: Apache Airflow DAG triggers extraction first, then runs the PySpark transformation and loading steps.

```
[REST Countries API]
        ↓
  Extract JSON → data/raw/countries.json
        ↓
    Transform with PySpark
        ↓
Processed Parquet → data/processed/
Summary CSV → data/output/
```

## Project Structure
```
project_root/
│
├── dags/
│   └── etl_dag.py           # Airflow DAG definition
├── data/
│   ├── raw/                 # Raw JSON from API
│   ├── processed/           # Cleaned Parquet dataset
│   └── output/              # Summary CSV
├── src/
│   └── etl/
│       ├── extract.py       # API extraction logic
│       ├── transform.py     # PySpark transformations
│       └── job.py           # Spark job orchestration
├── tests/
│   └── test_transform.py    # Unit tests for transformation
├── requirements.txt         # Python dependencies
└── README.md
```

## Technologies Used
- **Python 3.10+**
- **PySpark** for distributed data processing
- **Apache Airflow** for workflow orchestration
- **Requests** for API calls
- **PyTest** for unit testing
- **Parquet/CSV** for storage
