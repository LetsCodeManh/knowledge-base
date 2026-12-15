---
title: "RAG"
type: explainer
line: "RAG looks up the right passages in your documents first and adds them to the prompt, so the model answers from facts it was never trained on."
topic: "AI basics"
tags: [rag, retrieval, search, agent]
aliases: ["RAG", "agentic RAG", "keyword search"]
related: []
updated: 2026-10-27
---

# RAG

_RAG looks up the right passages in your documents first and adds them to the prompt, so the model answers from facts it was never trained on._

RAG (retrieval augmented generation) searches your documents for the passages that matter, adds them to the prompt, and only then asks the model to answer. Retrieval is the search, augmenting is the adding, generation is the answer ([freeCodeCamp.org, 2:41](https://www.youtube.com/watch?v=I7_WXKhyGms&t=161s)).

## Why it exists

A model only knows what it learned in training, so it knows neither today's news nor your documents ([IBM Technology, 3:17](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=197s), [4:20](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=260s)). Asked about a company's home office policy, it would give a generic answer ([freeCodeCamp.org, 1:50](https://www.youtube.com/watch?v=I7_WXKhyGms&t=110s)). RAG gives it a kind of outside memory. It can cite sources and use new information without retraining ([IBM Technology, 4:30](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=270s)). In its simplest form you look the answer up yourself and paste it in. Real systems automate this with a searchable vector database and a pipeline that prepares the data ([KodeKloud, 0:00](https://www.youtube.com/watch?v=qxr7ovnDBHg&t=0s)).

## How the search got better

- **Keyword search** asks where a word appears and ranks documents with scores such as TF-IDF or BM25. It treats words as symbols ([IBM Technology, 0:00](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=0s), [1:06](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=66s)). So "work from home" misses a policy titled "home office" ([freeCodeCamp.org, 16:10](https://www.youtube.com/watch?v=I7_WXKhyGms&t=970s)).
- **Semantic search** turns text into numbers that carry meaning, so "espresso" lands near "coffee" ([IBM Technology, 1:40](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=100s)). See [Embeddings and vector search](embeddings-and-vector-search.md).
- **Hybrid search** joins the two ([IBM Technology, 2:38](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=158s)).

Early RAG was a straight line: documents embedded ahead of time, retrieved once, handed to the model. Later versions added rerankers to reorder results and rewrote queries to find more ([IBM Technology, 5:26](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=326s)). Documents are also split into chunks first, so a question returns a focused section, not a whole handbook ([freeCodeCamp.org, 39:21](https://www.youtube.com/watch?v=I7_WXKhyGms&t=2361s)). Sizes: [Embeddings and vector search](embeddings-and-vector-search.md#chunk-size-matters).

## Agentic RAG

The pipeline was still fixed ([IBM Technology, 6:18](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=378s)). In agentic RAG an [agent](ai-agent.md) decides whether to retrieve, where to search, what to ask and when it has enough ([IBM Technology, 6:41](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=401s)). Retrieval becomes a tool the agent uses while it reasons ([IBM Technology, 7:42](https://www.youtube.com/watch?v=JB2P5Gk23VI&t=462s)).

## Act or recall

An IBM explainer asks whether your AI is meant to act or to recall. An agent development kit (ADK) suits an AI that does multi-step tasks, calls tools and follows rules, and its behavior is consistent. RAG suits answers that must come from your documents, such as manuals, policies or technical documentation ([IBM Technology, 1:10](https://www.youtube.com/watch?v=7HSSR1n8dgc&t=70s), [3:23](https://www.youtube.com/watch?v=7HSSR1n8dgc&t=203s)). Most real systems use both: the ADK handles the task flow and RAG brings accurate information from the documents ([IBM Technology, 4:29](https://www.youtube.com/watch?v=7HSSR1n8dgc&t=269s)).

## What you tune

A KodeKloud video names three choices: the chunking (size and overlap), the embedding model, and the retrieval
rules, such as how similar a match must be and which filters apply. They say setup differs from one set of documents to
another ([KodeKloud, 3:56](https://www.youtube.com/watch?v=_HQ2H_0Ayy0&t=236s)).

## What it is not

- **Not the answer to everything.** One course calls treating RAG as the fix for every problem a common mistake ([freeCodeCamp.org, 2:41](https://www.youtube.com/watch?v=I7_WXKhyGms&t=161s)).
- **Not fine-tuning.** Fine-tuning suits a stable style. For facts that change it means costly retraining and no citations ([freeCodeCamp.org, 7:30](https://www.youtube.com/watch?v=I7_WXKhyGms&t=450s)). The choice: Prompt engineering, RAG or fine-tuning?.

Going deeper: [Better questions for RAG](rag-query-tricks.md), [Smarter RAG indexes](rag-indexing-tricks.md), [Self-correcting RAG](self-correcting-rag.md) and [RAG or a long context?](rag-or-long-context.md). Another kind of lookup: Graph memory. RAG as a memory baseline: [Raw-RAG](raw-rag.md).

## Sources

- [RAG & MCP Fundamentals – A Hands-On Crash Course](https://www.youtube.com/watch?v=I7_WXKhyGms), freeCodeCamp.org, 2026-01-22
- [RAG's Evolution: From Simple Retrieval to Agentic AI](https://www.youtube.com/watch?v=JB2P5Gk23VI), IBM Technology, 2026-05-05
- [The simplest RAG explanation ever 💡](https://www.youtube.com/watch?v=qxr7ovnDBHg), KodeKloud, 2025-10-10
- [ADK vs RAG: How to Choose the Right AI Stack](https://www.youtube.com/watch?v=7HSSR1n8dgc), IBM Technology, 2026-04-21
- [RAG Explained For Beginners](https://www.youtube.com/watch?v=_HQ2H_0Ayy0), KodeKloud, 2025-08-13
