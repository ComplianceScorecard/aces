# Specification Overview

!!! warning "Draft v0.1"
    This page is in draft. Content may change before v1.0.

---


The ACES specification is organized into five interconnected components.

---

## Components

| Component | Description | Status |
|-----------|-------------|--------|
| [Core Concepts](core-concepts.md) | Vocabulary, design principles, and mental model | Draft |
| [Evidence Schema](evidence-schema.md) | JSON schema for evidence objects and packages | Draft |
| [Control Mapping](control-mapping.md) | Linking evidence to framework controls | Draft |
| [Scoring Model](scoring-model.md) | How compliance scores are calculated | Draft |
| [MCP Protocol](mcp-protocol.md) | AI-native query and reasoning interface | Planning |

---

## Design Principles

1. **Machine-readable first** — every part of the spec produces valid, parseable output
2. **Framework agnostic** — evidence objects are not tied to any single compliance framework
3. **Auditor friendly** — outputs are explainable and traceable to source
4. **Incrementally adoptable** — implement one component at a time
5. **MCP native** — designed from the ground up to work with AI reasoning systems
