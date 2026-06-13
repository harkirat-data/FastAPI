# FastAPI Practice & Patient Management API

Collection of FastAPI practice modules covering route parameters, Pydantic validation, computed fields, and CRUD endpoints.

## Structure

- `FirstAPI/main.py` — Introductory FastAPI endpoints
- `Project/main.py` — Patient Management API using Pydantic `BaseModel` and `computed_field` (`bmi`, `verdict`)
- `Project/patients.json` — Local JSON data store for patient records

## Run Locally

```bash
git clone https://github.com/harkirat-data/FastAPI.git
cd FastAPI
pip install -r requirements.txt
uvicorn Project.main:app --reload
```

Open Swagger UI at `http://127.0.0.1:8000/docs`.
