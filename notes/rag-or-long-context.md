---
title: "RAG or a long context?"
type: comparison
line: "Search for the right passages first, or paste everything into a model with a huge context window. What each risks, and which to pick when."
topic: "AI basics"
tags: [rag, context, long-context]
aliases: ["is RAG dead", "RAG vs long context", "needle in a haystack"]
related: []
updated: 2026-10-26
---

# RAG or a long context?

_Search for the right passages first, or paste everything into a model with a huge context window. What each risks, and which to pick when._

Models can now read hundreds or thousands of pages at once, so a LangChain engineer asked in 2024 whether [RAG](rag.md) is dead. The answer: RAG will change, not die ([freeCodeCamp.org, 2:12:06](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=7926s), [2:21:24](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8484s)). These are that engineer's findings.

## Stuff everything in

A test hid facts, called needles, in a 120,000-token [context](context-window.md) and asked GPT-4 to find them ([freeCodeCamp.org, 2:15:13](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8113s)). Three things stood out ([freeCodeCamp.org, 2:16:45](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8205s), [2:18:19](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8299s)):

- More facts to find meant worse results.
- Asking it to reason about the facts did worse than only finding them.
- Facts near the start of the context were missed most.

The speaker warns that no retrieval is guaranteed, and that vendor tests with a single, obvious needle may be too easy ([freeCodeCamp.org, 2:19:51](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8391s)). Stuffing also costs more and is slower. A 100,000-token GPT-4 call was about $1 then ([freeCodeCamp.org, 2:22:56](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8576s)).

You also cannot audit what was retrieved, and it is harder to give different users different access ([freeCodeCamp.org, 2:22:56](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8576s)).

## Search first

A chunk is a small piece of a document, cut so search can return it alone. The speaker says chunk size is picked almost arbitrarily, and picking only precise chunks can lower recall, meaning the search misses some relevant text ([freeCodeCamp.org, 2:21:24](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8484s)).

## Which to pick when

The speaker suggests the middle. Search still decides which document is needed, but return whole documents, not chunks ([freeCodeCamp.org, 2:22:56](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8576s), [2:24:30](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8670s)). Ways to do it: [Smarter RAG indexes](rag-indexing-tricks.md). Keep checks on top ([freeCodeCamp.org, 2:32:15](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=9135s)).

Pick neither extreme: the speaker expects a sweet spot between precise chunks and everything at once ([freeCodeCamp.org, 2:22:56](https://www.youtube.com/watch?v=sVcwVQRHIc8&t=8576s)). The wider choice is in Prompt engineering, RAG or fine-tuning?.

## Sources

- [Learn RAG From Scratch – Python AI Tutorial from a LangChain Engineer](https://www.youtube.com/watch?v=sVcwVQRHIc8), freeCodeCamp.org, 2024-04-17
