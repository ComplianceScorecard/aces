# SOC 2 Example

!!! note "Coming Soon"
    Full SOC 2 examples are in progress. [Contribute](../contributing.md) to speed this up.

---

## Availability (CC7.1)

```json
{
  "aces_version": "0.1",
  "id": "ev_01JNKSOC2001",
  "collected_at": "2026-03-22T00:00:00Z",
  "source": {
    "tool": "Datadog",
    "tool_version": "7.x",
    "tenant_id": "acme-corp"
  },
  "evidence_type": "log_monitoring",
  "description": "99.95% uptime over trailing 90 days, monitoring active",
  "result": "pass",
  "control_mappings": [
    { "framework": "soc-2", "control": "CC7.1" }
  ],
  "score": {
    "value": 100,
    "max": 100,
    "method": "binary"
  }
}
```
