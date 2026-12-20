# AFA Studio | Engineering overview

[← Back to profile](README.md)

**Problem:** Understanding unfamiliar repositories requires tracing business rules, workflows and cross-file relationships. AFA Studio is designed to support that functional-analysis task with evidence-grounded AI responses.

**My role:** Independently designed and developed the end-to-end platform, from interfaces and services to repository indexing, a custom RAG pipeline, code relationship analysis, conversational AI, role-based access and report generation.

## Conceptual system view

The high-level diagram illustrates the approved design; it is not a verified deployment diagram or a disclosure of configuration, network topology or source code.

```mermaid
flowchart TD
  Q["Analyst or developer question"] --> R["Hybrid retrieval"]
  S["Public repository"] --> I["Repository indexing and static analysis"]
  I --> E["Embeddings and code relationships"]
  E --> V["PostgreSQL / pgvector"]
  V --> R
  R --> M["Local model via Ollama"]
  M --> A["Context-aware answer with source citations"]
  A --> H["Human review"]
```

### Core engineering choices

- Repository indexing provides searchable source material and code relationships.
- Hybrid retrieval combines relevance signals rather than relying solely on a natural-language match.
- Source citations support traceability, though a citation does not itself establish correctness.
- Local model inference is part of the architecture; the surrounding data flows still require review.
- Report generation supports functional-analysis workflows.

**Technologies:** React, FastAPI, Python, Ollama, Qwen2.5-Coder, BGE-M3, PostgreSQL, pgvector, static code analysis.

## Status

Functional MVP developed and tested; integration revalidation is underway. Currently supports public GitHub and GitLab repositories. Support for private repositories and additional multi-language analysis is planned, not presented as completed. No public repository link is included without separate approval.

**What to validate next:** Representative question sets, source-citation accuracy, retrieval coverage, end-to-end integration behavior and safe input handling. These are proposed evaluation areas, not reported results.
