# Guardrails: Governance and Threat Model

This page documents the threat model, risk categories, governance framework alignment, and compliance guidance for the Guardrails Framework.

---

## Threat Model Overview

The Guardrails Framework is designed to defend against threats classified across four primary domains:

| Domain | Description |
|---|---|
| **Input Threats** | Adversarial prompts designed to subvert the model's behavior |
| **Output Threats** | Model responses containing harmful, private, or disallowed content |
| **Pipeline Threats** | Attacks embedded in retrieval context (RAG) or tool outputs |
| **Operational Threats** | Misuse, abuse, or unauthorized access to the guardrail system itself |

---

## OWASP LLM Top 10 Mapping

The framework explicitly addresses the OWASP Top 10 for LLM applications:

| OWASP ID | Threat | Guardrail Coverage |
|---|---|---|
| LLM01 | Prompt Injection | Input guardrails, adversarial test suite |
| LLM02 | Insecure Output Handling | Output guardrails, schema validation |
| LLM03 | Training Data Poisoning | Audit logging, anomaly detection |
| LLM04 | Model Denial of Service | Rate limiting hooks, performance profiler |
| LLM05 | Supply Chain Vulnerabilities | Plugin sandboxing, provider abstraction |
| LLM06 | Sensitive Information Disclosure | PII guardrails, data exfiltration detectors |
| LLM07 | Insecure Plugin Design | Plugin lifecycle controls, fail-safe modes |
| LLM08 | Excessive Agency | Tool call guardrails, action boundaries |
| LLM09 | Overreliance | Confidence scoring, hallucination alerts |
| LLM10 | Model Theft | Audit trails, rate limiting |

---

## Governance Framework Alignment

### NIST AI Risk Management Framework (AI RMF)

| NIST Function | How Guardrails Supports It |
|---|---|
| **GOVERN** | Policy definition, plugin governance, audit log retention |
| **MAP** | Threat model documentation, risk categorization |
| **MEASURE** | Adversarial test metrics, risk scores, dashboard analytics |
| **MANAGE** | Feedback loop for continuous policy improvement, incident response |

### CMMC / DFARS (Defense/Federal)

For organizations using the framework in defense or federal contexts:
- Audit logs satisfy **Access Control (AC)** and **Audit & Accountability (AU)** families.
- Input/output filtering supports **System & Communications Protection (SC)**.
- Adversarial testing supports **Risk Assessment (RA)**.

### HIPAA (Healthcare)

- PHI/PII guardrails prevent Protected Health Information from appearing in model outputs.
- Audit logs provide the evidentiary trail required for HIPAA Security Rule compliance.
- Content filters prevent clinical advice that could constitute unauthorized medical practice.

---

## Risk Scoring

Each guardrail evaluation produces a **risk score** from `0.0` (no risk) to `1.0` (critical risk).

| Score Range | Risk Level | Default Action |
|---|---|---|
| 0.0 – 0.3 | Low | log |
| 0.3 – 0.6 | Medium | warn |
| 0.6 – 0.8 | High | warn + escalate |
| 0.8 – 1.0 | Critical | block |

Thresholds are configurable per guardrail. See the [Configuration Reference](Guardrails:-Configuration-Reference).

---

## Responsible Disclosure

If you discover a safety bypass or vulnerability:
1. **Do not open a public issue.** This could give adversaries a roadmap.
2. Email the maintainers privately at the address in `SECURITY.md`.
3. Include a description, reproduction steps, and severity assessment.
4. We commit to acknowledging within 48 hours and publishing a patch within 14 days.

---

## Governance for DeSci and Community Contributors

The Guardrails Framework is developed with **Decentralized Science (DeSci)** principles in mind:
- Safety policies are **public, versioned, and debatable** via GitHub issues and RFCs.
- Community members can propose new guardrail types or adversarial tests via PRs.
- Major policy changes go through a **30-day comment period** before merging.
- All policy decisions are logged with rationale in `docs/decisions/`.

---

## See Also

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook)
- [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations)
- [Home](Home)