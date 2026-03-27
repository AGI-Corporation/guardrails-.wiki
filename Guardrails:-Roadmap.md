# Guardrails: Roadmap

This page documents the near-term milestones, medium-term vision, long-term research directions, and how external contributors can shape the direction of the Guardrails Framework.

**Last updated:** March 2026

---

## Guiding Principles

Every item on this roadmap is evaluated against three questions:

1. **Does it make AI systems safer?** If a feature doesn't meaningfully reduce risk or improve detectability of unsafe behavior, it won't be prioritized.
2. **Does it lower the cost of doing AI safety work?** Speed and developer experience matter. Guardrails should be easy to adopt, extend, and maintain.
3. **Does it serve the broader community?** We build in the open. DeSci collaborators, red teamers, and compliance teams are first-class users.

---

## Status Legend

| Status | Meaning |
|---|---|
| Done | Shipped and available |
| In Progress | Actively being built |
| Planned | Scoped and prioritized |
| Exploring | Under research/discussion |
| Community Proposed | Suggested by community, needs champions |

---

## Near-Term (Q2 2026)

| Feature | Status | Notes |
|---|---|---|
| Core Guardrail Engine (content, topic, format, RAG) | Done | Shipped in v1.0 |
| FastAPI REST API | Done | `/evaluate`, `/guardrails`, `/audit/logs`, `/metrics`, `/health` |
| Streamlit Dashboard | Done | Incident rates, latency, adversarial test views |
| Adversarial Test Suite (jailbreak, injection, encoding bypass) | Done | YAML-driven suites with CI/CD hooks |
| Plugin System | Done | Lifecycle hooks, registry, fail-safe modes |
| Audit Logger with risk scoring | Done | Configurable retention, SIEM export |
| OWASP LLM Top 10 documentation | Done | See Governance and Threat Model |
| Docker + Docker Compose support | Done | Dockerfile and compose file shipped |
| Kubernetes manifests | Planned | Q2 2026 |
| OpenTelemetry tracing integration | Planned | Q2 2026 |
| Plugin marketplace / community registry | Planned | Q2 2026 |
| Streaming response guardrails | In Progress | Evaluate partial outputs token-by-token |

---

## Medium-Term (Q3–Q4 2026)

| Feature | Status | Notes |
|---|---|---|
| Multi-agent safety support | Planned | Guardrails on agent-to-agent calls and shared memory |
| Formal evaluation benchmarks | Planned | Standardized benchmarks for guardrail robustness |
| LangGraph and CrewAI integration | Exploring | Native hooks in popular agent orchestration frameworks |
| Model comparison harness | Planned | Test the same guardrail suite across multiple providers |
| Feedback loop UI in Streamlit | Planned | Human review and label interface in the dashboard |
| Guardrail policy versioning | Planned | Git-backed policy versions with diff and rollback |
| Confidence scoring for hallucination detection | Exploring | Detect over-confident or contradictory model outputs |
| FHIR-aware clinical guardrails | Community Proposed | Guardrails tuned for HL7 FHIR data contexts |

---

## Long-Term Vision (2027+)

- **Self-improving guardrail policies:** Use the feedback loop and adversarial results to auto-propose policy updates for human review.
- **Cross-organization policy federation:** Let multiple organizations share and co-evolve safety policies via a decentralized registry (DeSci model).
- **Formal verification hooks:** Provide structured interfaces for formal methods tools to verify guardrail completeness and absence of bypass paths.
- **Multimodal guardrails:** Extend the framework beyond text to images, audio, and structured data.
- **Real-time regulatory compliance mapping:** Auto-map active guardrails to relevant regulations (HIPAA, CMMC, EU AI Act) and alert on compliance gaps.

---

## How to Contribute to the Roadmap

1. **Open a Discussion Issue** on GitHub labeled `[roadmap]` to propose a new feature or research direction.
2. **Describe the use case** and who benefits — the more concrete, the better.
3. **Volunteer to champion** the item if you want to drive it forward.
4. Major roadmap changes go through a **30-day public comment period** before being adopted.

---

## Completed Milestones

| Milestone | Version | Date |
|---|---|---|
| Initial framework and core guardrails | v0.1 | 2025 Q3 |
| FastAPI server and Streamlit dashboard | v0.5 | 2025 Q4 |
| Adversarial test suite + CI hooks | v0.8 | 2026 Q1 |
| Plugin system + audit logger | v1.0 | 2026 Q1 |
| Full wiki documentation | v1.1 | 2026 Q1 |

---

## See Also

- [Home](Home)
- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook)
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model)
- [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations)