# Resume Analyzer 

This project parses a resume, extracts skills, fetches Google Jobs listings, and ranks role fit using TF-IDF and SentenceTransformer similarity.

## Current Status
- Folder structure has been cleaned and professionalized.
- Core modules are organized under `src/` by responsibility.
- Configuration is centralized in `config/settings.py`.
- Runtime artifacts are written to `data/outputs/`.
- Source code no longer contains hardcoded API keys.

## Project Structure

```text
src/
  api/            FastAPI backend
  ui/             Streamlit app
  processing/     Resume parsing and skill/entity extraction
  services/       Job fetch, matching, suggestions
config/           Environment/config management
data/
  inputs/         Input resumes and sample files
  outputs/        Generated outputs (.txt/.json)
uploads/          Uploaded runtime files
tests/            Test package placeholder
```

## Requirements
- Python 3.10+
- Dependencies from `requirements.txt`
- Optional: local MongoDB for FastAPI flow

## Setup
1. Create and activate a virtual environment.
2. Install dependencies.

```bash
pip install -r requirements.txt
```

3. Configure `.env` in the project root.

Required/optional keys:
- `SERPAPI_KEY` (required for jobs fetch)
- `OPENAI_API_KEY` (optional for suggestions)
- `MONGODB_URI` (optional, defaults to localhost)
- `DATABASE_NAME` (optional, defaults to `resume_analyzer`)



## Run

### Streamlit Demo (recommended)

```bash
streamlit run src/ui/web_view.py
```

### FastAPI Backend

```bash
uvicorn src.api.backend_fastapi:app --host 0.0.0.0 --port 8000
```

Main endpoints:
- `POST /upload_resume/`
- `GET /get_jobs/?title=Data%20Scientist&location=New%20York`
- `POST /match_jobs/?resume_id=<id>`



## Notes
- Resume parser currently supports PDF input.
- If `OPENAI_API_KEY` is missing, suggestions return a fallback message.
- If `SERPAPI_KEY` is missing, jobs fetch will fail with a clear error.


