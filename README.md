# Query Engine

Query Engine is an AI-powered Natural Language to SQL API for clinic analytics. It converts plain-English questions into safe SQL, executes queries on SQLite, and returns structured JSON results with optional chart data.

Built with Vanna 2.0, Google Gemini, FastAPI, and SQLite.

## Why Query Engine

- Translate business questions into SQL without writing queries manually
- Enforce safe SQL execution through validation rules
- Return API-friendly output for dashboards and frontend apps
- Improve response quality using memory-seeded examples
- Include production-friendly features: caching, rate limiting, and structured logs

## How It Works

1. A user sends a question to the POST /chat endpoint.
2. The API validates input and checks request limits.
3. Cached results are returned immediately when available.
4. Vanna agent uses Gemini to generate SQL.
5. SQL is validated to allow safe, SELECT-only execution.
6. The query runs on clinic.db and returns rows/columns.
7. If applicable, a Plotly chart spec is generated and added to response.

## Core Stack

- Google Gemini (gemini-2.5-flash): LLM for text-to-SQL generation
- Vanna 2.0 Agent: orchestration, tool usage, and memory integration
- FastAPI: API service layer
- SQLite: local clinic dataset storage
- Plotly: chart generation for result visualization

## Features

- Natural language querying over clinic data
- SQL safety validation before execution
- Automatic chart generation (bar, line, pie)
- In-memory query caching with TTL
- Per-IP rate limiting
- Structured request/response logging
- Health endpoint with DB and memory status

## Prerequisites

- Python 3.11+
- Google AI API key: https://aistudio.google.com/apikey

## Setup and Execution Guide

This section explains not just the commands, but why each step is required so anyone viewing your GitHub repository can run the project confidently.

### 1. Enter the project directory

Move into the repository folder before running any scripts so all file paths resolve correctly.

```bash
cd QueryEngine
```

### 2. Create and activate a virtual environment

Use an isolated environment to avoid dependency conflicts with globally installed packages.

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 3. Install required packages

Install all Python dependencies used by the API server, Vanna agent pipeline, and charting logic.

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a .env file in the project root and provide your Gemini API key.

```env
GOOGLE_API_KEY=your_google_api_key_here
```

Without this key, LLM-based SQL generation will fail.

### 5. Create and seed the working data

Run the database setup script to generate schema and sample records, then seed agent memory so text-to-SQL quality is better from first request.

```bash
python setup_database.py
python seed_memory.py
```

### 6. Start the API server

Launch the service using either direct Python execution or Uvicorn.

```bash
python main.py
# or
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Once running, the API is available at: http://localhost:8000

## API Endpoints

### POST /chat

Send a natural language question.

Request:

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"How many patients do we have?"}'
```

Sample response:

```json
{
  "message": "Found 1 result(s).",
  "sql_query": "SELECT COUNT(id) FROM patients",
  "columns": ["COUNT(id)"],
  "rows": [[200]],
  "row_count": 1,
  "chart": null,
  "chart_type": null,
  "error": null,
  "cached": false,
  "timestamp": "2026-04-13T17:42:08.126135"
}
```

### GET /health

Check service status.

```bash
curl http://localhost:8000/health
```

## SQL Safety Rules

Generated SQL is validated with strict controls:

- SELECT-only queries
- No destructive or administrative keywords
- No system table access
- Single-statement enforcement

## Project Layout

```text
main.py
vanna_setup.py
setup_database.py
seed_memory.py
sql_validator.py
test_queries.py
clinic.db
requirements.txt
RESULTS.md
README.md
```

## Data Model

The seeded SQLite database includes:

- patients (200 rows)
- doctors (15 rows)
- appointments (500 rows)
- treatments (350 rows)
- invoices (300 rows)

## Validation Results

- Automated benchmark score: 20/20 passed
- Full details: see RESULTS.md

## Notes

- DemoAgentMemory is in-memory and seeded at startup.
- For stable production behavior, consider persistent memory storage and schema-grounded prompt tuning.
