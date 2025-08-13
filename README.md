# Amazon-Books-Pipeline

This project contains an Apache Airflow DAG to **fetch "Data Engineering" books from Amazon**, clean the data, and store it in a PostgreSQL database.

## Overview

The pipeline implements an ETL (Extract, Transform, Load) workflow using Airflow with the following tasks:

1. **Fetch Amazon Data (Extract)**  
   Scrapes book details such as title, author, price, and rating from Amazon search results for data engineering books. Data is fetched page-by-page until the target number of books is collected.

2. **Clean Data (Transform)**  
   Cleans the scraped data by removing duplicates based on book title and formats it into a Pandas DataFrame.

3. **Create and Store Data in PostgreSQL (Load)**  
   Creates a `books` table in a PostgreSQL database if not exists, and inserts the cleaned book data into it.

## Components

- **Airflow Operators:** Uses `PythonOperator` for Python functions and `PostgresOperator` for executing SQL in PostgreSQL.
- **Postgres Hook:** Provides the connection abstraction to the PostgreSQL database.
- **Python Libraries:** Requests for HTTP, BeautifulSoup for HTML parsing, Pandas for data manipulation.

## DAG Details

- DAG ID: `fetch_and_store_amazon_books`
- Schedule: Daily (`schedule_interval=timedelta(days=1)`)
- Retries: 1 retry on failure with 5 minutes delay
- Start Date: June 20, 2024
- Tasks run sequentially: fetch data → create table → insert data

## How to Use

1. Install required Python packages including `apache-airflow`, `apache-airflow-providers-postgres`, `pandas`, `requests`, and `beautifulsoup4`.
2. Configure Airflow connection `books_connection` to point to your PostgreSQL database.
3. Place the DAG file in your Airflow DAGs folder.
4. Start Airflow scheduler and webserver.
5. The DAG will run daily and store latest data engineering books data in your PostgreSQL `books` table.

## Database Schema

The `books` table schema:

| Column  | Type   | Description          |
|---------|--------|----------------------|
| id      | SERIAL | Primary Key          |
| title   | TEXT   | Book title           |
| authors | TEXT   | Book authors         |
| price   | TEXT   | Book price (whole)   |
| rating  | TEXT   | Book rating (stars)  |

## Notes

- Amazon scraping depends on HTML structure; class names may need adjustment if Amazon changes layout.
- Make sure your Airflow environment has internet access and all Python dependencies installed.
- The pipeline respects uniqueness of books via titles using a Python set and Pandas deduplication.
- Use appropriate credentials and secure handling for your PostgreSQL connection.

---

*This project demonstrates a basic Airflow ETL pipeline integrating web scraping and PostgreSQL storage for learning and prototyping purposes.*
