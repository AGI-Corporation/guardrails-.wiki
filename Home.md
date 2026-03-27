# Guardrails Framework

> A professional AI safety guardrail testing and definition toolkit with LLM integration, adversarial testing, audit logging, a FastAPI REST API, and a Streamlit monitoring dashboard.

![Guardrails Framework - Python Blueprint](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-python-blueprint.png)

**Repository:** [AGI-Corporation/guardrails-](https://github.com/AGI-Corporation/guardrails-) | **License:** MIT | **Maintained by:** AGI Corporation

---

## What Is Guardrails?

The Guardrails Framework is a **runtime safety layer** that wraps LLM and RAG calls with configurable guardrails, ensuring AI systems behave safely, ethically, and in alignment with organizational and regulatory policies.

![LLM Guardrails Architecture - Input Chaos filtered through Guardrails to safe Text Output](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-llm-diagram.png)

It is designed for:
- **MLOps and AI engineers** building production LLM pipelines.
- **Red teams and safety researchers** running adversarial evaluations.
- **Compliance and governance teams** needing audit trails and policy enforcement.
- **DeSci and open science communities** collaborating on AI safety standards.

---

## How It Works: The Filter

The Guardrails Framework acts as a **multi-stage filter**: bad data (harmful prompts, jailbreaks, injections) is caught and blocked, while quality data passes through to your LLM and back to the user.

![Guardrails Filter - Bad Data blocked, Good Data passes through](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-filter-diagram.png)

| Stage | What Happens |
|---|---|
| **Input** | Raw prompts enter with binary data, noise, and adversarial payloads |
| **Core Concepts / Validators** | Guardrail rules evaluate the input against configured policies |
| **The Filter** | Bad data (red) is rejected; quality data (blue) continues |
| **Compliance Data** | Clean, safe, policy-compliant outputs reach your application |

![Guardrails Validators and Compliance Data Flow](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-validators-flow.png)

---

## Neural Network Integration

The framework wraps any LLM provider behind a unified neural network abstraction layer — enabling provider-agnostic guardrail policies that work across OpenAI, Anthropic, and local models.

![Neural Network Globe - LLM abstraction layer with orange input and blue output streams](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-neural-network.png)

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

![Python Guardrails Framework with robotic arms enforcing safety boundaries](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-python-robots.png)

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