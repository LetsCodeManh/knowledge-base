---
title: "Better questions for RAG"
type: explainer
line: "Ways to rewrite, split, route and structure a user's question before the search, so RAG finds the right passages."
topic: "AI basics"
tags: [rag, retrieval, query]
aliases: ["query translation", "multi-query", "HyDE", "step-back prompting", "query routing"]
related: []
updated: 2026-10-26
---

# Better questions for RAG

_Ways to rewrite, split, route and structure a user's question before the search, so RAG finds the right passages._

A user's question is often a poor search query. A LangChain engineer's course on [RAG](rag.md) groups the fixes into three steps before the search: rewrite the question, send it to the right place, and turn it into the search language of that place ([freeCodeCamp.org, 3:06](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=186s)).

## Rewrite the question

A badly worded question lands far from the passage you want in the [embedding](embeddings-and-vector-search.md) space, so the wrong documents come back ([freeCodeCamp.org, 22:14](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=1334s)). Five fixes:

- **Multi-query.** Have a model write several differently worded versions, search with each and merge the unique results ([freeCodeCamp.org, 23:46](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=1426s), [25:21](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=1521s)).
- **RAG fusion.** The same, plus a ranking step that merges the result lists into one ([freeCodeCamp.org, 28:20](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=1700s)).
- **Decomposition.** Split the question into smaller ones. Each answer helps answer the next ([freeCodeCamp.org, 35:30](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=2130s)).
- **Step back.** Also ask a more abstract question, search for both and use both results ([freeCodeCamp.org, 40:32](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=2432s), [43:38](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=2618s)).
- **HyDE.** A question is short and a document is long. So the model writes a made-up answer passage, and that passage is the search ([freeCodeCamp.org, 47:25](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=2845s)).

## Route it

If you keep several stores, such as a vector store, a relational database and a graph database, a router picks one. In logical routing, a model is told what each source holds and chooses. In semantic routing, the question is embedded and matched to the closest prompt ([freeCodeCamp.org, 52:08](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=3128s)).

## Build a structured query

A question like "videos on this topic published after 2024" can become a filter on each document's date, plus a search on its content. The model is given the fields that exist and fills them in ([freeCodeCamp.org, 59:10](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=3550s), [1:00:43](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=3643s)).

Next: [Smarter RAG indexes](rag-indexing-tricks.md) and Self-correcting RAG.

## Sources

- [Learn RAG From Scratch – Python AI Tutorial from a LangChain Engineer](https://www.youtube.com/watch?v=sVcwVQRHIc8), freeCodeCamp.org, 2024-04-17
