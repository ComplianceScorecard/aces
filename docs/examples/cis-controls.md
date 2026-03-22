# CIS Controls v8 Example

An example Evidence Package for a CIS Controls v8 assessment.

---

## Endpoint Protection (CIS Control 10)

```json
{
  "aces_version": "0.1",
  "id": "ev_01JNKCIS10001",
  "collected_at": "2026-03-22T00:00:00Z",
  "source": {
    "tool": "CrowdStrike Falcon",
    "tool_version": "7.x",
    "tenant_id": "acme-corp"
  },
  "evidence_type": "endpoint_protection",
  "description": "EDR agent active and reporting on 98 of 100 managed endpoints",
  "result": "pass",
  "control_mappings": [
    { "framework": "cis-v8", "control": "10.1" },
    { "framework": "cis-v8", "control": "10.2" }
  ],
  "score": {
    "value": 98,
    "max": 100,
    "method": "percentage_coverage"
  },
  "metadata": {
    "tags": ["endpoint", "edr", "crowdstrike"],
    "expires_at": "2026-04-22T00:00:00Z"
  }
}
```

---

## Patch Management (CIS Control 7)

```json
{
  "aces_version": "0.1",
  "id": "ev_01JNKCIS07001",
  "collected_at": "2026-03-22T00:00:00Z",
  "source": {
    "tool": "NinjaRMM",
    "tool_version": "5.x",
    "tenant_id": "acme-corp"
  },
  "evidence_type": "patch_management",
  "description": "85% of endpoints patched within 30 days of release",
  "result": "partial",
  "control_mappings": [
    { "framework": "cis-v8", "control": "7.1" },
    { "framework": "cis-v8", "control": "7.2" }
  ],
  "score": {
    "value": 85,
    "max": 100,
    "method": "percentage_coverage"
  }
}
```
