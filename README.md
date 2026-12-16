# observability-anomaly-detector

[English](README.md) · [Українська](README.uk.md)

Time-series numeric spike and drop detector using Z-score and Modified Z-score (MAD) over **FastAPI** (`anomaly/api.py`).

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn anomaly.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
