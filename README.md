# Enterprise Retail Data Engineering Project

## End-to-End Data Engineering Pipeline

This project implements an industry-grade **End-to-End Data Engineering Pipeline** for retail data processing.

The project is based on a modular ETL architecture and supports multiple environments:

- Development
- QA
- Production

---

## Architecture

Below is the system architecture:

![Architecture](docs/architecture.png)

---

## Project Structure

```
docs/
   architecture.png
   database_schema.drawio

resources/
   dev/
   qa/
   prod/
   sql_scripts/

src/

main/
   read/
   transformations/
   write/
   utility/
   upload/
   download/

test/
```

---

## Technologies Used

- Python
- PySpark
- SQL
- Databricks Compatible
- Config Driven Pipeline

---

## Features

✔ End-to-End ETL Pipeline  
✔ Modular Code Structure  
✔ Environment Configurations  
✔ SQL Table Scripts  
✔ Automated Data Generation  
✔ Scalable Design

---

## Execution Environment

This project was executed locally using the file system as storage.

The architecture supports:

- AWS S3
- Databricks
- Cloud Storage

---

## How To Run

Install dependencies:

```
pip install -r requirements.txt
```

Run pipeline modules from:

```
src/main
```

---

## Author

**Abhishek Hendge**

GitHub:

https://github.com/Abhishek4779
