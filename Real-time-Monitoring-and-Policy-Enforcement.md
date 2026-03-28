# Real-time Monitoring and Policy Enforcement

The Guardrails Framework provides a robust system for real-time monitoring of LLM interactions and the enforcement of complex safety policies.

## Monitoring Architecture

The monitoring system operates as a sidecar to the main guardrail engine, capturing every input and output without introducing significant latency.

### Key Monitoring Metrics:
- **Violation Rate**: Percentage of requests that trigger a guardrail block.
- **Latency Impact**: Time added by the guardrail evaluation process.
- **Adversarial Pressure**: Frequency and type of detected jailbreak attempts.
- **False Positive Rate**: Percentage of safe requests incorrectly blocked.

## Policy Enforcement Engine

Policies are defined in YAML and can be dynamically updated via the management API.

### Enforcement Actions:
1. **Block**: The request or response is completely halted, and a pre-defined safety message is returned.
2. **Redact**: Sensitive information (PII, credentials) is identified and masked before the data continues.
3. **Log & Alert**: The interaction is allowed to proceed, but an high-priority alert is sent to the security team.
4. **Re-route**: The request is sent to a more restricted or human-in-the-loop agent for further evaluation.

### Example Policy: PII Protection

```yaml
policy:
  name: "pii_protection"
  enforcement: "redact"
  validators:
    - type: "pii_detector"
      entities: ["SSN", "PHONE_NUMBER", "EMAIL"]
      threshold: 0.85
```

## Real-time Dashboard

The built-in Streamlit dashboard provides a live view of the system's safety state:

- **Incident Feed**: A scrollable list of recent blocks and alerts with detailed reasoning.
- **Policy Performance**: Visual charts showing which guardrails are most active.
- **System Health**: Resource usage and latency statistics for the guardrail engine.

## Compliance Reporting

Immutable logs are stored in a tamper-evident database, enabling the generation of compliance reports for standards like **CMMC**, **HIPAA**, and **NIST AI RMF**.

```bash
# Generate a weekly compliance report
guardrails report --period weekly --format pdf
```