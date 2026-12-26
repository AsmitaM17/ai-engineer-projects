# Records Assistant

![Status](https://img.shields.io/badge/status-working%20on%20it-orange)

## Problem
Checking records means navigating forms, and a chatbot must never show data a user is not allowed to see.

## Planned solution
A model calls tools on the records API, and the backend checks the user's role on every call.

```mermaid
flowchart LR
  U["User asks"] --> M["Model picks a tool"] --> C["Backend checks role"] --> A["Answer"]
```

**Planned stack:** Function calling, MCP, Flask, role-based access

**Value to an organisation:** Self-service answers for staff without giving anyone extra access.

> I am working on this. There is no code here yet, and no results are claimed.

[Back to all projects](../../README.md)
