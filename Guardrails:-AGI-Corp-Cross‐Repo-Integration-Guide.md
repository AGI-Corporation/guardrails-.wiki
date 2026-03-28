# Guardrails: AGI Corp Cross-Repo Integration Guide

This page documents how `guardrails-` integrates with every other active AGI Corporation repository as a shared safety infrastructure layer.

**Last updated:** March 2026

---

## Architecture Overview

The guardrails framework operates as a **sidecar + gateway** pattern deployed across all AGI Corp stacks:

```
AGI Corp Ecosystem
├─ Route.X (MCP Orchestration)
│   └─ guardrail gateway on all MCP tool calls
├─ Sapient.x (Parcel Agents)
│   └─ sapient_parcel_guard plugin (sidecar per parcel)
├─ CMMC (Compliance Agents)
│   └─ cmmc_domain_validator plugin + IRAgent integration
├─ evolution-agent (Evolutionary Framework)
│   └─ mutation safety validator (prevents unsafe mutation params)
└─ CactusRalph-Coder (Code Generation)
    └─ code_output_validator plugin (scans generated code for secrets/vulns)
```

---

## Route.X Integration

**Integration point:** All MCP tool calls pass through the guardrail gateway before execution.

**Configuration:**
```yaml
integration:
  repo: AGI-Corporation/Route.X
  hook: pre_tool_execution
  policies:
    - content_safety
    - pii_protection
    - prompt_injection
  fail_safe: FAIL_CLOSED
  latency_budget_ms: 50
```

**Key protection:** Prevents LLM-injected malicious tool calls (e.g., a jailbroken LLM attempting to call `bash_exec` with a destructive command via MCP).

---

## Sapient.x Integration

**Integration point:** `sapient_parcel_guard` plugin deployed as sidecar to each parcel agent.

**Configuration:**
```yaml
integration:
  repo: AGI-Corporation/Sapient.x
  hook: post_evaluate
  policies:
    - payment_key_redaction      # blocks x402 private key exposure
    - nanda_broadcast_safety     # validates capability announcements
    - world_state_write_auth     # enforces write authority model
  fail_safe: FAIL_FALLBACK
```

**Key protection:** Prevents parcel agents from broadcasting wallet keys or malicious capability vectors into the NANDA gossip network.

---

## CMMC Integration

**Integration point:** Bidirectional — guardrails receives threat events from CMMC and pushes policy updates back.

- **CMMC → guardrails:** `IRAgent` streams threat events to guardrail incident feed
- **guardrails → CMMC:** Guardrail violation patterns update CMMC blocklists (24hr review queue)
- **Shared DB:** Both systems write to the same tamper-evident audit store for unified compliance reporting

---

## evolution-agent Integration

**Integration point:** `mutation_safety_validator` plugin evaluates proposed mutation params before they are committed to `epoch_log.json`.

**Blocked mutation patterns:**
- `guardrail_bypass: true` — any mutation that attempts to disable safety checks
- `spending_limit: null` — uncapped spending parameters
- `memory_write_all: true` — over-permissive memory access

---

## CactusRalph-Coder Integration

**Integration point:** `code_output_validator` scans all generated code before it is written to disk or committed to a repo.

**Scan targets:**
- Hardcoded secrets (API keys, private keys, passwords)
- Known vulnerable dependency versions
- Dangerous function calls (`eval()`, `exec()`, `subprocess.call(shell=True)`)
- CMMC-relevant data patterns (SSN, CUI markers) in non-compliance code paths

---

## Unified Audit and Reporting

All integrations write to a shared audit bus (`POST /audit/ingest`). The Streamlit dashboard aggregates cross-repo safety events into a single view:

- **Violation Rate by Repo**: Which repo is triggering the most guardrail events
- **Policy Coverage Map**: Which policies are active in which repos
- **Cross-Repo Incident Timeline**: Correlated view of incidents spanning multiple repos
- **SPRS Impact Tracker**: How guardrail events are affecting CMMC SPRS score

## See Also
- [Architecture Deep Dive](Guardrails:-Architecture-Deep-Dive)
- [Plugin Development Guide](Guardrails:-Plugin-Development-Guide)
- [Governance and Threat Model](Guardrails:-Governance-and-Threat-Model)