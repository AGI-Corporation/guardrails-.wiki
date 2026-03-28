# BMFA, CUI Encryption & Cybersecurity Domains: guardrails- Compliance Integration Guide

> Last updated: March 2026 | Maintained by AGI Corporation

This guide documents how `guardrails-` integrates **Blockchain Multi-Factor Authentication (BMFA)**, **Controlled Unclassified Information (CUI) encryption standards**, and the full **Cybersecurity Domains framework** into AGI Corporation's agent safety infrastructure — aligning with CMMC Level 2, NIST SP 800-171, DFARS 252.204-7012, and FedRAMP requirements.

---

## Cybersecurity Domains Coverage

guardrails- addresses the following domains from the AGI Corp Cybersecurity Domains framework:

| Domain | guardrails- Role | Key Controls |
|---|---|---|
| **Security Architecture** | Sidecar + gateway policy enforcement | Access Control, Cryptography, Security Engineering |
| **Risk Assessment** | Real-time mutation risk scoring | Vulnerability Scan, Data-Centric Risk Assessment, Penetration test |
| **Governance** | Policy versioning, audit trails, WSPs | Compliance & Enforcement, Policy, Procedure, Standard |
| **Threat Intelligence** | IOC-based policy triggers | Internal/External threat feeds, Intel. Sharing |
| **Security Operation** | Incident signal generation | SIEM integration, Incident Response, SOC feeds |
| **Identity & Access Management** | Agent identity verification | MFA enforcement, Privileged Access Management |
| **Framework & Standard** | Policy mapped to NIST/ISO/CMMC | NIST SP 800-171, CMMC Level 2, ISO/IEC |

---

## Blockchain Multi-Factor Authentication (BMFA) Integration

### What is BMFA?

**BMFA** combines traditional Multi-Factor Authentication (MFA) with blockchain's **decentralized ledger technology (DLT)** to:
- Eliminate single points of failure in credential management
- Provide tamper-resistant, immutable authentication audit logs
- Align with CMMC Level 2 IA (Identification and Authentication) controls
- Support DFARS 252.204-7012 cyber incident reporting via traceable access records

### BMFA Integration with guardrails-

```yaml
bmfa_policy:
  enabled: true
  applies_to:
    - agent_type: all
    - action_types: [mutate, deploy, access_cui, admin_override]
  blockchain_ledger:
    provider: internal_dlt  # or: ethereum_private, hyperledger_fabric
    immutability: true
    audit_retention_days: 365
  mfa_factors:
    - type: cryptographic_token    # FIPS 140-3 validated
    - type: biometric_or_pin       # Secondary factor
    - type: blockchain_signature   # Decentralized verification
  on_failure:
    - block_action
    - log_to_audit_trail
    - notify_nanda
    - escalate_to_human_review
  compliance_mapping:
    CMMC: [IA.3.083, IA.3.084, AC.2.006]
    NIST_800_171: [3.5.3, 3.5.4, 3.13.10]
    DFARS: [252.204-7012]
```

### BMFA Applicability for DoD-Adjacent Systems

For AGI Corp agents operating in or adjacent to DoD environments:

| Requirement | BMFA + guardrails- Response |
|---|---|
| DFARS 252.204-7012 cyber incident reporting | Blockchain ledger provides tamper-proof access event logs for 72-hour reporting |
| CMMC L2 MFA for privileged access | BMFA enforces 3-factor auth for all admin-level agent actions |
| NIST SP 800-171 §3.5.3 MFA | BMFA satisfies via cryptographic token + blockchain signature |
| FedRAMP Moderate (if cloud-deployed) | BMFA cloud components use FIPS 140-3 cryptographic modules |
| C3 Modernization / JADC2 compatibility | Decentralized auth layer supports multi-domain interoperability |

---

## CUI Encryption Standards in guardrails-

### Encryption at Rest

All Controlled Unclassified Information (CUI) processed or logged by guardrails- is encrypted at rest:

```python
from guardrails.encryption import CUIEncryptionLayer

encryption = CUIEncryptionLayer(
    algorithm="AES-256-GCM",       # FIPS 140-3 compliant
    key_management="AWS_KMS",       # or Azure Key Vault / on-prem HSM
    key_rotation_days=90,
    fips_validated=True
)

# All policy audit logs containing CUI are encrypted before storage
audit_logger = encryption.wrap(AuditLogger())
```

| Data Type | Encryption Method | Standard |
|---|---|---|
| Authentication credentials | AES-256-GCM | FIPS 140-3, NIST SP 800-111 |
| Policy audit logs with CUI | AES-256-CBC + HMAC-SHA256 | NIST SP 800-171 §3.13.10 |
| Blockchain BMFA ledger entries | AES-256 + RSA-4096 key wrapping | FIPS 140-3 |
| Agent mutation records | AES-256-GCM | CMMC CM domain |

### Encryption in Transit

```yaml
transit_encryption:
  protocol: TLS_1.3
  cipher_suites:
    - TLS_AES_256_GCM_SHA384
    - TLS_CHACHA20_POLY1305_SHA256
  certificate_authority: internal_pki
  mutual_tls: true           # Both client and server authenticate
  fips_mode: true
  vpn_fallback: IPsec_IKEv2  # For inter-agent comms in air-gapped envs
```

### Encryption Key Management

```python
from guardrails.key_management import KeyVault

vault = KeyVault(
    backend="hsm",               # Hardware Security Module
    mfa_required_for_access=True,  # BMFA-protected key access
    key_rotation_schedule="90d",
    audit_all_access=True,
    fips_140_3_validated=True
)

# HMAC-SHA256 for data integrity verification on all CUI audit entries
def sign_audit_record(record: dict) -> str:
    return vault.hmac_sign(record, algorithm="HMAC-SHA256")
```

