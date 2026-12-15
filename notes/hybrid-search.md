---
title: "Hybrid search"
type: explainer
line: "Search that runs keyword search and meaning search side by side, then merges their two rankings into one list, so you get the exact word and the close idea."
topic: "AI basics"
tags: [rag, search, retrieval]
aliases: ["hybrid retrieval", "RRF", "reciprocal rank fusion"]
related: []
updated: 2026-11-09
---

# Hybrid search

_Search that runs keyword search and meaning search side by side, then merges their two rankings into one list, so you get the exact word and the close idea._

Hybrid search asks two kinds of search the same question and merges their answers into one ranked list. A creator teaches it in a lab on a [RAG](rag.md) agent ([Annie Wang, 38:34](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2314s)).

## The two searches

- **Keyword search** looks for the exact words in the text ([Annie Wang, 38:34](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2314s)).
- **Semantic search** turns text into numbers that carry meaning, then ranks by distance. A smaller distance means a closer meaning. In their demo, a search for "medic" ranks "medical training" first, and "leadership" lower ([Annie Wang, 27:38](https://www.youtube.com/watch?v=29XY3rW6AAE&t=1658s)). More on the numbers: [Embeddings and vector search](embeddings-and-vector-search.md).

## Why you want both

Say you search for medical skills in the mountains. You want results that are close to "medical skills" in meaning, and you also want the exact word "mountain" ([Annie Wang, 38:34](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2314s)). Keyword search finds the exact word, and semantic search finds the close meaning ([Annie Wang, 38:34](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2314s)).

## How they merge

Each search gives its own ranking. A fusion score then combines the two rankings into a new ranking, so the top results are a good match for both ([Annie Wang, 39:23](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2363s)). The video's title names the method RRF.

## What it is not

It is not Graph RAG. Graph RAG adds the links around a match, such as who has a skill ([Annie Wang, 34:22](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2062s)). Hybrid search mixes two ways to find text ([Annie Wang, 38:34](https://www.youtube.com/watch?v=29XY3rW6AAE&t=2314s)).

## My take

On my own bench (9 Nov 2026, 80 questions, a 16 GB Mac, all local), plain embeddinggemma stays my everyday search: the right note first 85% of the time, in 0.05 s. Adding keyword search put it in the top 5 99% of the time but didn't improve the top hit, and took 0.2 s. A small reranker on top got 91%, but it takes 4 s, and 80 questions can't prove the gain. Fine-tuning the embedding model on my notes made it worse.

## Sources

- [Build a Graph RAG AI Agent (Hybrid Search + RRF) | Google ADK + Gemini + Spanner](https://www.youtube.com/watch?v=29XY3rW6AAE), Annie Wang, 2026-02-17
