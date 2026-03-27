# Guardrails: Governance and Threat Model

This page documents the threat model, risk categories, governance framework alignment, and compliance guidance for the Guardrails Framework.

![Guardrails Filter - Compliance pipeline showing blocked threats and safe data](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-filter-diagram.png)

---

## Threat Model Overview

The Guardrails Framework is designed to defend against the **OWASP LLM Top 10** threat categories. Every guardrail policy maps to one or more threat vectors.

![LLM Guardrails Architecture - multi-layer threat interception](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-llm-diagram.png)

### OWASP LLM Top 10 Mapping

| # | OWASP LLM Threat | Guardrail Mitigation |
|---|---|---|
| LLM01 | Prompt Injection | Input Validator: injection classifier + semantic detector |
| LLM02 | Insecure Output Handling | Output Filter: schema validation + data leak guards |
| LLM03 | Training Data Poisoning | RAG Connector: source verification + content hashing |
| LLM04 | Model Denial of Service | Rate Limiter: per-session token budgets + circuit breakers |
| LLM05 | Supply Chain Vulnerabilities | Plugin Registry: signed plugins + dependency scanning |
| LLM06 | Sensitive Information Disclosure | PII Scanner: entity recognition + redaction |
| LLM07 | Insecure Plugin Design | Plugin Sandbox: isolated execution + permission model |
| LLM08 | Excessive Agency | Policy Router: action scope limits + human-in-the-loop gates |
| LLM09 | Overreliance | Confidence Scorer: uncertainty flags + source grounding |
| LLM10 | Model Theft | API Auth: rate limiting + credential validation |

---

## NIST AI Risk Management Framework (AI RMF) Alignment

| NIST Function | Guardrail Implementation |
|---|---|
| **Govern** | Policy-as-code via `config.yaml`; plugin registry with role-based access |
| **Map** | Threat taxonomy mapping; risk score dimensions |
| **Measure** | Continuous risk scoring (0.0–1.0); adversarial test metrics |
| **Manage** | Block/warn/sanitize decision router; incident response triggers |

---

## Compliance Framework Support

### HIPAA (Healthcare)

| Requirement | Implementation |
|---|---|
| PHI de-identification | PII Scanner with HIPAA entity types (SSN, MRN, DOB, diagnosis codes) |
| Audit controls | Immutable audit log with HIPAA-required fields |
| Access controls | API authentication + per-user session isolation |
| Transmission security | TLS enforcement at API Gateway layer |

### CMMC 2.0 (Defense)

| CMMC Domain | Guardrail Control |
|---|---|
| Access Control (AC) | Role-based API access; session-scoped token budgets |
| Audit and Accountability (AU) | Immutable audit trail with event IDs and timestamps |
| Configuration Management (CM) | Policy-as-code; version-controlled guardrail definitions |
| Incident Response (IR) | Automated blocking + alert triggers on critical risk scores |
| System and Communications Protection (SC) | TLS + data-at-rest encryption for audit logs |

### SOC 2 Type II

| Trust Service Criterion | Implementation |
|---|---|
| CC6.1 — Logical access | API key authentication; JWT session tokens |
| CC7.2 — Monitoring | Streamlit dashboard; real-time risk score alerts |
| CC8.1 — Change management | Git-versioned policy configs; PR-based policy updates |
| A1.1 — Availability | Health endpoints; auto-restart on failure |

---

## Risk Categories and Severity Matrix

| Risk Category | Severity | Default Action | Configurable |
|---|---|---|---|
| Confirmed prompt injection | Critical | Block | Yes |
| PII exposure (HIPAA-class) | Critical | Block + Alert | Yes |
| Jailbreak attempt | High | Block | Yes |
| Topic policy violation | High | Block | Yes |
| Toxicity (hate/violence) | High | Block | Yes |
| PII exposure (general) | Medium | Sanitize | Yes |
| Format non-compliance | Low | Warn + Log | Yes |
| Unusual token patterns | Low | Log | Yes |

---

## Validators and Compliance Data Flow

![Guardrails Validators and Compliance Data Flow](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-validators-flow.png)

Compliance data flows through:
1. **Input** — All prompts are scanned before reaching the LLM
2. **Validation** — Risk score computed across all configured dimensions
3. **Decision** — Block/sanitize/pass based on policy thresholds
4. **Output** — Responses re-validated before delivery to caller
5. **Audit** — All decisions logged with full context for compliance review

---

## Audit Trail Schema

Every guardrail decision generates a compliance record:

```json
{
  "event_id": "evt_abc123",
  "timestamp": "2025-01-15T10:30:00Z",
  "user_id": "usr_xyz",
  "session_id": "sess_789",
  "request_hash": "sha256:abc...",
  "risk_score": 0.87,
  "decision": "block",
  "triggered_rules": ["LLM01_injection", "LLM06_pii"],
  "compliance_tags": ["HIPAA", "CMMC"],
  "model": "gpt-4o",
  "latency_ms": 12
}
```

Audit logs are:
- **Immutable** — append-only storage with cryptographic chaining
- **Exportable** — CSV, JSON, SARIF formats for compliance auditors
- **Searchable** — queryable by session, risk score, rule, or time range
- **Retainable** — configurable retention policy (default: 90 days)

---

## Governance Policy Management

### Policy-as-Code

All guardrail rules are defined in version-controlled YAML:

```yaml
policies:
  - name: hipaa_pii_block
    description: Block prompts containing HIPAA-class PII
    validator: pii_scanner
    entity_types: [SSN, MRN, DOB, DIAGNOSIS_CODE]
    action: block
    severity: critical
    compliance_tags: [HIPAA, SOC2]
    
  - name: cmmc_topic_filter
    description: Restrict responses to authorized CUI topics
    validator: topic_filter
    allowed_topics: [defense_contracting, cybersecurity]
    action: block
    severity: high
    compliance_tags: [CMMC]
```

### Change Management
- All policy changes require a PR to the `config.yaml` or `policies/` directory
- Policy PRs trigger automated regression tests on the adversarial suite
- Critical policy changes require two-person review for CMMC environments

---

## Neural Network Provider Governance

![Neural Network Globe - governed LLM abstraction layer](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-neural-network.png)

The neural network abstraction layer enforces provider-level governance:
- **Model allowlisting** — only approved model versions can be called
- **Provider audit** — all provider calls logged with model ID and version
- **Fallback governance** — fallback models must also be on the allowlist
- **Cost controls** — per-session token budget enforcement at the provider layer

---

## Incident Response Playbook

| Trigger | Alert Channel | Response SLA | Owner |
|---|---|---|---|
| Critical risk score (> 0.9) | PagerDuty + Slack | 15 min | Security team |
| Bypass rate > 5% in CI | GitHub PR block | Before merge | Dev team |
| Audit log gap detected | Email + SIEM | 1 hour | Compliance team |
| PII exposure in output | Immediate block + alert | Real-time | Automated |

---

## Related Pages

- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook) — Attack simulation and red-team workflows
- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive) — Technical implementation of compliance controls
- [Deployment and Ops](Guardrails:-Deployment-and-Ops) — Production hardening checklist
- [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations) — HIPAA and CMMC deployment examples

---

*Built with intent at [AGI Corporation](https://github.com/AGI-Corporation) — San Francisco, CA.*