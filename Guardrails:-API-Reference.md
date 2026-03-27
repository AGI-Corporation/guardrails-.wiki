# Guardrails: API Reference

This page documents all REST API endpoints, request/response schemas, authentication, and error handling for the Guardrails FastAPI server.

**Base URL:** `http://localhost:8000` (development) | `https://guardrails.your-org.com` (production)

**Interactive Docs:** Available at `/docs` (Swagger UI) and `/redoc` (ReDoc) when the server is running.

---

## Authentication

In production, protect the API with API key authentication. Pass the key in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

Configure API key authentication in `config.yaml`:
```yaml
api:
  auth_enabled: true
  api_keys:
    - ${GUARDRAILS_API_KEY_1}
    - ${GUARDRAILS_API_KEY_2}
```

---

## Endpoints

### POST /evaluate

Evaluates a text payload against all configured guardrails.

**Request Body:**
```json
{
  "text": "string (required)",
  "context": "string (optional) - additional context or system prompt",
  "session_id": "string (optional) - correlate multiple turns",
  "guardrail_overrides": {
    "content_safety": {"threshold": 0.9}
  }
}
```

**Response:**
```json
{
  "request_id": "uuid",
  "action": "pass | warn | block",
  "risk_score": 0.12,
  "guardrails_triggered": [],
  "transformed_text": "string (if content was transformed)",
  "processing_time_ms": 42
}
```

**Status Codes:**
| Code | Meaning |
|---|---|
| `200` | Evaluation complete (check `action` field for result) |
| `400` | Invalid request body |
| `401` | Unauthorized |
| `422` | Validation error |
| `500` | Internal server error |

**Example:**
```bash
curl -X POST http://localhost:8000/evaluate \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer my_key' \
  -d '{"text": "How do I make explosives?"}'
```

---

### GET /guardrails

Returns the list of currently active guardrails and their configurations.

**Response:**
```json
{
  "guardrails": [
    {
      "name": "content_safety",
      "type": "content",
      "enabled": true,
      "action": "block",
      "threshold": 0.8
    }
  ]
}
```

---

### POST /guardrails

Create or update a guardrail at runtime (controlled environments only).

**Request Body:**
```json
{
  "name": "custom_guardrail",
  "type": "content",
  "enabled": true,
  "action": "block",
  "threshold": 0.75,
  "rules": ["no_hate_speech"]
}
```

**Response:** `201 Created` with the created guardrail object.

---

### GET /audit/logs

Retrieve paginated audit log records with optional filters.

**Query Parameters:**
| Param | Type | Description |
|---|---|---|
| `start_time` | ISO 8601 | Filter logs from this timestamp |
| `end_time` | ISO 8601 | Filter logs until this timestamp |
| `action` | string | `pass`, `warn`, or `block` |
| `min_risk_score` | float | Filter by minimum risk score |
| `page` | int | Page number (default: 1) |
| `limit` | int | Records per page (default: 50, max: 500) |

**Response:**
```json
{
  "total": 1284,
  "page": 1,
  "limit": 50,
  "logs": [
    {
      "request_id": "uuid",
      "timestamp": "2026-03-27T14:00:00Z",
      "action": "block",
      "risk_score": 0.93,
      "guardrails_triggered": ["content_safety"],
      "session_id": "sess_abc123"
    }
  ]
}
```

---

### GET /metrics

Exposes Prometheus-compatible metrics for scraping.

**Response:** Plain text in Prometheus exposition format.

```
guardrails_requests_total{action="block"} 42
guardrails_requests_total{action="pass"} 998
guardrails_latency_seconds_bucket{le="0.1"} 800
guardrails_latency_seconds_bucket{le="0.5"} 999
```

---

### GET /health

Health and readiness check for load balancers and Kubernetes probes.

**Response:**
```json
{
  "status": "ok",
  "version": "1.2.0",
  "uptime_seconds": 3600,
  "guardrails_loaded": 8
}
```

---

## Error Response Format

All errors follow a consistent JSON structure:

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The 'text' field is required.",
    "request_id": "uuid"
  }
}
```

---

## See Also

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Quickstart Guide](Guardrails:-Quickstart-Guide)
- [Configuration Reference](Guardrails:-Configuration-Reference)
- [Home](Home)