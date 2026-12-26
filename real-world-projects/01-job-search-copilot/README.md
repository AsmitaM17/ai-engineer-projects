# Job Search Copilot

![Status](https://img.shields.io/badge/status-working%20on%20it-orange)

## Problem
Applications get lost, follow-ups get missed, and it is hard to see which skills a job asks for that a resume does not show.

## Planned solution
Match a pasted job description against a resume with embeddings, list the missing skills, and track each application.

```mermaid
flowchart LR
  J["Job description"] --> M["Match with resume"] --> G["Skill gaps"] --> T["Tracker"]
```

**Planned stack:** Embeddings, structured LLM output, SQLite

**Value to an organisation:** Recruiting teams can screen resumes faster and show candidates their skill gaps.

> I am working on this. There is no code here yet, and no results are claimed.

[Back to all projects](../../README.md)
