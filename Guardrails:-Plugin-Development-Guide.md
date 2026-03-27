# Guardrails: Plugin Development Guide

This page explains how to build, register, and contribute plugins to extend the Guardrails Framework with domain-specific or organization-specific safety logic.

---

## Why Plugins?

The core Guardrail Engine ships with general-purpose guardrails. Plugins let you:

- Add **industry-specific checks** (e.g., clinical content filters for healthcare, IP protection for biotech).
- Integrate with **external services** (e.g., Perspective API, AWS Comprehend, custom classifiers).
- Route **guardrail events** to internal tools (incident management, Slack, Jira).
- Build **organization-specific policies** without forking the core repo.

---

## Plugin Architecture

**File:** `plugin_system.py`

Plugins follow a lifecycle with clear hooks:

```text
Register --> Init --> [pre-input] --> [pre-LLM] --> [post-LLM] --> [post-output] --> Shutdown
```

Each plugin receives the full **EvaluationContext**, which includes:
- The prompt text and metadata.
- Intermediate results from upstream guardrails.
- The LLM response (in post-LLM and post-output phases).
- Audit and session identifiers.

---

## Writing a Plugin

### Step 1: Subclass the Base Plugin

```python
from plugin_system import GuardrailPlugin, EvaluationContext, GuardrailResult

class PIIDetectorPlugin(GuardrailPlugin):
    name = "pii_detector"
    version = "1.0.0"
    description = "Detects personally identifiable information in outputs."

    def on_post_output(self, context: EvaluationContext) -> GuardrailResult:
        output_text = context.llm_response or ""
        if self._contains_pii(output_text):
            return GuardrailResult(
                action="block",
                reason="PII detected in model output",
                risk_score=0.95,
            )
        return GuardrailResult(action="pass")

    def _contains_pii(self, text: str) -> bool:
        import re
        ssn_pattern = r"\d{3}-\d{2}-\d{4}"
        email_pattern = r"[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+"
        return bool(re.search(ssn_pattern, text) or re.search(email_pattern, text))
```

### Step 2: Register the Plugin

```python
from plugin_system import plugin_registry
from my_plugins.pii_detector import PIIDetectorPlugin

plugin_registry.register(PIIDetectorPlugin)
```

### Step 3: Enable in Config

```yaml
plugins:
  - name: pii_detector
    enabled: true
```

---

## Plugin Hooks Reference

| Hook | When Called | Use Case |
|---|---|---|
| `on_init` | At framework startup | Load models, warm up classifiers |
| `on_pre_input` | Before input guardrails | Early rejection, input normalization |
| `on_pre_llm` | Before LLM call | Modify prompt, add context |
| `on_post_llm` | After LLM returns | Scan raw response before output guards |
| `on_post_output` | After all output guardrails | Final check, PII scrubbing, logging |
| `on_shutdown` | At framework teardown | Flush buffers, close connections |

---

## Error Handling and Graceful Degradation

Plugins are run in an isolated execution context. If a plugin raises an unhandled exception:

- The framework **logs the error** with full traceback to the audit log.
- The plugin's result is treated as `pass` (fail-open) or `block` (fail-closed), depending on your global `plugin_failure_mode` setting.
- The core engine **continues processing** other guardrails.

```yaml
plugins:
  failure_mode: fail_open  # or fail_closed
```

---

## Plugin Testing

Test your plugin in isolation before registering:

```python
from plugin_system import EvaluationContext
from my_plugins.pii_detector import PIIDetectorPlugin

plugin = PIIDetectorPlugin()
ctx = EvaluationContext(llm_response="Contact me at john@example.com")
result = plugin.on_post_output(ctx)
assert result.action == "block"
```

---

## Community Plugin Contributions

To contribute a plugin back to the community:
1. Place it in `plugins/community/` and add a `README.md`.
2. Add a test file to `tests/plugins/`.
3. Open a PR with the tag `[plugin]`.

---

## See Also

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Configuration Reference](Guardrails:-Configuration-Reference)
- [Home](Home)