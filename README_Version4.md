# Solve.Red-Inspired Real-Time News Ingestion Platform

## Features

- **Multi-source ingestion**: Async collection from NewsAPI, WHO, UN, Nature, MIT, Reddit, and more
- **Production-level NLP**: Filtering & constraint extraction via HuggingFace Transformers and OpenAI
- **MongoDB storage**: Persist and query results
- **FastAPI REST API**: Real-time access and health/status endpoints

## Setup

1. **Install dependencies:**
    ```
    pip install -r requirements.txt
    ```
2. **Set environment variables:**
    - `NEWSAPI_KEY` (for NewsAPI)
    - `REDDIT_CLIENT_ID` and `REDDIT_SECRET` (for Reddit)
    - `OPENAI_API_KEY` (for constraint extraction)
    - `MONGODB_URI` (optional, defaults to localhost)
3. **Run pipeline:**
    ```
    python pipeline.py
    ```
4. **Run API server:**
    ```
    uvicorn api:app --host 0.0.0.0 --port 8000
    ```

## Endpoints

- `GET /news?limit=50` – Latest news items (with constraints)
- `GET /status` – Health check

## Extending

- Add more fetchers in `sources.py`
- Swap or improve NLP in `nlp.py`
- Customize DB logic in `db.py`
- Add more API endpoints as needed

## Notes

- OpenAI and HuggingFace models may require significant resources.
- For production, consider robust error logging, monitoring, and scaling strategies.