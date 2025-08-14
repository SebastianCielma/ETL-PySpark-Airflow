# PySpark + Apache Airflow — portfolio ETL (REST Countries API)

![Pipeline Diagram](docs/pipeline_diagram.png)

Projekt demonstracyjny ETL:
1. Pobiera dane z REST Countries API.
2. Zapisuje surowe JSON.
3. Uruchamia transformacje w PySpark.
4. Zapisuje wynik w Parquet i raport CSV.
