# observability-anomaly-detector

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/observability-anomaly-detector/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/observability-anomaly-detector/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Time-series numeric spike and drop detector using Z-score and Modified Z-score (MAD) over **FastAPI** (`anomaly/api.py`).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `2` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
anomaly/ (__init__.py, api.py, detector.py)
docker-compose.yml
pyproject.toml
requirements.txt
tests/ (test_anomaly.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn anomaly.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/detect`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