---

## Risk Assessment Domain Integration

Aligned with the **Risk Assessment** cybersecurity domain (Vulnerability Scan, Penetration Test, Data-Centric Risk, Redteam, Blueteam):

```yaml
risk_assessment_integration:
  vulnerability_scan:
    schedule: weekly
    scope: [guardrails_policies, bmfa_components, encryption_modules]
    tool_integration: [Tenable, Qualys, OpenVAS]
    findings_ingested_to: sapient_x_graph
    
  data_centric_risk:
    cui_data_flow_mapping: true  # Auto-generates Data-Flow Map
    classification_engine: enabled
    sensitivity_labels: [CUI, CUI_EXPORT_CONTROLLED, PUBLIC]
    
  penetration_testing:
    redteam_signals_accepted: true
    blueteam_integration: true
    blackbox_test_endpoints: ["/guardrails/validate", "/guardrails/scan/code"]
    whitebox_test_scope: [policy_engine, bmfa_validator, encryption_layer]
    results_feed_policy_updates: true
    
  source_code_scan:
    tool: [SonarQube, Semgrep, Bandit]
    triggers: [pre_epoch_commit, pre_policy_deploy]
    cui_pattern_detection: true
```

---

## Governance Domain Integration

Aligned with the **Governance** cybersecurity domain (Policy, Procedure, Standard, Compliance & Enforcement, WSPs, KPIs/KRIs):

### Written Supervisory Procedures (WSPs)

```markdown
## guardrails- WSP-001: CUI Handling Policy
- All agent actions involving CUI must pass BMFA validation
- CUI logs encrypted with AES-256-GCM before storage
- Key rotation mandatory every 90 days
- Audit logs retained for 365 days minimum (DFARS requirement)
- Incident reports generated within 1 hour of detection; submitted to DC3 within 72 hours

## guardrails- WSP-002: Policy Update Procedure
- Policy changes require dual approval (human + evolution-agent fitness check)
- Zero-downtime hot reload with shadow validation
- All policy versions stored in immutable blockchain ledger
- Rollback capability maintained for last 10 policy versions
```

### KPIs and KRIs

| Metric | Type | Target | Measurement |
|---|---|---|---|
| Policy evaluation latency p95 | KPI | < 15ms | Rolling 24h |
| BMFA authentication success rate | KPI | > 99.5% | Rolling 7d |
| CUI encryption coverage | KPI | 100% | Continuous |
| Policy violation rate | KRI | < 2% of actions | Rolling 30d |
| Unresolved HIGH/CRITICAL findings | KRI | 0 open > 30d | Continuous |
| Audit log integrity failures | KRI | 0 | Real-time |

---

## Incident Response Domain Integration

Aligned with **Security Operation** domain (Incident Response, Breach Notification, Forensics, SIEM, SOC):

```python
from guardrails.incident import IncidentResponsePipeline

pipeline = IncidentResponsePipeline(
    detection_sources=["bmfa_failures", "policy_violations", "encryption_errors"],
    siem_integration="splunk",  # or: QRadar, Sentinel
    breach_notification={
        "internal_sla_hours": 1,
        "dfars_reporting_hours": 72,  # To DoD Cyber Crime Center (DC3)
        "notify_channels": ["nanda", "email", "pagerduty"]
    },
    forensics={
        "preserve_blockchain_ledger": True,
        "chain_of_custody": True,
        "forensic_image_on_critical": True
    }
)
```

---

## Framework & Standards Mapping

| Framework | guardrails- Control Coverage |
|---|---|
| **NIST SP 800-171** | §3.5.3 MFA, §3.13.10 Encryption, §3.3 Audit, §3.1 Access Control |
| **CMMC Level 2** | IA.3.083, AC.2.006, AU.2.042, CM.2.061, IR.2.092 |
| **ISO/IEC 27001** | A.9 Access Control, A.10 Cryptography, A.12 Operations Security |
| **DFARS 252.204-7012** | Cyber incident reporting, CDI protection, audit trail |
| **FedRAMP Moderate** | AC-2, IA-2(1), AU-2, SC-28, IR-6 |
| **SANS/CSC (CIS Controls)** | CIS 4 (Controlled Use of Admin Privileges), CIS 6 (Audit Logs), CIS 13 (Data Protection) |
| **COBIT** | APO13 (Manage Security), DSS05 (Manage Security Services) |

---

## Related Wiki Pages

- [Guardrails: AGI Corp Cross-Repo Integration Guide](https://github.com/AGI-Corporation/guardrails-/wiki/Guardrails:-AGI-Corp-Cross%E2%80%90Repo-Integration-Guide)
- [Sapient.x: Spatial Intelligence Guide](https://github.com/AGI-Corporation/Sapient.x/wiki/Sapient.x:-Spatial-Intelligence-&-Cross%E2%80%90Repo-Integration-Guide)
- [Evolution-Agent: Epoch Lifecycle Guide](https://github.com/AGI-Corporation/evolution-agent/wiki/Evolution%E2%80%90Agent:-Epoch-Lifecycle-&-Cross%E2%80%90Repo-Integration-Guide)

## Related Discussions

- [Real-Time Policy Enforcement in guardrails-](https://github.com/AGI-Corporation/guardrails-/discussions/15)
- [Multi-Agent Safety Coordination](https://github.com/AGI-Corporation/guardrails-/discussions)
