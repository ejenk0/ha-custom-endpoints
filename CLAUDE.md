# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Flask-based Python microservice providing custom REST API endpoints for home automation utilities (Brisbane bin day lookup, thermal receipt printing, email monitoring).

## Commands

**Run locally:**
```bash
pip install -r requirements.txt
python main.py
```

**Build Docker image:**
```bash
docker build -t ha-custom-endpoints:latest .
```

**Lint (ruff is available in the environment):**
```bash
ruff check .
ruff format .
```

No automated test suite exists — test endpoints manually with HTTP requests.

## Architecture

**`main.py`** — Flask app entry point with all route handlers. Spawns a background `mail_listener` thread on startup.

**`bcc_api.py`** — Wrapper for the Brisbane City Council waste collection API. Uses Pydantic models for response validation.

**`mail_listener.py`** — Runs in a daemon thread; connects via IMAP, watches for new emails, and POSTs them to `EMAIL_PROCESSING_API_URL`.

**`todo_receipts/todo_receipt.py`** — Renders a Jinja2/HTML template → PNG (via `imgkit`/`wkhtmltopdf`) → sends ESC/POS commands to a network thermal printer over a raw TCP socket.

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `IMAP_HOST` | `127.0.0.1` | IMAP server host |
| `IMAP_PORT` | `1143` | IMAP server port |
| `IMAP_USER` | — | IMAP login username |
| `IMAP_PASSWORD` | — | IMAP login password |
| `EMAIL_PROCESSING_API_URL` | — | Endpoint to POST received emails |
| `PRINTER_IP` | — | Network thermal printer IP |
| `PRINTER_PORT` | — | Network thermal printer port (typically 9100) |

## Key Design Decisions

- The `/print-todo` and `/print-command` endpoints return **202 Accepted** immediately; printing happens asynchronously in a thread.
- `imgkit` requires `wkhtmltopdf` to be installed on the host (included in the Dockerfile via `apt-get`).
- All datetime logic uses the **Australia/Brisbane** timezone (no DST).
- The CI pipeline (`.github/workflows/docker-image.yml`) builds and pushes to Docker Hub on every push/PR to `main`.
