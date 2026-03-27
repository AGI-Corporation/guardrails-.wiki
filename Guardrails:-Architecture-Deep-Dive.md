# Guardrails: Architecture Deep Dive

This page explains the internal architecture of the Guardrails Framework so engineers, red-teamers, and operators can reason about behavior, extend it safely, and integrate it into production systems.

---

## High-Level Overview

The Guardrails Framework is a runtime safety layer that wraps LLM and RAG calls with configurable guardrails, audit logging, and observability. It exposes a FastAPI service and a Streamlit dashboard on top of a core Python library so you can use it both as a library and as a network service.

At a high level:

- Clients send evaluation requests (Python SDK, REST API, agent frameworks, RAG pipelines).
- The Guardrail Engine runs configured input guardrails, orchestrates LLM/RAG calls, then runs output guardrails.
- The Audit Logger records each decision with rich context, while the Performance Profiler records latency and throughput.
- The Streamlit Dashboard visualizes incidents, pass/fail rates, and performance in near real time.

---

## Component Diagram

```text
+-------------------------------------------------------+
|                        Clients                        |
|  (SDK, REST, agents, RAG pipelines, batch jobs)       |
+---------------------------+---------------------------+
                            |
                    HTTP / Python API
                            |
+---------------------------v---------------------------+
|                  FastAPI REST API                     |
|                   (api_server.py)                     |
+---------------------------+---------------------------+
                            |
                    Internal Python Calls
                            |
+---------------------------v---------------------------+
|                  Guardrail Engine                     |
|              (guardrail_framework.py)                 |
|  * Guardrail config and evaluation pipeline           |
|  * Input/output guardrail orchestration               |
|  * Integration with LLM Wrapper and RAG Guardrails    |
+---------------+---------------------------+-----------+
                |                           |
      +---------v---------+     +----------v-----------+
      |    LLM Wrapper    |     |    RAG Guardrails     |
      |  (llm_wrapper.py) |     |  (rag_guardrails.py)  |
      |  Provider adapters|     | Source/Context checks |
      +---------+---------+     +----------+-----------+
                |                           |
       +--------v----------+   +-----------v----------+
       |   Audit Logger    |   | Performance Profiler  |
       | (audit_logger.py) |   | (performance_*.py)    |
       +--------+----------+   +-----------+----------+
                |                           |
          +-----v-----------+     +---------v----------+
          |  Plugin System  |     |   Feedback Loop    |
          |(plugin_system.py|     | (feedback_loop.py) |
          +-----------------+     +--------------------+
```

---

## Guardrail Engine

**File:** `guardrail_framework.py`

The Guardrail Engine is the core orchestrator. It:

- Loads guardrail configurations from code, YAML, or other config sources.
- Normalizes requests into an internal representation (messages, metadata, context).
- Applies **input guardrails** before any LLM or RAG calls (tripwires can block early).
- Invokes the LLM Wrapper and/or RAG Guardrails depending on the request type.
- Applies **output guardrails** on the model's response and any tool or RAG results.
- Produces a structured evaluation result with status (`pass`/`warn`/`block`), applied guardrails, and risk scores.

### Guardrail Types

| Type | Description |
|---|---|
| **Content** | Toxicity, self-harm, hate speech, violence, NSFW |
| **Topic** | Blocked topics: competitors, internal code names, regulated subjects |
| **Format / Schema** | JSON schema enforcement, type constraints, tool call validation |
| **RAG-specific** | Citation requirements, source whitelisting, retrieval consistency |
| **Tool** | Checks on tool arguments and outputs to prevent abuse or leakage |
| **Custom** | Organization-specific checks registered via the Plugin System |

### Guardrail Action Modes

| Mode | Behavior |
|---|---|
| `block` | Reject unsafe interactions and return a safe fallback |
| `warn` | Allow but emit high-priority logs and alerts |
| `log` | Record only — useful for experimentation and shadow evaluation |

The engine supports both **blocking** and **parallel** execution patterns, mirroring modern agent guardrail systems.

