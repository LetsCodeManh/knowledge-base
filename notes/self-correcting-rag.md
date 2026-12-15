---
title: "Self-correcting RAG"
type: explainer
line: "RAG that checks its own work: it grades the passages it found, falls back to a web search, and checks the answer before returning it."
topic: "AI basics"
tags: [rag, retrieval, evaluation]
aliases: ["corrective RAG", "CRAG", "adaptive RAG", "active RAG", "self-RAG"]
related: []
updated: 2026-11-01
---

# Self-correcting RAG

_RAG that checks its own work: it grades the passages it found, falls back to a web search, and checks the answer before returning it._

Self-correcting [RAG](rag.md) checks its own work: it grades each passage (a piece of text) it found and searches the web when none is good ([freeCodeCamp.org, 1:28:07](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=5287s)). A fuller version also checks the answer before it returns it ([freeCodeCamp.org, 1:45:43](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=6343s)). A LangChain engineer's course calls this active RAG ([freeCodeCamp.org, 1:26:32](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=5192s)).

Basic RAG is a straight line: search, then answer. The course asks what happens when the passages are bad, and builds a loop with checks ([freeCodeCamp.org, 1:26:32](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=5192s)).

## Corrective RAG

The steps are fixed, and a model grades the passages ([freeCodeCamp.org, 1:28:07](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=5287s)):

1. Search and grade each passage for relevance.
2. If at least one passage is relevant, answer.
3. If none is, search the web and answer from that ([freeCodeCamp.org, 1:29:42](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=5382s)).

## Adaptive RAG

This adds a front door and more checks. A router sends the question to the vector store (the [search index](embeddings-and-vector-search.md) of your documents), to web search, or straight to the model. After the answer, one check looks for [Hallucination](hallucination.md) and another asks whether it answers the question ([freeCodeCamp.org, 1:45:43](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=6343s), [1:47:15](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=6435s)). If the retrieved passages are not relevant, it falls back to web search ([freeCodeCamp.org, 1:47:15](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=6435s)).

## The cost

Each check takes time. The speaker's answer is to use very fast models for the easy grading and to allow only one loop ([freeCodeCamp.org, 2:29:09](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8949s)).

## What it is not

The model chooses between steps, but the speaker has you specify every transition that is allowed ([freeCodeCamp.org, 1:28:07](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=5287s)). For a model that decides for itself, see [RAG](rag.md#agentic-rag).

## Sources

- [Learn RAG From Scratch – Python AI Tutorial from a LangChain Engineer](https://www.youtube.com/watch?v=sVcwVQRHIc8), freeCodeCamp.org, 2024-04-17
