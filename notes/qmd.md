---
title: "QMD"
type: explainer
line: "A command-line search engine for your markdown notes. It runs keyword, meaning and reranked search on your own computer, and plugs into Claude Code."
topic: "AI basics"
tags: [qmd, search, rag, embeddings, mcp, local]
aliases: ["query markup documents", "tobi qmd"]
related: []
updated: 2026-11-08
---

# QMD

_A command-line search engine for your markdown notes. It runs keyword, meaning and reranked search on your own computer, and plugs into Claude Code._

QMD is an on-device search engine for markdown notes, meeting transcripts and docs. Its README says it combines BM25 full-text search, vector semantic search ([Embeddings and vector search](embeddings-and-vector-search.md)) and LLM re-ranking, all running locally ([Tobi Lütke, QMD - Query Markup Documents](https://github.com/tobi/qmd#:~:text=QMD%20%2D%20Query%20Markup%20Documents)). BM25 scores documents by the words they contain. See [RAG](rag.md) and [Hybrid search](hybrid-search.md).

## Three ways to search

- `qmd search`: fast keyword search ([Tobi Lütke, Search across everything](https://github.com/tobi/qmd#:~:text=Search%20across%20everything)).
- `qmd vsearch`: semantic search, by meaning ([Tobi Lütke, Search across everything](https://github.com/tobi/qmd#:~:text=Search%20across%20everything)).
- `qmd query`: hybrid search with reranking, which the README marks as best quality ([Tobi Lütke, Search across everything](https://github.com/tobi/qmd#:~:text=Search%20across%20everything)).

In `query`, a model first expands your question. The keyword and vector results are fused, then a reranker, a model that reorders the best candidates, sorts them ([Tobi Lütke, QMD - Query Markup Documents](https://github.com/tobi/qmd#:~:text=QMD%20%2D%20Query%20Markup%20Documents)).

## What runs on your machine

- **Models.** It uses three local GGUF models, a file format for running a model on your own computer. They cover embeddings, reranking and query expansion, are about 2 GB together, and download from HuggingFace on first use ([Tobi Lütke, GGUF Models (via node-llama-cpp](https://github.com/tobi/qmd#:~:text=GGUF%20Models%20%28via%20node%2Dllama%2Dcpp))). The default embedding model is embeddinggemma ([Tobi Lütke, GGUF Models (via node-llama-cpp](https://github.com/tobi/qmd#:~:text=GGUF%20Models%20%28via%20node%2Dllama%2Dcpp))). More: [Embeddings and vector search](embeddings-and-vector-search.md#small-embedding-models-to-run-yourself).
- **Index.** It is one SQLite file, `~/.cache/qmd/index.sqlite` ([Tobi Lütke, Data Storage](https://github.com/tobi/qmd#:~:text=Data%20Storage)).
- **Keeping it current.** `qmd update` re-indexes all collections ([Tobi Lütke, Re-index all collections. If a collection has a configured update command](https://github.com/tobi/qmd#:~:text=Re%2Dindex%20all%20collections.%20If%20a%20collection%20has%20a%20configured%20update%20command)). `qmd embed` makes the vectors, in chunks of 900 tokens with 15% overlap ([Tobi Lütke, Generate Vector Embeddings](https://github.com/tobi/qmd#:~:text=Generate%20Vector%20Embeddings)).

## Set up

The README installs it with npm, or with bun ([Tobi Lütke, Install globally (Node or Bun](https://github.com/tobi/qmd#:~:text=Install%20globally%20%28Node%20or%20Bun))):

```bash
npm install -g @tobilu/qmd
```

It needs Node.js 22 or newer. On macOS it also needs Homebrew SQLite, from `brew install sqlite` ([Tobi Lütke, System Requirements](https://github.com/tobi/qmd#:~:text=System%20Requirements)).

For [Claude Code](claude-code.md), install the plugin with `claude plugin marketplace add tobi/qmd` and `claude plugin install qmd@qmd`. The README also gives an MCP server, started with `qmd mcp` ([Tobi Lütke, MCP Server](https://github.com/tobi/qmd#:~:text=MCP%20Server)).

**Careful:** the MCP server over HTTP has no login. The README says its endpoints are unauthenticated, so put your own auth in front of any server reachable from other machines ([Tobi Lütke, Origin and Host validation](https://github.com/tobi/qmd#:~:text=Origin%20and%20Host%20validation)).

## What it is not

It is not a memory layer ([Memory layer or RAG](memory-layer-or-rag.md)). QMD searches the collections you add ([Tobi Lütke, Create collections for your notes](https://github.com/tobi/qmd#:~:text=Create%20collections%20for%20your%20notes), docs, and meeting transcripts). For search without an index, see [Agentic search or vector index](agentic-search-or-vector-index.md). To build a tiny version yourself, see [RAG from scratch](rag-from-scratch.md).

## Sources

- [QMD - Query Markup Documents](https://github.com/tobi/qmd), Tobi Lütke, 2026-11-08
