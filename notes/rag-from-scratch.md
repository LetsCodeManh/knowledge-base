---
title: "RAG from scratch"
type: guide
line: "Build a small RAG in plain Python under 50 lines, with Ollama running the models and no vector database. Five steps, then what production adds."
topic: "AI basics"
tags: [rag, python, ollama, embeddings, tutorial]
aliases: ["rag in 50 lines", "build rag in python"]
related: []
updated: 2026-11-08
---

# RAG from scratch

_Build a small RAG in plain Python under 50 lines, with Ollama running the models and no vector database. Five steps, then what production adds._

A Python teacher builds [RAG](rag.md) in under 50 lines of plain Python: no framework, no vector database, and models that run on your own computer through [Ollama](ollama.md) ([Tech With Tim, 0:00](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=0s)). For what RAG is, see [RAG](rag.md). For what an embedding is, see [Embeddings and vector search](embeddings-and-vector-search.md).

## Steps

1. **Models.** You need two. An embedding model, nomic-embed-text at 274 MB, turns text into numbers. A chat model, which they say is Qwen 3 4B instruct at about 2.5 GB, writes the answers ([Tech With Tim, 4:49](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=289s)). Install Ollama, then pull both ([Tech With Tim, 6:01](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=361s)).
2. **Chunk.** Put your documents in `.md` files. The code reads each file and splits it on blank lines, so one paragraph is one chunk ([Tech With Tim, 13:15](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=795s), [15:36](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=936s)). Their sample handbook gives 11 chunks ([Tech With Tim, 14:47](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=887s)).
3. **Embed.** The code sends the whole list of chunks to Ollama's embed endpoint in one call, and keeps the vectors as numpy arrays ([Tech With Tim, 11:07](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=667s), [17:40](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=1060s)).
4. **Search.** Embed the question with the same model. Cosine similarity then finds the closest chunks, here the top 3 ([Tech With Tim, 18:32](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=1112s), [20:05](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=1205s), [23:52](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=1432s)).
5. **Ask.** The prompt says to answer using only the context below. The context is the chunks found, followed by the question ([Tech With Tim, 21:47](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=1307s)).

If you cannot run the models, they say a hosted provider works instead ([Tech With Tim, 4:49](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=289s)).

## What production adds

They say real systems add more, among them ([Tech With Tim, 25:13](https://www.youtube.com/watch?v=f9uAG3AQGWM&t=1513s)):

- A vector database such as PG vector or Chroma, so chunks are not embedded again each run.
- Smarter chunking, such as overlapping pieces, so tables and code are not cut in half.
- Reranking, a second model that re-sorts the top results.
- Evals, a set of test questions that shows whether a change helps.

For a ready-made local search tool, see [QMD](qmd.md).

## Sources

- [How to Build RAG From Scratch in 50 Lines of Python - Full Tutorial](https://www.youtube.com/watch?v=f9uAG3AQGWM), Tech With Tim, 2026-10-30
