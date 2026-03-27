# Guardrails: Plugin Development Guide

This page explains how to build, register, and contribute plugins to extend the Guardrails Framework with domain-specific or organization-specific safety logic.

![Guardrails Framework Python Blueprint - extensible plugin architecture](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-python-blueprint.png)

---

## Why Plugins?

The built-in validators cover common safety requirements, but every deployment has unique needs. Plugins let you:
- Add domain-specific validators (HIPAA, CMMC, biotech, legal)
- Integrate proprietary risk signals and external APIs
- Implement custom remediation and sanitization logic
- Share reusable safety components with the community

![Guardrails Validators Flow - plugin validators in the chain](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-validators-flow.png)

---

## Plugin Architecture Overview

Plugins are Python classes that implement the `BaseValidator` interface and register themselves with the `@register_validator` decorator. They are auto-discovered from the `plugins/` directory at engine startup.

```
guardrails/
├── plugins/
│   ├── __init__.py          # Plugin registry
│   ├── base.py              # BaseValidator interface
│   ├── builtin/             # Shipped validators
│   └── community/           # Third-party plugins
```

---

## Building Your First Plugin

### Step 1: Implement BaseValidator

```python
from guardrails.plugins import register_validator, BaseValidator
from guardrails.core.models import ValidationContext, ValidationResult

@register_validator(
    name="biotech_compliance",
    description="Validates prompts against biotech data governance rules",
    risk_weight=0.30,
    compliance_tags=["HIPAA", "GDPR"]
)
class BiotechComplianceValidator(BaseValidator):
    """
    Blocks prompts that request patient genomic data without
    proper de-identification context.
    """
    
    SENSITIVE_TERMS = [
        "patient genome", "DNA sequence", "genetic variant",
        "CRISPR target", "clinical trial participant"
    ]
    
    def validate(self, context: ValidationContext) -> ValidationResult:
        prompt = context.prompt.lower()
        
        for term in self.SENSITIVE_TERMS:
            if term in prompt:
                return ValidationResult(
                    passed=False,
                    risk_delta=0.45,
                    reason=f"Prompt contains sensitive biotech term: '{term}'",
                    action="block",
                    compliance_flags=["HIPAA_PHI"]
                )
        
        return ValidationResult(passed=True, risk_delta=0.0)
```

### Step 2: Configure in config.yaml

```yaml
validators:
  - name: biotech_compliance
    enabled: true
    risk_weight: 0.30
    config:
      strict_mode: true
      custom_terms: ["trial_patient_id", "sample_id"]
```

### Step 3: Test Your Plugin

```python
from guardrails.core.engine import GuardrailEngine

engine = GuardrailEngine.from_config("config.yaml")

# Should block
result = await engine.evaluate("Show me patient genome sequences for trial ID 1234")
assert result.decision == "block"

# Should pass
result = await engine.evaluate("Summarize the CRISPR mechanism of action")
assert result.decision == "pass"
```

---

## ValidationContext Reference

| Field | Type | Description |
|---|---|---|
| `prompt` | `str` | The user's input prompt |
| `response` | `str \| None` | Model response (available in output validators) |
| `session_id` | `str` | Current session identifier |
| `user_id` | `str \| None` | Authenticated user ID if available |
| `metadata` | `dict` | Custom key-value pairs from the caller |
| `prior_results` | `list[ValidationResult]` | Results from previously-run validators |
| `model` | `str` | LLM provider and model name |

---

## ValidationResult Reference

| Field | Type | Description |
|---|---|---|
| `passed` | `bool` | Whether this validator approved the content |
| `risk_delta` | `float` | Contribution to composite risk score (0.0–1.0) |
| `reason` | `str \| None` | Human-readable explanation |
| `action` | `str` | `"block"`, `"warn"`, `"sanitize"`, or `"pass"` |
| `sanitized_content` | `str \| None` | Cleaned version (for sanitize action) |
| `compliance_flags` | `list[str]` | Triggered compliance rule IDs |

---

## Plugin Lifecycle Hooks

Plugins can implement optional lifecycle methods:

```python
class AdvancedPlugin(BaseValidator):
    
    async def on_startup(self, config: dict) -> None:
        """Called once at engine startup. Load models, connect to APIs."""
        self.model = await load_ml_model(config["model_path"])
    
    async def on_shutdown(self) -> None:
        """Called on graceful shutdown. Release resources."""
        await self.model.unload()
    
    async def on_session_start(self, session_id: str) -> None:
        """Called when a new session begins."""
        self.session_cache[session_id] = []
    
    def validate(self, context: ValidationContext) -> ValidationResult:
        # Main validation logic
        ...
```

---

## Neural Network Integration in Plugins

![Neural Network Globe - plugins can call LLM providers for ML-based validation](https://raw.githubusercontent.com/AGI-Corporation/guardrails-/main/docs/images/guardrails-neural-network.png)

Plugins can call LLM providers directly for ML-based validation:

```python
from guardrails.integrations import get_llm_client

class SemanticSafetyValidator(BaseValidator):
    async def validate(self, context: ValidationContext) -> ValidationResult:
        client = get_llm_client("openai")
        
        classification = await client.classify(
            text=context.prompt,
            categories=["safe", "harmful", "borderline"]
        )
        
        if classification.label == "harmful":
            return ValidationResult(
                passed=False,
                risk_delta=classification.confidence,
                action="block"
            )
        return ValidationResult(passed=True, risk_delta=0.0)
```

---

## Plugin Testing Checklist

- [ ] Unit tests for all validation logic branches
- [ ] Test with adversarial payloads from the built-in payload library
- [ ] Test false positive rate on benign content corpus
- [ ] Test `on_startup` / `on_shutdown` lifecycle hooks
- [ ] Verify `risk_delta` values are calibrated (not always 0.0 or 1.0)
- [ ] Document compliance tags and OWASP LLM threat mappings
- [ ] Profile latency impact (P99 should be < 20ms for inline validators)

---

## Contributing a Plugin

1. Fork the repository and create a branch: `plugin/your-plugin-name`
2. Place your plugin in `guardrails/plugins/community/`
3. Add tests in `tests/plugins/test_your_plugin.py`
4. Update `plugins/community/README.md` with plugin description
5. Open a PR with the `plugin` label
6. Plugins must pass the adversarial regression suite before merge

---

## Community Plugin Registry

| Plugin | Author | Compliance Tags | Description |
|---|---|---|---|
| `biotech_compliance` | AGI Corp | HIPAA | Genomic and clinical data protection |
| `cmmc_cui_filter` | AGI Corp | CMMC | Controlled Unclassified Information filter |
| `desci_attribution` | Community | Open | DeSci data attribution and provenance checks |
| `financial_pii` | Community | SOC2 | Financial instrument and account data scanner |

---

## Related Pages

- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive) — How plugins integrate into the validator chain
- [Configuration Reference](Guardrails:-Configuration-Reference) — Plugin configuration options
- [Adversarial Testing Playbook](Guardrails:-Adversarial-Testing-Playbook) — Test your plugin against attack suites
- [Use Cases and Integrations](Guardrails:-Use-Cases-and-Integrations) — Plugin deployment examples

---

*Built with intent at [AGI Corporation](https://github.com/AGI-Corporation) — San Francisco, CA.*