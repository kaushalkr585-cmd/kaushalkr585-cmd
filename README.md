<p>
  <picture>
    <source media="(max-width: 899px) and (prefers-color-scheme: dark)" srcset="./dark-small.png">
    <source media="(max-width: 899px)" srcset="./light-small.png">
    <source media="(prefers-color-scheme: dark)" srcset="./dark.png">
    <img src="./light.png" width="100%" alt="Kaushal Kumar — AI Engineer | Backend Developer | Builder">
  </picture>
</p>

Hi, I'm Kaushal.

I work on Python backends and AI applications, mostly around multi-agent systems, RAG, and developer tools. I built Nexarion and Ragvion to work through these areas beyond tutorials and small experiments.

## Projects

### Nexarion

Nexarion reviews GitHub pull requests using specialized agents. It combines static checks with LLM-based analysis to identify issues related to security, performance, code quality, testing, and documentation.

The review engine maps findings to changed lines and merges duplicates across agents. For Python diffs, it can include an AST-based semantic hash in the cache key.

[Source](https://github.com/kaushalkr585-cmd/NEXARION-Multi-Agent-Code-Review-System) · [Live](https://nexarion-4yio.onrender.com/)

### Ragvion

Ragvion lets multiple tenants upload documents, ask questions across them, and inspect the passages behind each answer.

Its retrieval pipeline runs vector search and BM25 in parallel inside a LangGraph workflow, merges the results with Reciprocal Rank Fusion, and reranks the retrieved passages using a cross-encoder. I also benchmark fixed, recursive, semantic, and agentic chunking strategies, evaluate retrieval quality, and trace how long each stage takes.

[Source](https://github.com/kaushalkr585-cmd/RAGVION-Multi-Tenant-RAG-Platform) · [Live](https://ragvion.in/)

## Stack

- **Languages:** Python, TypeScript, JavaScript, SQL
- **Backend:** FastAPI, SQLAlchemy, Pydantic
- **AI and ML:** LangGraph, FastEmbed, NVIDIA Nemotron, Groq ([ML notebooks](https://github.com/kaushalkr585-cmd/AI-ML))
- **Databases and search:** PostgreSQL, SQLite, Qdrant, BM25
- **Frontend:** React, Next.js
- **Tools:** Docker, GitHub Actions, pytest, Langfuse

## Video editing

Outside software development, I also work on video editing and motion graphics. It's a different kind of problem-solving, and I enjoy both.

Portfolio: [editing-portfolio-client.vercel.app](https://editing-portfolio-client.vercel.app/)
