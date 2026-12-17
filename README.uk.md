# observability-anomaly-detector

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/observability-anomaly-detector/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/observability-anomaly-detector/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Детектор числових сплесків і просідань у часових рядах за допомогою Z-score та Modified Z-score (MAD) на **FastAPI** (`anomaly/api.py`).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `2` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
anomaly/ (__init__.py, api.py, detector.py)
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_anomaly.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn anomaly.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/detect`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
