# Guardrails Framework

> A professional AI safety guardrail testing and definition toolkit with LLM integration, adversarial testing, audit logging, a FastAPI REST API, and a Streamlit monitoring dashboard.

**Repository:** [AGI-Corporation/guardrails-](https://github.com/AGI-Corporation/guardrails-) | **License:** MIT | **Maintained by:** AGI Corporation

---

## What Is Guardrails?

The Guardrails Framework is a **runtime safety layer** that wraps LLM and RAG calls with configurable guardrails, ensuring AI systems behave safely, ethically, and in alignment with organizational and regulatory policies.

It is designed for:
- **MLOps and AI engineers** building production LLM pipelines.
- **Red teams and safety researchers** running adversarial evaluations.
- **Compliance and governance teams** needing audit trails and policy enforcement.
- **DeSci and open science communities** collaborating on AI safety standards.

---

## Core Capabilities

| Capability | Description |
|---|---|
| Guardrail Engine | Define and enforce content, topic, format, and custom guardrails |
| Adversarial Testing | Automated red-teaming for jailbreaks, injections, and bypass attacks |
| Audit Logging | Immutable logs with risk scoring and compliance-ready reports |
| FastAPI REST API | Online evaluation service for real-time and batch jobs |
| Streamlit Dashboard | Real-time visualization of incidents, metrics, and trends |
| LLM Integration | Provider abstraction for OpenAI, Anthropic, and custom models |
| RAG Guardrails | Source-aware checks for Retrieval-Augmented Generation pipelines |
| Plugin System | Extensible registry for domain-specific guardrails |
| Feedback Loop | Continuous learning from guardrail decisions and human feedback |

---

## Wiki Navigation

### Getting Started

- [Quickstart Guide](Guardrails:-Quickstart-Guide) — Install, configure, and run your first guardrail in under 10 minutes
- [Configuration Reference](Guardrails:-Configuration-Reference) — Complete config.yaml schema and environment variables

### Architecture and Internals

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive) — Component diagram, data flow, and module-by-module breakdown
- [API Reference](Guardrails:-API-Reference) — All REST endpoints, schemas, status codes, and examples

### Safety and Testing

- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook) — Jailbreak and injection test suites, CI/CD integration, metrics
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model) — OWASP LLM Top 10 mapping, NIST AI RMF, HIPAA, CMMC alignment

### Extending and Deploying

- [Plugin Development Guide](Guardrails:-Plugin-Development-Guide) — Build, register, and contribute custom guardrail plugins
- [Deployment and Ops](Guardrails:-Deployment-and-Ops) — Docker, Kubernetes, serverless, scaling, and hardening checklist

### Use Cases and Roadmap

- [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations) — Biotech RAG, developer tools, CMMC agents, DeSci red teams
- [Roadmap](Guardrails:-Roadmap) — Near-term milestones, long-term vision, and how to contribute to the roadmap

---

## Quick Install

```bash
git clone https://github.com/AGI-Corporation/guardrails-.git
cd guardrails-
pip install -r requirements.txt
python quickstart.py
```

---

## Contributing

We welcome contributions from engineers, safety researchers, red teamers, and domain experts.

1. Fork the repo and create a feature branch.
2. Add tests for new functionality.
3. Open a PR with a clear description.
4. For policy changes, open a discussion issue first.

See the main [README](https://github.com/AGI-Corporation/guardrails-#contributing) for full contribution guidelines.

---

*Built with intent at [AGI Corporation](https://github.com/AGI-Corporation) — San Francisco, CA.*