# Evidence Schema

!!! warning "Draft"
    This schema is in draft. Field names and types may change before v1.0.

---

## Evidence Object Schema

```json
{
  "$schema": "https://aces.compliancescorecard.com/schema/v0.1/evidence-object.json",
  "aces_version": "0.1",
  "id": "string (ULID)",
  "collected_at": "string (ISO 8601)",
  "source": {
    "tool": "string",
    "tool_version": "string",
    "tenant_id": "string",
    "collector": "string (optional)"
  },
  "evidence_type": "string (see Evidence Types)",
  "description": "string",
  "result": "pass | fail | partial | unknown",
  "raw_data": "object (optional — tool-specific payload)",
  "control_mappings": [
    {
      "framework": "string",
      "control": "string",
      "weight": "number (optional, default 1.0)"
    }
  ],
  "score": {
    "value": "number",
    "max": "number",
    "method": "string (see Scoring Methods)"
  },
  "metadata": {
    "tags": ["string"],
    "notes": "string (optional)",
    "expires_at": "string (ISO 8601, optional)"
  }
}
```

---

## Field Reference

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aces_version` | string | Yes | Spec version (e.g., `"0.1"`) |
| `id` | string | Yes | Unique identifier (ULID recommended) |
| `collected_at` | string | Yes | ISO 8601 timestamp when evidence was collected |
| `source` | object | Yes | Tool/system that produced the evidence |
| `evidence_type` | string | Yes | Category of evidence (see Evidence Types) |
| `description` | string | Yes | Human-readable summary |
| `result` | string | Yes | `pass`, `fail`, `partial`, or `unknown` |
| `raw_data` | object | No | Tool-specific raw payload |
| `control_mappings` | array | Yes | One or more control links |
| `score` | object | Yes | Numeric score for this evidence |
| `metadata` | object | No | Tags, notes, expiry |

---

## Evidence Types

| Type | Description |
|------|-------------|
| `endpoint_protection` | EDR/AV coverage and health |
| `patch_management` | Patch compliance percentage |
| `access_control` | User access reviews, MFA, privilege management |
| `backup_verification` | Backup success rate and recovery testing |
| `vulnerability_scan` | Vuln scan results and remediation status |
| `configuration_baseline` | CIS benchmark or hardening compliance |
| `log_monitoring` | SIEM/log collection coverage |
| `incident_response` | IR plan existence and testing |
| `training_completion` | Security awareness training completion rate |
| `policy_acknowledgement` | Policy sign-off records |
| `vendor_assessment` | Third-party risk assessment results |

---

## Scoring Methods

| Method | Description |
|--------|-------------|
| `percentage_coverage` | Score = (covered / total) * 100 |
| `binary` | Score = 100 if pass, 0 if fail |
| `weighted_average` | Score = weighted mean of sub-scores |
| `custom` | Implementation-defined; must document formula |
