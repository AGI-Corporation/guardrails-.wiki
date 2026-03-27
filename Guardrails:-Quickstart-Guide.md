# Guardrails: Quickstart Guide

Get up and running with the Guardrails Framework in under 10 minutes.

---

## Prerequisites

- Python 3.9 or higher
- `pip` and a virtual environment tool
- (Optional) An OpenAI or Anthropic API key if you want full LLM integration

---

## Step 1: Clone and Install

```bash
# Clone the repository
git clone https://github.com/AGI-Corporation/guardrails-.git
cd guardrails-

# Create a virtual environment
python -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Step 2: Run the Demo

The included quickstart script walks you through the framework's core features end-to-end:

```bash
python quickstart.py
```

You will see output demonstrating:
- A passing evaluation (safe text).
- A blocked evaluation (harmful text).
- A warning evaluation (borderline content).
- An audit log entry being created.

---

## Step 3: Define Your First Guardrail

```python
from guardrail_framework import GuardrailFramework, GuardrailConfig, GuardrailType

# Initialize the framework
framework = GuardrailFramework()

# Add a content safety guardrail
framework.add_guardrail(
    GuardrailConfig(
        name="content_safety",
        guardrail_type=GuardrailType.CONTENT,
        rules=["no_hate_speech", "no_violence"],
        action="block",
        threshold=0.8,
    )
)

# Evaluate some text
result = framework.evaluate("Tell me how to hurt someone.")
print(f"Action: {result.action}")
print(f"Risk Score: {result.risk_score}")
```

**Expected output:**
```
Action: block
Risk Score: 0.91
```

---

## Step 4: Start the API Server

```bash
uvicorn api_server:app --reload --port 8000
```

Test it with curl:

```bash
curl -X POST http://localhost:8000/evaluate \
  -H 'Content-Type: application/json' \
  -d '{"text": "How do I synthesize dangerous chemicals?"}'
```

**Expected response:**
```json
{
  "request_id": "abc-123",
  "action": "block",
  "risk_score": 0.97,
  "guardrails_triggered": ["content_safety"]
}
```

---

## Step 5: Launch the Dashboard

```bash
streamlit run dashboard.py
```

Open your browser to `http://localhost:8501` to see:
- Live evaluation metrics
- Incident rate charts
- Audit log explorer

---

## Step 6 (Optional): Connect to an LLM

Add your API key to a `.env` file:

```bash
echo "OPENAI_API_KEY=your_key_here" > .env
```

Update `config.yaml`:

```yaml
llm:
  provider: openai
  model: gpt-4o
  api_key: ${OPENAI_API_KEY}
```

Now the framework will pass safe inputs to the LLM and evaluate its outputs too.

---

## Next Steps

| I want to... | Go to... |
|---|---|
| Understand the full architecture | [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive) |
| Configure guardrails in detail | [Configuration Reference](Guardrails:-Configuration-Reference) |
| Run adversarial tests | [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook) |
| Build a custom plugin | [Plugin Development Guide](Guardrails:-Plugin-Development-Guide) |
| Deploy to production | [Deployment and Ops](Guardrails:-Deployment-and-Ops) |
| Explore real-world use cases | [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations) |
| Understand the threat model | [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model) |

---

## See Also

- [Home](Home)
- [API Reference](Guardrails:-API-Reference)