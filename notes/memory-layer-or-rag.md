---
title: "Memory layer or RAG"
type: comparison
line: "RAG fetches passages from documents and starts cold each time. A memory layer keeps facts about a person and replaces old ones. Which to use when."
topic: "AI basics"
tags: [memory, rag, retrieval, agent]
aliases: ["memory vs RAG"]
related: []
updated: 2026-10-27
---

# Memory layer or RAG

_RAG fetches passages from documents and starts cold each time. A memory layer keeps facts about a person and replaces old ones. Which to use when._

[RAG](rag.md) answers from documents. A memory layer answers from what it has learned about one person. Supermemory, an open project, makes the case ([Supermemory, How memory works under the hood](https://github.com/supermemoryai/supermemory#:~:text=How%20memory%20works%20under%20the%20hood)).

## The difference

- **RAG** fetches chunks of documents. It keeps no state, and everyone gets the same results ([Supermemory, How memory works under the hood](https://github.com/supermemoryai/supermemory#:~:text=How%20memory%20works%20under%20the%20hood)).
- **A memory layer** extracts facts about a user over time. It knows that "I just moved to SF" replaces "I live in NYC" ([Supermemory, How memory works under the hood](https://github.com/supermemoryai/supermemory#:~:text=How%20memory%20works%20under%20the%20hood)).
- **Forgetting.** A temporary fact such as an exam tomorrow expires once the date passes ([Supermemory, How memory works under the hood](https://github.com/supermemoryai/supermemory#:~:text=How%20memory%20works%20under%20the%20hood)).

A new session starts with nothing. A memory system saves what the agent learned and reloads it next time ([Matt Pocock, Memory system](https://github.com/mattpocock/dictionary-of-ai-coding#:~:text=Memory%20system)). See How a chat remembers. Also: Graph memory.

## What Supermemory adds

- A profile per user: stable facts plus recent activity, returned in one call of about 50 milliseconds, to put in the system prompt ([Supermemory, User profiles](https://github.com/supermemoryai/supermemory#:~:text=User%20profiles)).
- Hybrid search, which runs RAG and memory in one query ([Supermemory, Search modes](https://github.com/supermemoryai/supermemory#:~:text=Search%20modes)).
- Plugins for tools such as Claude Code and Cursor ([Supermemory, Supermemory Plugins](https://github.com/supermemoryai/supermemory#:~:text=Supermemory%20Plugins)), and an MCP server ([Supermemory, MCP](https://github.com/supermemoryai/supermemory#:~:text=MCP)).
- It can run on your own machine: see Supermemory ([Supermemory, Supermemory local — run it yourself](https://github.com/supermemoryai/supermemory#:~:text=Supermemory%20local%20%E2%80%94%20run%20it%20yourself)).

Its claims are its own. It says it ranks first on three memory benchmarks and reaches 95% recall while adding about 720 tokens of context ([Supermemory, Benchmarks](https://github.com/supermemoryai/supermemory#:~:text=Benchmarks)). No outside test is cited. A separate study found plain search over raw chat history (Raw-RAG) beat most agent memory systems ([Zhengye Bao et al., Is Complex Agentic Memory Always Needed?](https://arxiv.org/html/2610.30755#:~:text=Is%20Complex%20Agentic%20Memory%20Always%20Needed%3F)).

**Careful:** the install line pipes a downloaded script into your shell. Read the script before you run it.

## Which to pick when

- **The answer lives in documents** (manuals, policies, technical documents): RAG ([IBM Technology, 1:10](https://www.youtube.com/watch?v=7HSSR1n8dgc&t=70s), [3:23](https://www.youtube.com/watch?v=7HSSR1n8dgc&t=203s)).
- **The answer is about a person and changes over time** (preferences, a move): a memory layer ([Supermemory, How memory works under the hood](https://github.com/supermemoryai/supermemory#:~:text=How%20memory%20works%20under%20the%20hood)).
- **Both:** the project runs both by default ([Supermemory, How memory works under the hood](https://github.com/supermemoryai/supermemory#:~:text=How%20memory%20works%20under%20the%20hood)).
- **A small personal setup:** files that a memory system reloads each session are the simple form ([Matt Pocock, Memory system](https://github.com/mattpocock/dictionary-of-ai-coding#:~:text=Memory%20system)).

## Sources

- [Use Supermemory](https://github.com/supermemoryai/supermemory), Supermemory, 2026-10-27
- [AI Coding Dictionary](https://github.com/mattpocock/dictionary-of-ai-coding), Matt Pocock, 2026-09-24
- [Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought](https://arxiv.org/html/2610.30755), Zhengye Bao et al., 2026-10-22
- [ADK vs RAG: How to Choose the Right AI Stack](https://www.youtube.com/watch?v=7HSSR1n8dgc), IBM Technology, 2026-04-21
