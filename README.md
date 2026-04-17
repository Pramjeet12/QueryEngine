# Query Engine

Query Engine is an end-to-end **Natural Language to SQL (NL2SQL)** system designed for clinic analytics. It enables users to ask plain-English questions, automatically converts them into safe SQL queries, executes them on a SQLite database, and returns structured JSON responses with optional visualizations.

The system leverages **Vanna 2.0 and Google Gemini** to bridge natural language and database querying, making analytics accessible without writing SQL.

---

## Project Highlights

* Complete NL2SQL pipeline from user query to validated SQL execution
* Context-aware query generation using memory-seeded examples
* Safe SQL execution with strict validation rules
* Structured API responses for dashboards and applications
* Automatic chart generation using Plotly
* Production-ready backend using FastAPI

---

## Features

### 1. Natural Language to SQL Conversion

* Converts user queries into executable SQL
* Eliminates manual query writing

### 2. SQL Safety Validation

* Enforces SELECT-only queries
* Prevents destructive operations

### 3. Smart Query Execution

* Executes validated SQL on SQLite
* Returns structured JSON output

### 4. Visualization Support

* Generates chart specifications (bar, line, pie)
* Improves interpretability of results

---

## How The System Works

1. User sends a query to `/chat` endpoint
2. API validates input and request limits
3. Cached results are returned if available
4. Vanna agent + Gemini generate SQL
5. SQL is validated for safe execution
6. Query runs on SQLite database (`clinic.db`)
7. Results are returned in structured JSON
8. Optional chart spec is generated

---

## Complete Pipeline Implemented

This project includes the complete lifecycle:

### 1. Data Pipeline

* Database creation and seeding

### 2. AI Pipeline

* Natural language understanding
* SQL generation using LLM
* Memory-based improvement

### 3. Validation Pipeline

* SQL safety checks
* Query enforcement rules

### 4. Application Pipeline

* FastAPI backend
* JSON response formatting
* Chart generation

---

## Tech Stack

* Python 3.11
* FastAPI
* Vanna 2.0
* Google Gemini (gemini-2.5-flash)
* SQLite
* Plotly

---

## Repository Structure

```
.
├── main.py
├── vanna_setup.py
├── setup_database.py
├── seed_memory.py
├── sql_validator.py
├── test_queries.py
├── clinic.db
├── requirements.txt
├── RESULTS.md
└── README.md
```

---

## API Endpoints

### POST /chat

* Accepts natural language query
* Returns SQL + results + optional chart

### GET /health

* Returns system health status

---

## SQL Safety Rules

* Only SELECT queries allowed
* No destructive or administrative commands
* Single statement execution only

---

## Data Model

* Patients (200 records)
* Doctors (15 records)
* Appointments (500 records)
* Treatments (350 records)
* Invoices (300 records)

---

## Validation Results

* Benchmark Score: **20/20 passed**
* Full details available in `RESULTS.md`

---

## Future Improvements

* Add authentication and user tracking
* Support multiple databases (PostgreSQL, MySQL)
* Improve SQL generation accuracy with better prompts

