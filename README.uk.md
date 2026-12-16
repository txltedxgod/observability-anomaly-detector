# observability-anomaly-detector

[English](README.md) · [Українська](README.uk.md)

Детектор числових сплесків і просідань у часових рядах за допомогою Z-score та Modified Z-score (MAD) на **FastAPI** (`anomaly/api.py`).

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn anomaly.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
