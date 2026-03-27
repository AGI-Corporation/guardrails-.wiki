# Guardrails: Deployment and Ops

This page covers production deployment topologies, infrastructure configuration, scaling, hardening, and operational best practices for the Guardrails Framework.

---

## Deployment Modes

| Mode | Best For | Notes |
|---|---|---|
| **Local / Dev** | Development and testing | Single process, SQLite audit log |
| **Docker** | Small teams, staging | Isolated, portable, easy to ship |
| **Kubernetes** | Production at scale | HA, autoscaling, sidecar pattern |
| **AWS Lambda** | Lightweight / serverless | Low ops overhead, pay-per-use |
| **Sidecar** | Next to existing LLM services | Low latency, shared pod networking |

---

## Docker

### Build the Image

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000 8501

CMD ["uvicorn", "api_server:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
docker build -t guardrails:latest .
docker run -p 8000:8000 --env-file .env guardrails:latest
```

### Docker Compose (API + Dashboard)

```yaml
version: "3.9"
services:
  guardrails-api:
    image: guardrails:latest
    ports: ["8000:8000"]
    env_file: .env
    volumes:
      - ./config.yaml:/app/config.yaml
      - audit_data:/app/audit_logs

  guardrails-dashboard:
    image: guardrails:latest
    command: streamlit run dashboard.py --server.port 8501
    ports: ["8501:8501"]
    env_file: .env

volumes:
  audit_data:
```

---

## Kubernetes

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guardrails-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guardrails-api
  template:
    metadata:
      labels:
        app: guardrails-api
    spec:
      containers:
        - name: guardrails-api
          image: guardrails:latest
          ports:
            - containerPort: 8000
          envFrom:
            - secretRef:
                name: guardrails-secrets
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "500m"
```

### Sidecar Pattern

Deploy the guardrails API as a sidecar container in the same pod as your main LLM service:

```yaml
containers:
  - name: llm-service
    image: my-llm-service:latest
  - name: guardrails-sidecar
    image: guardrails:latest
    ports:
      - containerPort: 8000
```

The LLM service calls `localhost:8000/evaluate` before processing user inputs or returning outputs.

---

## Scaling Considerations

- **Stateless API:** The guardrail API is designed to be stateless. Scale horizontally freely.
- **Audit Log Storage:** Use a centralized DB (PostgreSQL, RDS) or object storage (S3) in production instead of local files.
- **Caching:** Cache guardrail results for identical inputs using Redis to reduce redundant processing.
- **Async Processing:** For batch jobs, use an async queue (SQS, Celery) to evaluate large volumes without blocking.

---

## Security Hardening Checklist

- [ ] Enable TLS for all API traffic (HTTPS only in production).
- [ ] Add authentication to the API (API keys, JWT, or OAuth2).
- [ ] Rate limit all API endpoints (e.g., via NGINX or API Gateway).
- [ ] Rotate all secrets (API keys) regularly and store them in a secrets manager (AWS Secrets Manager, HashiCorp Vault).
- [ ] Restrict network access to the audit log database.
- [ ] Enable structured logging and forward logs to your SIEM.
- [ ] Set `plugin_failure_mode: fail_closed` in high-risk environments.

---

## Backup and Recovery

- **Audit Logs:** Back up the audit log DB daily. Audit logs are immutable evidence and must be retained per your compliance policy.
- **Config Files:** Version control all `config.yaml` files. Never store secrets in YAML — use environment variables or secrets managers.
- **Plugin Registry:** Keep `plugins/` directory under version control and tag releases.

---

## Monitoring

| Signal | Tool | Notes |
|---|---|---|
| Latency / Throughput | Prometheus + Grafana | Scrape `/metrics` endpoint |
| Incidents | Streamlit Dashboard | Real-time view for safety teams |
| Error Rates | PagerDuty / OpsGenie | Alert on guardrail failure spikes |
| Audit Logs | Splunk / Datadog | Forward via log shipper |

---

## See Also

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Configuration Reference](Guardrails:-Configuration-Reference)
- [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations)
- [Home](Home)