# WhatsApp-like Webhook Service

A simple FastAPI backend that provides webhook endpoints for receiving and querying messages, built for academic purposes.

**Created using Google Antigravity**

## Overview

This project implements a basic webhook service with endpoints for receiving WhatsApp-like messages, querying stored messages, viewing statistics, and monitoring service health.

## Available API Routes

### Webhook
- **POST /webhook** - Accepts incoming webhook messages
  - Reads `X-Signature` header (not validated)
  - Stores message data in SQLite
  - Returns `{"status": "ok"}`

### Messages
- **GET /messages** - Retrieves stored messages
  - Query parameters:
    - `limit` (default: 100) - Number of messages to return
    - `offset` (default: 0) - Pagination offset
    - `from` - Filter by sender (partial match)
    - `since` - Filter by timestamp
    - `q` - Search in message content

### Statistics
- **GET /stats** - Returns basic message statistics
  - Total message count
  - Unique sender count
  - First and last message timestamps

### Health Checks
- **GET /health/live** - Liveness probe (always returns 200)
- **GET /health/ready** - Readiness probe
  - Returns 200 if:
    - Database is reachable and schema is applied
    - `WEBHOOK_SECRET` environment variable is set
  - Returns 503 otherwise

### Metrics
- **GET /metrics** - Returns Prometheus-style metrics in plain text
  - Basic counter-style metrics for monitoring

## Setup

### Prerequisites
- Python 3.8+
- pip

### Installation

```bash
pip install -r requirements.txt
```

### Environment Variables

Set the `WEBHOOK_SECRET` environment variable before running:

**Windows (PowerShell):**
```powershell
$env:WEBHOOK_SECRET="your-secret-key"
```

**Linux/Mac:**
```bash
export WEBHOOK_SECRET="your-secret-key"
```

### Running the Service

**Option 1: Direct Python**
```bash
python app/main.py
```

**Option 2: Uvicorn command**
```bash
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`

## API Documentation

FastAPI provides interactive documentation:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Example Usage

**Send a webhook message:**
```bash
curl -X POST http://localhost:8000/webhook \
  -H "Content-Type: application/json" \
  -H "X-Signature: abc123" \
  -d '{"id": "msg-001", "from": "+1234567890", "to": "+0987654321", "text": "Hello World"}'
```

**Retrieve messages:**
```bash
curl "http://localhost:8000/messages?limit=10&offset=0"
```

**Get statistics:**
```bash
curl http://localhost:8000/stats
```

**Check metrics:**
```bash
curl http://localhost:8000/metrics
```

## Database

Uses SQLite (via Python's `sqlite3` module). The database file `webhook_data.db` is created automatically on first run.

## Project Structure

```
.
├── app/
│   └── main.py          # FastAPI application
├── requirements.txt     # Python dependencies
└── README.md           # This file
```
