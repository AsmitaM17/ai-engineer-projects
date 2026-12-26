# AI Cost Monitor

![Status](https://img.shields.io/badge/status-working%20on%20it-orange)

## Problem
AI costs can rise without warning, and nobody sees which feature caused it.

## Planned solution
A gateway that records tokens, cost and latency per request, with budgets and model routing.

```mermaid
flowchart LR
  A["App"] --> G["Gateway"] --> M["Model"]
  G --> D["Cost and latency report"]
```

**Planned stack:** FastAPI, model routing, tracing

**Value to an organisation:** Teams can control and explain what they spend on AI.

> I am working on this. There is no code here yet, and no results are claimed.

[Back to all projects](../../README.md)
