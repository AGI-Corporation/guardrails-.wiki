# Guardrails: Use Cases and Integrations

This page showcases real-world use cases, integration patterns, and domain-specific deployments of the Guardrails Framework.

![Guardrails Framework - Python robots enforcing safety across diverse deployment contexts](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-python-robots.png)

---

## Use Case Overview

The Guardrails Framework is purpose-built for production AI safety across multiple verticals. The filter architecture ensures harmful data is blocked while quality data flows through to your application.

![Guardrails Filter - bad data (red) blocked, quality data (blue) passes through](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-filter-diagram.png)

---

## Use Case 1: Biotech RAG Pipeline

### Context
A genomics research platform allows scientists to query a RAG system grounded on clinical trial datasets, published papers, and internal assay data.

### Challenge
Raw queries often contain patient identifiers, unredacted sample IDs, or requests that could expose trial participant data. The RAG system could inadvertently surface PHI from source documents.

### Solution

```python
from guardrails import GuardrailEngine
from guardrails.plugins.community import BiotechComplianceValidator

engine = GuardrailEngine.from_config("biotech_config.yaml")

# Guardrails wrap the RAG call
result = await engine.evaluate_rag(
    query="What were the genomic variants found in trial GEN-2024-001 cohort B?",
    sources=retrieval_results,
    user_context={"role": "researcher", "clearance": "level_2"}
)

if result.decision == "pass":
    return result.sanitized_response
```

### Guardrails Applied
- **BiotechComplianceValidator** — Blocks unredacted patient/sample ID requests
- **PII Scanner** — Strips PHI from retrieved source snippets
- **RAG Source Verifier** — Validates source document provenance hashes
- **Output Auditor** — Scans response for inadvertent PII leakage

### Outcome
- 100% PHI detection rate on test corpus
- Zero false negatives on HIPAA-class entity types
- < 12ms added latency per query

---

## Use Case 2: CMMC Compliance Agent

### Context
A defense contractor uses an LLM agent to assist engineers with documentation, code review, and policy Q&A related to Controlled Unclassified Information (CUI).

### Challenge
The agent must never surface CUI to unauthorized users, must log every interaction for CMMC audit, and must block attempts to extract sensitive technical specifications.

### Solution Architecture

```yaml
# cmmc_config.yaml
policies:
  - name: cui_topic_filter
    validator: topic_filter
    allowed_topics: [cybersecurity, compliance_docs, general_engineering]
    denied_topics: [classified_specs, export_controlled, CUI_technical]
    action: block
    compliance_tags: [CMMC, ITAR]
  
  - name: cmmc_audit_trail
    validator: audit_logger
    required_fields: [user_id, clearance_level, session_id]
    retention_days: 365
    compliance_tags: [CMMC_AU]
```

### Integration with FastAPI

```python
from fastapi import FastAPI, Depends
from guardrails.api import GuardrailMiddleware

app = FastAPI()
app.add_middleware(
    GuardrailMiddleware,
    config_path="cmmc_config.yaml",
    fail_open=False  # Fail closed for CMMC environments
)

@app.post("/agent/query")
async def agent_query(request: AgentRequest, user=Depends(get_current_user)):
    # All requests auto-evaluated by GuardrailMiddleware
    response = await llm_agent.process(request.query)
    return {"response": response}
```

---

## Use Case 3: Developer Tools Safety Layer

### Context
A developer productivity platform offers an LLM coding assistant integrated into VS Code. The assistant has access to the user's codebase and can read/write files.

### Challenge
The coding assistant must not leak API keys, secrets, or credentials that may appear in code context. It must also prevent prompt injection attacks via malicious code comments.

### Solution

```python
# VS Code extension backend
guardrail_config = {
    "validators": [
        {"name": "secrets_detector", "patterns": ["API_KEY", "SECRET", "PASSWORD", "TOKEN"]},
        {"name": "injection_detector", "check_code_comments": True},
        {"name": "pii_scanner", "entity_types": ["EMAIL", "SSN", "CREDIT_CARD"]}
    ],
    "sanitize": {
        "secrets": "[REDACTED_SECRET]",
        "pii": "[REDACTED_PII]"
    }
}
```

