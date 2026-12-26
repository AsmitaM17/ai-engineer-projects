# Study Doubt Assistant

![Status](https://img.shields.io/badge/status-working%20on%20it-orange)

## Problem
Answers are scattered across notes and PDFs, and general chatbots do not show their sources.

## Planned solution
Retrieval-augmented generation over my own notes, answering with sources and scored on a test set.

```mermaid
flowchart LR
  Q["Question"] --> R["Find passages"] --> L["LLM answers"] --> S["Answer with sources"]
```

**Planned stack:** RAG, ChromaDB, Ollama, evaluation

**Value to an organisation:** The same pattern is an internal knowledge assistant for onboarding and policy questions.

> I am working on this. There is no code here yet, and no results are claimed.

[Back to all projects](../../README.md)
