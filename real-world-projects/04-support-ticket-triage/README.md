# Support Ticket Triage

![Status](https://img.shields.io/badge/status-working%20on%20it-orange)

## Problem
Support messages are sorted by hand, so urgent ones wait behind routine ones.

## Planned solution
Classify each message by category and urgency, and send low-confidence cases to a person.

```mermaid
flowchart LR
  T["Ticket"] --> C["Classify"] --> D{"Confident?"} -- Yes --> R["Route"]
  D -- No --> H["Human review"]
```

**Planned stack:** LLM classification, routing rules, human review

**Value to an organisation:** Faster first response on urgent tickets.

> I am working on this. There is no code here yet, and no results are claimed.

[Back to all projects](../../README.md)
