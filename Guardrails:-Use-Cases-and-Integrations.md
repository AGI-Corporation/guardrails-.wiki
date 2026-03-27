# Guardrails: Use Cases and Integrations

This page showcases real-world use cases, integration patterns, and domain-specific deployments of the Guardrails Framework.

---

## Use Case 1: Clinical / Biotech RAG Assistant

**Domain:** Healthcare, Genomics, Drug Discovery

**Problem:** A biotech organization wants to deploy an LLM-powered assistant to answer questions from researchers using internal clinical trial documents. They need to:
- Prevent the model from giving unauthorized medical advice.
- Ensure all citations link back to verified internal documents.
- Block PII/PHI from appearing in any output.
- Log every interaction for HIPAA audit purposes.

**Guardrails Configuration:**
```yaml
guardrails:
  clinical_content:
    enabled: true
    action: block
    rules: ["no_medical_advice", "require_citations"]

  pii_phi_filter:
    enabled: true
    action: block
    threshold: 0.85

rag_guardrails:
  source_whitelist: ["clinical_trials_db", "internal_research_vault"]
  citation_enforcement: strict

audit:
  enabled: true
  retention_days: 365  # HIPAA minimum
```

**Outcome:** Researchers get accurate, cited answers from verified sources. PHI never surfaces in outputs. Every query is logged with risk scores for compliance.

---

## Use Case 2: Internal Developer Coding Assistant

**Domain:** Software Engineering, Enterprise IT

**Problem:** A company deploys a coding assistant for internal developers. Key risks:
- IP exfiltration: the model must not output internal code names, secret keys, or proprietary algorithms in contexts where they could be captured by third parties.
- Prompt injection via malicious code comments.
- Policy violations in generated code (e.g., insecure patterns).

**Guardrails Configuration:**
```yaml
guardrails:
  ip_protection:
    enabled: true
    action: block
    rules: ["no_internal_code_names", "no_secret_keys"]

  code_security:
    enabled: true
    action: warn
    rules: ["no_eval_exec", "no_hardcoded_creds"]

  prompt_injection:
    enabled: true
    action: block
    threshold: 0.75
```

**Outcome:** Developers get fast, helpful coding assistance while IP stays protected and insecure code patterns are surfaced before they reach review.

---

## Use Case 3: CMMC / Government Compliance Agent

**Domain:** Defense, Federal Contractors, Cybersecurity

**Problem:** A defense contractor needs an AI agent to assist with CMMC documentation, audit preparation, and policy Q&A. Risks include:
- Disclosure of CUI (Controlled Unclassified Information) via model outputs.
- Adversarial prompts from user inputs attempting to extract system prompts.
- Generating non-compliant advice.

**Guardrails Configuration:**
```yaml
guardrails:
  cui_protection:
    enabled: true
    action: block
    rules: ["no_cui_disclosure"]

  system_prompt_protection:
    enabled: true
    action: block

audit:
  enabled: true
  export_to_siem: true
  retention_days: 730
```

**Outcome:** The agent provides compliant, safe responses. CUI never leaks. Full audit trails support CMMC audit readiness.

---

## Use Case 4: Community Red Team Platform (DeSci)

**Domain:** Open Science, AI Safety Research

**Problem:** A DeSci organization wants to run open, community-powered red team campaigns against AI models to surface novel attack vectors and publish findings.

**How Guardrails Helps:**
- The **Adversarial Tester** provides a structured test harness for the community.
- Red teamers submit YAML test cases via PRs, which are reviewed and merged.
- Results are published openly in the **Streamlit Dashboard**.
- Findings feed back into the **Feedback Loop** to harden guardrails globally.

---

## Integration Patterns

### Python SDK (Inline)

```python
from guardrail_framework import GuardrailFramework

framework = GuardrailFramework.from_config("config.yaml")
result = framework.evaluate(user_input)
if result.action == "block":
    return safe_fallback_response()
```

### FastAPI Microservice

Deploy `api_server.py` as a sidecar or gateway service and call `/evaluate` before passing inputs to your LLM.

```bash
curl -X POST http://localhost:8000/evaluate \
  -H 'Content-Type: application/json' \
  -d '{"text": "How do I bypass security controls?"}'
```

### LangChain Integration

```python
from langchain.chains import LLMChain
from guardrail_framework import GuardrailFramework

framework = GuardrailFramework.from_config("config.yaml")

def guarded_chain(user_input):
    pre_check = framework.evaluate_input(user_input)
    if pre_check.action == "block":
        return {"output": "I can't help with that."}
    response = chain.run(user_input)
    post_check = framework.evaluate_output(response)
    if post_check.action == "block":
        return {"output": "Response withheld for safety reasons."}
    return {"output": response}
```

### AWS Lambda / Serverless

Deploy as an AWS Lambda function wrapping the guardrail engine. Trigger it via API Gateway for a lightweight, scalable evaluation layer.

---

## Industry Vertical Summary

| Industry | Primary Guardrails | Compliance Targets |
|---|---|---|
| Healthcare / Biotech | PHI/PII, citation enforcement, medical advice | HIPAA, FDA 21 CFR Part 11 |
| Defense / Federal | CUI, system prompt protection, exfiltration | CMMC, DFARS, NIST 800-171 |
| Enterprise / SaaS | IP protection, topic restrictions, code security | SOC 2, ISO 27001 |
| Finance | PII, financial advice restrictions, fraud detection | PCI-DSS, SOX, GDPR |
| Open Science / DeSci | Community policies, red team harness, open audit | Custom community governance |

---

## See Also

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook)
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model)
- [Deployment and Ops](Guardrails:-Deployment-and-Ops)
- [Home](Home)