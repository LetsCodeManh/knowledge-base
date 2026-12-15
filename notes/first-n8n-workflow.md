---
title: "Your first n8n workflow"
type: guide
line: "A daily news digest in n8n: read a feed, keep five articles, have AI summarise each, post them to a chat channel."
topic: "Automation"
tags: [automation, rss, beginner]
aliases: ["n8n news digest"]
related: []
updated: 2026-10-23
---

# Your first n8n workflow

_A daily news digest in n8n: read a feed, keep five articles, have AI summarise each, post them to a chat channel._

A first workflow that is useful from day one: every morning, the day's news, summarised, in a chat channel. It
follows one creator's walk-through. You need [n8n](n8n.md) running, on a server you rent in the cloud or on your own
machine ([NetworkChuck, 1:43](https://www.youtube.com/watch?v=ONgECvZNI3o&t=103s)).
The [n8n](n8n.md) note explains the words used here.

## 1. A trigger and a feed

1. Create a workflow and add a trigger: "manually" while you build, "on a schedule" (every day at a set time) for later.
   A workflow can have both ([NetworkChuck, 3:36](https://www.youtube.com/watch?v=ONgECvZNI3o&t=216s), [4:30](https://www.youtube.com/watch?v=ONgECvZNI3o&t=270s)).
2. Add an RSS Read node with a news site's feed address. Open it and click Execute step: the articles appear, one
   item each ([NetworkChuck, 5:19](https://www.youtube.com/watch?v=ONgECvZNI3o&t=319s)).
3. Save often ([NetworkChuck, 5:19](https://www.youtube.com/watch?v=ONgECvZNI3o&t=319s)).

## 2. Send it somewhere

4. Add a Discord node, "send a message". Its credential is a webhook link, made in your Discord server's
   settings, under Integrations ([NetworkChuck, 6:42](https://www.youtube.com/watch?v=ONgECvZNI3o&t=402s), [7:31](https://www.youtube.com/watch?v=ONgECvZNI3o&t=451s)).
5. Write the message, and drag the title, link and date into it ([NetworkChuck, 9:40](https://www.youtube.com/watch?v=ONgECvZNI3o&t=580s)).
6. You get one message per article: that is how n8n works. Put a Limit node before Discord to keep five
   ([NetworkChuck, 8:20](https://www.youtube.com/watch?v=ONgECvZNI3o&t=500s), [10:14](https://www.youtube.com/watch?v=ONgECvZNI3o&t=614s)).

## 3. Add AI

7. After Limit, add a Basic LLM Chain. Connect a model and write the prompt: "Summarise this article
   in two sentences", with the article's text dragged in ([NetworkChuck, 14:00](https://www.youtube.com/watch?v=ONgECvZNI3o&t=840s), [15:37](https://www.youtube.com/watch?v=ONgECvZNI3o&t=937s)).
8. Pick a feed that gives the full article. A feed that gives only a teaser leaves nothing to summarise
   ([NetworkChuck, 15:37](https://www.youtube.com/watch?v=ONgECvZNI3o&t=937s)).
9. A small local model may not quite manage it: its [Context window](context-window.md) is smaller, the creator says. A hosted one did
   well ([NetworkChuck, 16:28](https://www.youtube.com/watch?v=ONgECvZNI3o&t=988s)).
10. Add an Edit Fields node to keep only what the message needs: title, link, summary ([NetworkChuck, 19:22](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1162s)).

## While you build

- **Pin data.** Pin a node's result, and the next test reuses it instead of fetching again. It also saves AI [tokens](token.md)
  ([NetworkChuck, 12:35](https://www.youtube.com/watch?v=ONgECvZNI3o&t=755s), [17:59](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1079s)).
- **Read the executions.** Every run is kept, step by step ([NetworkChuck, 17:59](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1079s)).
- **One item holding a list?** Split Out turns it into one item per entry, so the next node runs on each
  ([NetworkChuck, 21:32](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1292s)).
- **Too many items?** A Filter node drops some, like videos older than three days ([NetworkChuck, 22:36](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1356s)).

Next: [give a model tools with the AI Agent node](first-ai-agent-in-n8n.md), or [have Claude
Code build the workflow](claude-code-builds-n8n-workflows.md).

## Sources

- [You NEED to Use n8n RIGHT NOW!! (Free, Local, Private)](https://www.youtube.com/watch?v=ONgECvZNI3o), NetworkChuck, 2025-07-16
