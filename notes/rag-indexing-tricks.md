---
title: "Smarter RAG indexes"
type: explainer
line: "Three ways to store documents for RAG so that one search can find a whole document, a broad answer or a precise phrase."
topic: "AI basics"
tags: [rag, indexing, retrieval]
aliases: ["multi-representation indexing", "RAPTOR", "ColBERT", "hierarchical indexing"]
related: []
updated: 2026-10-26
---

# Smarter RAG indexes

_Three ways to store documents for RAG so that one search can find a whole document, a broad answer or a precise phrase._

Plain [RAG](rag.md) splits documents into chunks and [embeds](embeddings-and-vector-search.md) each one. A LangChain engineer's course shows three changes to what gets stored and searched ([freeCodeCamp.org, 1:05:06](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=3906s)).

## Search a summary, return the document

An LLM writes a summary of each document, tuned for retrieval, and the summary is embedded. The full document sits in a separate store. A search finds the summary, and the full document goes to the model. This suits models that can read a whole document at once ([freeCodeCamp.org, 1:06:38](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=3998s), [1:08:13](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4093s)). See [Context window](context-window.md).

## Summaries of summaries

Search usually fetches a few chunks, such as three. The speaker says a high-level question can need information from more than that ([freeCodeCamp.org, 1:13:14](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4394s)). The method called RAPTOR clusters similar documents, summarises each cluster, and repeats until a limit or until one cluster remains. All levels are indexed together, so a broad question matches a high-level summary and a narrow one matches a raw chunk ([freeCodeCamp.org, 1:13:14](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4394s), [1:14:46](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4486s)).

## One vector per word

An embedding squeezes a whole document into one vector. The method called ColBERT keeps a vector for every [Token](token.md) instead. For each token in the question, it finds the most similar token in the document, then adds those scores up ([freeCodeCamp.org, 1:20:53](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4853s), [1:22:27](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4947s)). The speaker reports strong performance, but says the speed needs checking before production ([freeCodeCamp.org, 1:22:27](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=4947s)).
## What these are not

They change how documents are stored. How the question is rewritten is [Better questions for RAG](rag-query-tricks.md).

## Sources

- [Learn RAG From Scratch – Python AI Tutorial from a LangChain Engineer](https://www.youtube.com/watch?v=sVcwVQRHIc8), freeCodeCamp.org, 2024-04-17
