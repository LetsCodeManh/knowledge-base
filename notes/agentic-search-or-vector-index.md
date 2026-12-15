---
title: "Agentic search or vector index"
type: comparison
line: "When an agent can search with grep and when a vector index pays off: Claude Code's team on code, and IBM's four-level rule for any workload."
topic: "AI basics"
tags: [rag, agentic-search, claude-code, retrieval, code]
aliases: ["agentic search", "grep or rag"]
related: []
updated: 2026-11-08
---

# Agentic search or vector index

_When an agent can search with grep and when a vector index pays off: Claude Code's team on code, and IBM's four-level rule for any workload._

A [Claude Code](claude-code.md) engineer at Anthropic says the team began with a [vector index](embeddings-and-vector-search.md) of the code. They moved to agentic search, where an [agent](ai-agent.md) searches with ordinary tools such as glob and grep ([Latent Space, 47:54](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2874s), [48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)). This is code, one team, and no published benchmark. IBM's video gives a general view: climb to a vector index only when the workload needs it ([IBM Technology, 1:15](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=75s)).

## The two ways

- **A vector index** ([RAG](rag.md)) is built ahead of time. The engineer names an indexing step it needs ([Latent Space, 48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)). For a local one over notes, see [QMD](qmd.md).
- **Agentic search** has no index. The agent runs glob and grep ([Latent Space, 48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)). IBM's video adds that an agent can search, read, refine and repeat ([IBM Technology, 2:01](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=121s)).

## Why Claude Code's team chose agentic search

Very early versions used ready-made RAG ([Latent Space, 47:54](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2874s)). Their reasons:

- **It did better, "by a lot".** Asked for a benchmark, they said "mostly vibes" ([Latent Space, 47:54](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2874s)).
- **The index drifts.** The code changes and the index falls out of sync ([Latent Space, 48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)).
- **Security.** They did not want to upload a sensitive code base to a third party ([Latent Space, 48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)).
- **The price.** It costs latency and [tokens](token.md), with no security downside ([Latent Space, 48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)).

## IBM's four levels

IBM's levels, from the bottom ([IBM Technology, 1:15](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=75s), [4:29](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=269s)):

1. No retrieval: paste everything into the prompt. It says a bloated prompt can make a model do worse than retrieving the relevant parts ([IBM Technology, 5:27](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=327s)).
2. Keyword search, such as grep.
3. A vector index inside a database that already runs. It names the cost of embeddings: embed each document and each query, and all again when the model changes ([IBM Technology, 3:33](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=213s)).
4. A dedicated vector database, which it says pays off at many millions of vectors ([IBM Technology, 7:22](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=442s), [9:21](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=561s)).

Grep fails on the semantic gap. A user asks "how do I reset my password?" and the ticket is called "credentials loop after update". They share no word, so grep finds nothing, while embeddings put them close ([IBM Technology, 6:20](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=380s)).

## Which to pick when

IBM's video says to ask two questions: is vector search needed, and if so, is a dedicated database needed ([IBM Technology, 8:18](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=498s)). If the text fits in the prompt, paste it. If grep can find it, use grep. If the semantic gap is a problem, build a vector index ([IBM Technology, 8:18](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=498s), [9:21](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=561s)).

Both are interpretations from one creator each, with no test behind them. They do not contradict: one case against a general rule. The engineer's case, code that changes, is where a stale index hurts ([Latent Space, 48:44](https://www.youtube.com/watch?v=zDmW5hJPsvQ&t=2924s)). IBM's rule is the general one, so it is the better guide for notes and documents ([IBM Technology, 8:18](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=498s)).

See [Raw-RAG](raw-rag.md) for a study of plain search over chat history.

## What changed

- 2026-11-05 · big: the advice for notes and documents went from open to a rule.
  Was: the one source did not compare the two for them, so the question was open. Now: IBM's video says to use grep when it can find the text, and a vector index when the semantic gap might be a problem ([IBM Technology, 8:18](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=498s), [9:21](https://www.youtube.com/watch?v=rXFV1ivDe6c&t=561s)).

## Sources

- [Claude Code: Anthropic's CLI Agent](https://www.youtube.com/watch?v=zDmW5hJPsvQ), Latent Space, 2025-05-07
- [Are Vector Databases Still Needed? RAG, AI Agents & Search](https://www.youtube.com/watch?v=rXFV1ivDe6c), IBM Technology, 2026-11-05
