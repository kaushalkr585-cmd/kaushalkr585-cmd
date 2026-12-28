<p>
  <picture>
    <source media="(max-width: 899px) and (prefers-color-scheme: dark)" srcset="./dark-small.png">
    <source media="(max-width: 899px)" srcset="./light-small.png">
    <source media="(prefers-color-scheme: dark)" srcset="./dark.png">
    <img src="./light.png" width="100%" alt="Kaushal Kumar — AI Engineer | Backend Developer | Builder">
  </picture>
</p>

I build Python backends for **multi-agent developer tools** and **RAG systems**.

When a model gets an answer wrong, I read the trace before I touch the prompt. Sometimes the paragraph it needed never made it past the reranker.

## NEXARION

Nexarion analyzes GitHub repositories and reviews pull requests. Specialized agents run static checks alongside an LLM review to flag security flaws, performance regressions, code quality issues, and gaps in tests or documentation.

The review engine maps findings to changed lines and merges duplicates across agents. For Python diffs, it can include an AST-based semantic hash in the cache key.

[Source code](https://github.com/kaushalkr585-cmd/NEXARION-Multi-Agent-Code-Review-System) &nbsp;·&nbsp; [Open Nexarion ↗](https://nexarion-4yio.onrender.com/)

## RAGVION

Ragvion is a multi-tenant RAG platform. Teams can ask questions across their documents and inspect the passages behind each answer.

The LangGraph workflow runs dense vector search and sparse BM25 search in parallel. It combines the rankings with Reciprocal Rank Fusion, then reranks the passages with a cross-encoder.

I benchmark fixed, recursive, semantic and agentic chunking strategies. Evaluation runs measure retrieval quality, and traces show how long each stage takes.

[Source code](https://github.com/kaushalkr585-cmd/RAGVION-Multi-Tenant-RAG-Platform) &nbsp;·&nbsp; [Open Ragvion ↗](https://ragvion.in/)

## Stack

**Languages** &nbsp; Python, TypeScript, JavaScript, SQL

**Backend** &nbsp; FastAPI, SQLAlchemy, Pydantic

**AI / ML** &nbsp; LangGraph, FastEmbed, NVIDIA Nemotron, Groq · [ML notebooks](https://github.com/kaushalkr585-cmd/AI-ML)

**Databases & vector search** &nbsp; PostgreSQL, SQLite, Qdrant, BM25

**Frontend** &nbsp; React, Next.js

**Tools & infrastructure** &nbsp; Docker, GitHub Actions, pytest, Langfuse