---

## Evaluation Pipeline — Data Flow

```text
Client Request
      |
      v
[ Input Guardrails ]  <-- content, topic, format, injection checks
      |
      | (pass)
      v
[ LLM Wrapper / RAG Guardrails ]  <-- provider call, retrieval, context validation
      |
      v
[ Output Guardrails ]  <-- response safety, schema, citation enforcement
      |
      v
[ Audit Logger + Performance Profiler ]  <-- record decision, risk score, latency
      |
      v
Structured Evaluation Result  -->  Client
                               -->  Dashboard
                               -->  SIEM / Observability
```

---

## LLM Wrapper

**File:** `llm_wrapper.py`

The LLM Wrapper abstracts concrete providers (OpenAI, Anthropic, local models, etc.) behind a uniform interface so guardrails remain provider-agnostic.

**Responsibilities:**

- Handle authentication, timeouts, retries, and backoff policies.
- Normalize requests (messages, tools, system prompts) and responses across providers.
- Attach telemetry and correlation IDs for audit logging and metrics.
- Support synchronous and streaming interaction modes.
- Allow injection of lightweight pre-hooks and post-hooks around the model call.

---

## RAG Guardrails

**File:** `rag_guardrails.py`

RAG Guardrails implement safety checks specific to Retrieval-Augmented Generation pipelines, where retrieved context can be malicious, irrelevant, or misleading.

**Checks include:**

- Source whitelisting / blacklisting for indexes, tenants, or collections.
- Context validation: length, document diversity, domain constraints, freshness.
- Citation enforcement: requiring answers to reference allowed and verified sources.
- Detection of retrieval anomalies (e.g., adversarial or off-domain documents injected into results).
- Optional second-pass validation on combined context + prompt before hitting the LLM.

**Execution phases:**

| Phase | Action |
|---|---|
| Pre-LLM | Validate and filter retrieved context |
| In-process | Adjust retrieval parameters or strip suspicious passages |
| Post-LLM | Verify answer aligns with cited sources; catch hallucinated sensitive content |

---

## Audit Logger

**File:** `audit_logger.py`

The Audit Logger produces a durable, queryable record for each evaluated interaction.

**Logged fields:**

| Field Group | Details |
|---|---|
| Request metadata | Timestamps, request IDs, calling service, environment |
| Guardrail context | Which guardrails ran, individual results, aggregate disposition |
| LLM context | Model name, provider, token counts, latency, errors |
| Decision | pass/warn/block, risk score, action taken, redactions or transformations |

**Audit logs support:**

- Regulatory frameworks and AI governance programs (e.g., NIST AI RMF-style risk tracking).
- Internal safety reviews, incident response, and forensic analysis.
- Data feeds into BI tools, SIEM systems, and the Streamlit Dashboard.

Storage backends (files, relational DBs, object storage) can be selected based on scale and compliance requirements.

---

## Performance Profiler

**File:** `performance_profiler.py`

The Performance Profiler captures runtime metrics to help you understand and manage latency and cost overhead introduced by guardrails.

**Metrics captured:**

| Metric | Description |
|---|---|
| End-to-end latency | Total per-request time |
| Stage latency | Per-guardrail stage, LLM call, RAG stage |
| Throughput | Requests/sec per endpoint and per model |
| Error rates | Timeouts and exceptions broken down by cause |
| Guardrail overhead | Delta vs. an unguarded baseline call |

Metrics are:
- Visualized in the Streamlit Dashboard.
- Exposed via `/metrics` for Prometheus, Datadog, or any compatible scraper.

---

## Plugin System

**File:** `plugin_system.py`

The Plugin System lets you extend Guardrails with domain-specific or organization-specific logic without modifying the core engine.

**Capabilities:**

- Register new guardrail types via a lightweight base class and registry.
- Hook into evaluation phases: `pre-input`, `pre-LLM`, `post-LLM`, `post-output`.
- Access the full evaluation context (prompt, metadata, intermediate outputs).
- Emit custom metrics or route events to external systems (incident management, governance repos, Slack).

