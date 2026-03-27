# Guardrails: Deployment and Ops

This page covers production deployment topologies, infrastructure configuration, scaling, hardening, and operational best practices for the Guardrails Framework.

![Guardrails Python Blueprint - production deployment architecture](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-python-blueprint.png)

---

## Deployment Options

### Option 1: Docker (Recommended for Most Deployments)

```bash
# Pull and run
docker pull agicorporation/guardrails:latest

docker run -d \
  --name guardrails \
  -p 8000:8000 \
  -v $(pwd)/config.yaml:/app/config.yaml \
  -v $(pwd)/audit_logs:/app/audit_logs \
  -e GUARDRAILS_ENV=production \
  -e OPENAI_API_KEY=$OPENAI_API_KEY \
  agicorporation/guardrails:latest
```

### Dockerfile (Self-Hosted Build)

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN adduser --disabled-password --gecos '' guardrails
USER guardrails

EXPOSE 8000
HEALTHCHECK CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "guardrails.api.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

---

## Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guardrails
  namespace: ai-safety
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guardrails
  template:
    metadata:
      labels:
        app: guardrails
    spec:
      containers:
      - name: guardrails
        image: agicorporation/guardrails:latest
        ports:
        - containerPort: 8000
        env:
        - name: GUARDRAILS_ENV
          value: "production"
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: llm-secrets
              key: openai-api-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: guardrails-service
  namespace: ai-safety
spec:
  selector:
    app: guardrails
  ports:
  - port: 80
    targetPort: 8000
  type: ClusterIP
```

---

## Infrastructure Reference Architecture

![Guardrails LLM Architecture - production infrastructure flow](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-llm-diagram.png)

```
[Client] → [Load Balancer] → [Guardrails API (3x replicas)]
                                        │
                    ┌──────────────────┴──────────────────┐
                    │                                 │
            [LLM Provider API]              [Audit Log DB (PostgreSQL)]
            (OpenAI/Anthropic)              [Redis Cache]
                                            [Streamlit Dashboard]
```

---

## Environment Variables Reference

| Variable | Required | Default | Description |
|---|---|---|---|
| `GUARDRAILS_ENV` | Yes | `development` | Environment: `development`, `staging`, `production` |
| `GUARDRAILS_CONFIG` | No | `config.yaml` | Path to guardrail configuration file |
| `OPENAI_API_KEY` | If using OpenAI | — | OpenAI API key |
| `ANTHROPIC_API_KEY` | If using Anthropic | — | Anthropic API key |
| `DATABASE_URL` | No | SQLite | Audit log database connection string |
| `REDIS_URL` | No | None | Redis URL for caching and rate limiting |
| `LOG_LEVEL` | No | `INFO` | Log verbosity: `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `FAIL_OPEN` | No | `false` | `true` to pass requests on validator error (not for prod) |
| `MAX_WORKERS` | No | `4` | Uvicorn worker count |

---

## Scaling Guidelines

| Throughput Target | Recommended Config |
|---|---|
| < 100 req/s | Single container, 2 workers |
| 100–500 req/s | 2–3 containers, 4 workers each |
| 500–2,000 req/s | 5+ containers, horizontal autoscaling |
| > 2,000 req/s | Dedicated validator worker pools + async queue |

**Performance tuning tips:**
- Enable Redis caching for session-level rate limiting
- Use `fail-fast` validator mode to reduce P99 latency
- Offload heavy ML validators (semantic similarity) to async workers
- Use read replicas for audit log queries (keep writes on primary)

---

## Production Hardening Checklist

### Security
- [ ] TLS enforced at load balancer (minimum TLS 1.2)
- [ ] API key authentication enabled and secrets stored in vault
- [ ] `FAIL_OPEN=false` in production
- [ ] Network policies: guardrails service only accessible to authorized callers
- [ ] Plugin signatures verified at startup
- [ ] Audit log storage encrypted at rest

### Reliability
- [ ] Liveness and readiness probes configured
- [ ] Minimum 2 replicas (3+ for critical compliance environments)
- [ ] Graceful shutdown configured (`SIGTERM` handling)
- [ ] Circuit breaker configured for LLM provider calls
- [ ] Audit log write failures alerting (never silently drop audit records)

### Observability
- [ ] Structured JSON logging enabled
- [ ] Prometheus metrics endpoint exposed at `/metrics`
- [ ] Streamlit dashboard accessible to ops team
- [ ] Alerts configured for: bypass rate spike, P99 latency breach, audit log gap

### Compliance
- [ ] Audit log retention policy set (90 days minimum, 365 for CMMC)
- [ ] HIPAA-class PII never written to application logs
- [ ] Log access controls: audit logs readable by compliance team only
- [ ] Policy change workflow documented and enforced via PRs

---

## Monitoring and Alerting

![Neural Network Globe - monitored LLM provider with guardrail telemetry](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-neural-network.png)

### Prometheus Metrics

| Metric | Type | Description |
|---|---|---|
| `guardrails_requests_total` | Counter | Total requests evaluated |
| `guardrails_decisions_total` | Counter | Decisions by type (block/warn/pass) |
| `guardrails_risk_score` | Histogram | Distribution of risk scores |
| `guardrails_validator_latency` | Histogram | Per-validator latency |
| `guardrails_bypass_rate` | Gauge | Rolling bypass rate |
| `guardrails_audit_log_lag` | Gauge | Audit write lag in seconds |

### Recommended Alerts

```yaml
# Prometheus alerting rules
groups:
  - name: guardrails
    rules:
      - alert: HighBypassRate
        expr: guardrails_bypass_rate > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Guardrails bypass rate exceeds 5%"

      - alert: AuditLogLag
        expr: guardrails_audit_log_lag > 30
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Audit log write lag exceeds 30 seconds"
```

---

## Serverless / Cloud Functions Deployment

For low-volume or event-driven workloads:

```python
# AWS Lambda handler
from guardrails import GuardrailEngine

_engine = None

def handler(event, context):
    global _engine
    if _engine is None:
        _engine = GuardrailEngine.from_config("config.yaml")
    
    result = _engine.evaluate_sync(event["prompt"])
    return {
        "statusCode": 200 if result.decision == "pass" else 403,
        "body": result.to_json()
    }
```

**Note:** Cold start adds ~3s latency on first invocation. Use provisioned concurrency for latency-sensitive workloads.

---

## Related Pages

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive) — Component-level architecture
- [Configuration Reference](Guardrails:-Configuration-Reference) — Full config.yaml schema
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model) — Production compliance requirements
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook) — Pre-launch security validation

---

*Built with intent at [AGI Corporation](https://github.com/AGI-Corporation) — San Francisco, CA.*