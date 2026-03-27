# Guardrails: Configuration Reference

This page provides a detailed reference for all configuration options available in the Guardrails Framework.

---

## Configuration Overview

The Guardrails Framework is primarily configured via a `config.yaml` file, supplemented by environment variables for sensitive data (API keys) and deployment-specific overrides.

---

## YAML Configuration (`config.yaml`)

### Top-level Structure

```yaml
guardrails:
  # Individual guardrail definitions
  content_safety:
    enabled: true
    action: block
    threshold: 0.8

llm:
  # Provider and model settings
  provider: openai
  model: gpt-4

audit:
  # Logging and retention settings
  enabled: true

dashboard:
  # Streamlit dashboard settings
  port: 8501
```

---

## Guardrail Settings

Each guardrail in the `guardrails` block supports the following keys:

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `true` | Whether the guardrail is active |
| `action` | string | `block` | `block`, `warn`, or `log` |
| `threshold` | float | `0.5` | Sensitivity threshold (0.0 to 1.0) |
| `rules` | list | `[]` | List of sub-rules or tags to enforce |
| `exclude` | list | `[]` | List of rules or patterns to bypass |

### Example: Strict Content Safety
```yaml
guardrails:
  content_safety:
    enabled: true
    action: block
    threshold: 0.9
    rules: ["hate", "violence", "self-harm"]
```

---

## LLM Provider Settings

The `llm` block configures how the framework interacts with model providers.

| Key | Type | Required | Description |
|---|---|---|---|
| `provider` | string | Yes | `openai`, `anthropic`, `cohere`, `local` |
| `model` | string | Yes | The specific model ID (e.g., `gpt-4o`) |
| `max_tokens` | int | No | Maximum output tokens per request |
| `temperature`| float | No | Sampling temperature (0.0 to 2.0) |
| `retry_limit`| int | No | Max retries on provider failure |

---

## Environment Variables

Sensitive credentials and dynamic overrides should be passed via environment variables.

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | Your OpenAI API key |
| `ANTHROPIC_API_KEY` | Your Anthropic API key |
| `GUARDRAILS_CONFIG_PATH` | Path to your `config.yaml` (default: `./config.yaml`) |
| `GUARDRAILS_LOG_LEVEL` | System logging level (`DEBUG`, `INFO`, `WARN`, `ERROR`) |
| `GUARDRAILS_AUDIT_PATH` | Directory for local audit log files |
| `GUARDRAILS_DB_URL` | Database connection string for centralized logging |

---

## Advanced: Dynamic Configuration

You can override YAML settings at runtime when initializing the framework:

```python
from guardrail_framework import GuardrailFramework

override_config = {
    "guardrails": {
        "topic_restrictions": {"threshold": 0.95}
    }
}

framework = GuardrailFramework(config_path="config.yaml", overrides=override_config)
```

---

## See Also

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook)
- [Plugin Development Guide](Guardrails:-Plugin-Development-Guide)
- [Home](Home)