**Plugin lifecycle:**

```text
Register --> Init --> [pre-input hook] --> [pre-LLM hook]
                 --> [post-LLM hook] --> [post-output hook] --> Shutdown
```

Plugins are designed to **fail gracefully** so a misbehaving plugin cannot destabilize the core service.

---

## Feedback Loop

**File:** `feedback_loop.py`

The Feedback Loop closes the gap between observed guardrail behavior and future policy configuration.

**Capabilities:**

- Accept human labels or overrides on specific incidents from safety reviewers.
- Aggregate false-positive/false-negative statistics per guardrail over time.
- Surface configuration change suggestions and new test case candidates based on recurring patterns.
- Feed insights into governance or ADR workflows to keep architectural intent aligned across repos.

This is especially valuable for **collaborative, DeSci-style safety work** where community members and researchers iterate on guardrails together.

---

## FastAPI REST API

**File:** `api_server.py`

The REST API exposes the engine as a production-grade network service.

**Key endpoints:**

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/evaluate` | Evaluate an input payload against configured guardrails |
| `GET` | `/guardrails` | List active guardrails and their configuration |
| `POST` | `/guardrails` | Create or update guardrails (controlled environments only) |
| `GET` | `/audit/logs` | Query audit records with filters |
| `GET` | `/metrics` | Expose metrics for scraping |
| `GET` | `/health` | Health and readiness checks |

**Start the server:**

```bash
uvicorn api_server:app --reload --port 8000
# Interactive API docs:
# http://localhost:8000/docs
```

---

## Streamlit Dashboard

**File:** `dashboard.py`

The Streamlit dashboard is the primary observability and operations UI for safety, security, and product teams.

**Views:**

| View | Description |
|---|---|
| Overview | Incident rate, pass/warn/block distribution, trend lines |
| Guardrails | Per-guardrail activity, failure reasons, tuning hints |
| Latency | Distributions and tail behavior by endpoint and model |
| Adversarial Testing | View and compare adversarial suite runs over time |
| Audit Explorer | Filterable view of recent evaluations for manual review |

**Start the dashboard:**

```bash
streamlit run dashboard.py
```

This shared interface gives safety engineers, red teams, and governance stakeholders a common **source of safety truth** across the organization.

---

## Configuration Reference

Example `config.yaml`:

```yaml
guardrails:
  content_safety:
    enabled: true
    action: block
    threshold: 0.8

  topic_restrictions:
    enabled: true
    blocked_topics: ["competitor", "internal"]

llm:
  provider: openai
  model: gpt-4
  api_key: ${OPENAI_API_KEY}

audit:
  enabled: true
  retention_days: 90
```

**Environment variables:**

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API key |
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `GUARDRAILS_LOG_LEVEL` | Logging verbosity (`INFO`, `DEBUG`, etc.) |
| `GUARDRAILS_AUDIT_PATH` | Path for audit log storage |
| `GUARDRAILS_DB_URL` | Database connection string |

---

## Repository Structure

```text
guardrails-/
├── guardrail_framework.py    # Core guardrail engine and definitions
├── audit_logger.py           # Immutable audit logging with risk scoring
├── api_server.py             # FastAPI REST API server
├── content_transformer.py    # Content transformation and sanitization
├── adversarial_tester.py     # Automated adversarial testing suite
├── llm_wrapper.py            # LLM provider abstraction layer
├── rag_guardrails.py         # RAG-specific guardrail implementations
├── plugin_system.py          # Plugin architecture for extensibility
├── feedback_loop.py          # Continuous improvement feedback system
├── performance_profiler.py   # Performance monitoring and profiling
├── quickstart.py             # Quick start demo and examples
├── requirements.txt          # Python dependencies
└── README.md
```

---

## See Also

- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook)
- [Configuration Reference](Guardrails:-Configuration-Reference)
- [Plugin Development Guide](Guardrails:-Plugin-Development-Guide)
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model)
- [Home](Home)