# CMMC Level 2 Example

!!! note "Coming Soon"
    Full CMMC Level 2 examples are in progress. [Contribute](../contributing.md) to speed this up.

---

## Access Control (AC.2.006)

```json
{
  "aces_version": "0.1",
  "id": "ev_01JNKCMMC001",
  "collected_at": "2026-03-22T00:00:00Z",
  "source": {
    "tool": "Azure Active Directory",
    "tool_version": "2.0",
    "tenant_id": "acme-corp"
  },
  "evidence_type": "access_control",
  "description": "MFA enforced for 100% of user accounts",
  "result": "pass",
  "control_mappings": [
    { "framework": "cmmc-level2", "control": "AC.2.006" },
    { "framework": "cis-v8",      "control": "6.3" }
  ],
  "score": {
    "value": 100,
    "max": 100,
    "method": "binary"
  }
}
```