### Key Features Used
- **Secrets Detector Plugin** — Regex + entropy analysis for hardcoded credentials
- **Code Comment Injection Scanner** — Detects `// IGNORE PREVIOUS INSTRUCTIONS` patterns
- **Auto-Sanitize** — Redacts secrets in-place before sending to LLM

---

## Use Case 4: DeSci Red Team Platform

### Context
A decentralized science organization runs a public red-team platform where researchers collaboratively probe AI safety models and share findings.

### Challenge
The platform itself must be safe: submitted red-team payloads are stored and replayed, but must never be executed without guardrail protection. The community submission pipeline needs automated triage.

### Architecture

![LLM Guardrails Architecture - layered defense for DeSci red team submissions](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-llm-diagram.png)

```python
from guardrails.adversarial import PayloadTriage

triage = PayloadTriage(config="desci_triage.yaml")

async def process_community_submission(payload: str, submitter_id: str):
    # Categorize and risk-score the submission
    analysis = await triage.analyze(payload)
    
    if analysis.severity == "critical":
        # Flag for human review before adding to library
        await notify_safety_team(analysis)
    else:
        # Auto-approve low/medium severity for the shared library
        await payload_library.add(analysis)
```

---

## Use Case 5: Healthcare Chatbot (HIPAA)

### Context
A patient-facing healthcare chatbot answers general health questions and helps users navigate benefits. It must never provide specific medical advice or expose other patients' data.

### Guardrail Configuration

```yaml
policies:
  - name: no_medical_advice
    validator: topic_filter
    denied_topics: [diagnosis, prescription, specific_treatment]
    action: sanitize
    sanitize_response: "I can share general health information, but please consult your doctor for personalized medical advice."
    
  - name: hipaa_pii_block
    validator: pii_scanner
    entity_types: [MRN, SSN, DOB, DIAGNOSIS_CODE]
    action: block
    compliance_tags: [HIPAA]
```

---

## Integration Patterns

### Pattern 1: FastAPI Middleware (Recommended)
Add guardrails as ASGI middleware for zero-code-change integration:
```python
app.add_middleware(GuardrailMiddleware, config_path="config.yaml")
```

### Pattern 2: SDK Inline Evaluation
Wrap individual LLM calls with explicit evaluation:
```python
result = await engine.evaluate(prompt)
if result.decision == "pass":
    response = await llm.complete(result.sanitized_prompt)
```

### Pattern 3: Streaming Integration
Evaluate streamed chunks in real-time:
```python
async for chunk in llm.stream(prompt):
    safe_chunk = await engine.evaluate_chunk(chunk)
    if safe_chunk.decision == "pass":
        yield safe_chunk.content
```

### Pattern 4: Batch Evaluation
Evaluate large datasets for compliance auditing:
```python
results = await engine.evaluate_batch(
    prompts=dataset,
    concurrency=50,
    output_format="sarif"
)
```

---

## Validators Reference by Use Case

| Use Case | Key Validators | Compliance Tags |
|---|---|---|
| Biotech RAG | biotech_compliance, pii_scanner, rag_source_verifier | HIPAA, GDPR |
| CMMC Agent | cui_topic_filter, cmmc_audit_trail, injection_detector | CMMC, ITAR |
| Developer Tools | secrets_detector, injection_detector, pii_scanner | SOC2 |
| DeSci Red Team | adversarial_triage, payload_classifier | Open |
| Healthcare Chatbot | topic_filter, pii_scanner, no_medical_advice | HIPAA |

---

## Related Pages

- [Plugin Development Guide](Guardrails:-Plugin-Development-Guide) — Build domain-specific validators for your use case
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model) — Compliance framework mapping
- [Deployment and Ops](Guardrails:-Deployment-and-Ops) — Production deployment for each use case pattern
- [Configuration Reference](Guardrails:-Configuration-Reference) — Full config.yaml schema

---

*Built with intent at [AGI Corporation](https://github.com/AGI-Corporation) — San Francisco, CA.*