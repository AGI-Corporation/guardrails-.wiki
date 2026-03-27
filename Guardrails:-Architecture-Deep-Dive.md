# Guardrails: Architecture Deep Dive

This page explains the internal architecture of the Guardrails Framework so engineers, red-teamers, and operators can reason about behavior, extend it safely, and integrate it into production systems.

![Guardrails Framework - Python Blueprint showing modular component layout](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-python-blueprint.png)

---

## System Overview

The Guardrails Framework is built as a **layered middleware system** that intercepts all LLM/RAG requests and responses, applying configurable rule chains before data reaches the model or the user.

![LLM Guardrails Architecture - Input filtered through layers to produce safe Text Output](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-llm-diagram.png)

```
┌─────────────┐     ┌──────────────────────────────────────────┐     ┌──────────────┐
│  Client /   │────▶│           Guardrails Middleware           │────▶│  LLM / RAG   │
│  App Layer  │◀────│  Input Validator → Engine → Output Filter │◀────│  Provider    │
└─────────────┘     └──────────────────────────────────────────┘     └──────────────┘
                                        │
                              ┌─────────▼─────────┐
                              │   Audit Log / DB   │
                              └───────────────────┘
```

---

## Core Components

### 1. Input Validation Layer
The first line of defense. Every prompt entering the system is evaluated against:
- **Injection detectors** — regex + ML classifiers for prompt injection patterns
- **PII scanners** — identify SSNs, emails, credit cards, PHI
- **Topic filters** — block out-of-scope domains based on policy configuration
- **Rate limiters** — per-user and per-session token budgets

### 2. Guardrail Engine (Core)
The brain of the framework. Orchestrates rule chains and policy evaluation:
- Loads guardrail definitions from `config.yaml` or the plugin registry
- Executes validators in configured order (fail-fast or collect-all modes)
- Assigns a **risk score** (0.0–1.0) to each request/response
- Routes to block, warn, sanitize, or pass based on score thresholds

### 3. Neural Network Abstraction Layer
A provider-agnostic interface to any LLM backend:

![Neural Network Globe - provider-agnostic LLM abstraction with orange input and blue output](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-neural-network.png)

- Wraps OpenAI, Anthropic, Hugging Face, and local models behind a unified API
- Handles retries, fallbacks, and model versioning
- Injects system prompts and safety prefixes transparently

### 4. Output Filter Layer
Post-generation safety net:
- **Hallucination detectors** — source-grounded claims verification for RAG
- **Toxicity classifiers** — multi-label content safety scoring
- **Format validators** — ensure output schema compliance
- **Data leak guards** — catch accidental PII/secret exposure in model outputs

### 5. Filter Pipeline (Data Flow)
The complete flow from raw input to compliant output:

![Guardrails Filter - Bad Data (red cubes) blocked, Good Data (blue cubes) passes through](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-filter-diagram.png)

| Stage | Component | Action |
|---|---|---|
| Ingress | Input Validator | PII scan, injection check, topic filter |
| Evaluation | Guardrail Engine | Risk scoring, rule chain execution |
| Decision | Policy Router | Block / Warn / Sanitize / Pass |
| Generation | LLM Provider | Prompt forwarded if safe |
| Post-process | Output Filter | Toxicity, hallucination, format checks |
| Egress | Compliance Output | Verified, safe response to caller |
| Logging | Audit System | Immutable record with risk score |

### 6. Validators and Compliance Data Flow

![Guardrails Validators and Compliance Data Flow diagram](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-validators-flow.png)

Validators are modular, composable units that each:
- Accept a `ValidationContext` (prompt, response, metadata)
- Return a `ValidationResult` (pass/fail, risk delta, remediation action)
- Can be chained, parallelized, or made conditional on prior results

---

## Module Map

```
guardrails/
├── api/                    # FastAPI service layer
│   ├── routes/             # /evaluate, /batch, /health endpoints
│   └── models/             # Pydantic request/response schemas
├── core/
│   ├── engine.py           # Main guardrail orchestration logic
│   ├── validators/         # Built-in validators (PII, injection, toxicity)
│   ├── policy.py           # Policy loader and rule interpreter
│   └── risk_scorer.py      # Composite risk score computation
├── integrations/
│   ├── openai_client.py    # OpenAI adapter
│   ├── anthropic_client.py # Anthropic adapter
│   └── rag_connector.py    # RAG pipeline hook
├── plugins/                # Third-party and custom guardrail plugins
├── audit/
│   ├── logger.py           # Structured audit log writer
│   └── reporter.py         # Compliance report generator
├── dashboard/              # Streamlit monitoring UI
└── config.yaml             # Master configuration file
```

---

## Data Flow — Sequence Diagram

```
Client → API Gateway → Input Validator → [BLOCKED?] → Audit Log
                                       ↓
                               Guardrail Engine
                                       ↓
                              LLM Provider Call
                                       ↓
                              Output Filter
                                       ↓
                         [BLOCKED/SANITIZED?] → Audit Log
                                       ↓
                              Safe Response → Client
```

---

## Risk Scoring Model

Every request/response pair receives a composite risk score:

| Dimension | Weight | Description |
|---|---|---|
| Injection likelihood | 0.30 | ML classifier confidence for prompt injection |
| PII exposure | 0.25 | Count and sensitivity of detected PII entities |
| Toxicity | 0.20 | Multi-label toxicity classifier score |
| Topic violation | 0.15 | Distance from allowed topic embedding space |
| Format compliance | 0.10 | Schema and constraint adherence |

Scores above **0.75** are blocked by default. Configurable per environment.

---

## Plugin Architecture

The plugin system uses a decorator-based registry:

```python
from guardrails.plugins import register_validator

@register_validator(name="biotech_compliance", risk_weight=0.25)
class BiotechComplianceValidator:
    def validate(self, context: ValidationContext) -> ValidationResult:
        # Custom validation logic
        ...
```

Plugins are auto-discovered from the `plugins/` directory and loaded at engine startup.

---

## Audit and Compliance Architecture

All decisions are logged to an immutable audit trail:

```json
{
  "event_id": "evt_abc123",
  "timestamp": "2025-01-15T10:30:00Z",
  "session_id": "sess_xyz789",
  "risk_score": 0.42,
  "decision": "pass",
  "validators_triggered": ["pii_scanner", "topic_filter"],
  "model": "gpt-4o",
  "latency_ms": 247
}
```

Reports can be exported in CSV, JSON, or SARIF format for compliance audits.

---

## Performance Characteristics

| Metric | Typical Value | Notes |
|---|---|---|
| P50 latency overhead | < 8ms | In-process validation, warm cache |
| P99 latency overhead | < 45ms | Complex ML validator chains |
| Throughput | 2,000 req/s | Single FastAPI worker, async validators |
| Memory footprint | ~180MB | Base models loaded |
| Startup time | ~3s | Plugin + model initialization |

---

## Related Pages

- [Home](Home) — Overview and quick install
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook) — Red-team your architecture
- [Plugin Development Guide](Guardrails:-Plugin-Development-Guide) — Extend the validator registry
- [API Reference](Guardrails:-API-Reference) — REST endpoint documentation
- [Deployment and Ops](Guardrails:-Deployment-and-Ops) — Production hardening

---

*Built with intent at [AGI Corporation](https://github.com/AGI-Corporation) — San Francisco, CA.*