---
title: "Your first AI agent in n8n"
type: guide
line: "Build an agent in n8n with the AI Agent node: a model, memory and a tool, then a job description, a schedule and an approval step."
topic: "Automation"
tags: [agent, tools, memory, beginner]
aliases: ["n8n AI Agent node"]
related: []
updated: 2026-10-25
---

# Your first AI agent in n8n

_Build an agent in n8n with the AI Agent node: a model, memory and a tool, then a job description, a schedule and an approval step._

You build an [agent](ai-agent.md) in [n8n](n8n.md) with one node, the AI Agent node, and three things plugged into it: a model, memory and tools
([NetworkChuck, 24:52](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1492s)). It reads a request, picks a tool and answers ([NetworkChuck, 6:11](https://www.youtube.com/watch?v=budTmdQfXYU&t=371s)). This guide
follows one creator's build of an agent that checks whether a website is up ([NetworkChuck, 3:15](https://www.youtube.com/watch?v=budTmdQfXYU&t=195s)). It assumes
you made [a first workflow](first-n8n-workflow.md). 

## Build it

1. Add a manual trigger and an AI Agent node ([NetworkChuck, 3:15](https://www.youtube.com/watch?v=budTmdQfXYU&t=195s)).
2. Plug in a chat model. The creator used a small, fast OpenAI one ([NetworkChuck, 3:15](https://www.youtube.com/watch?v=budTmdQfXYU&t=195s)).
3. Plug in simple memory, so it does not forget what you were just talking about ([NetworkChuck, 3:15](https://www.youtube.com/watch?v=budTmdQfXYU&t=195s)).
4. Add a tool: an HTTP request tool with the website's address. Name it, and write in its description what it is
   for ([NetworkChuck, 5:00](https://www.youtube.com/watch?v=budTmdQfXYU&t=300s), [5:52](https://www.youtube.com/watch?v=budTmdQfXYU&t=352s)).
5. Open the agent and add a system message, which says who it is, its one job and how to report back
   ([NetworkChuck, 6:11](https://www.youtube.com/watch?v=budTmdQfXYU&t=371s)). See System prompt.
6. Open the chat and ask "is the website up?". It uses the tool and answers ([NetworkChuck, 6:11](https://www.youtube.com/watch?v=budTmdQfXYU&t=371s)).

An agent can also take its prompt from earlier steps in the workflow, so the prompt changes with the data
([Fireship, 3:14](https://www.youtube.com/watch?v=bS9R6aCVEzw&t=194s)).

## Give it more

- **More tools.** To let it log in to a server, put the SSH node in its own workflow. Give the agent that workflow as a tool
  ([NetworkChuck, 7:44](https://www.youtube.com/watch?v=budTmdQfXYU&t=464s), [10:01](https://www.youtube.com/watch?v=budTmdQfXYU&t=601s)).
- **Let it choose.** Leave a tool's command empty and mark it "let the model decide". Then the agent writes the
  command ([NetworkChuck, 11:06](https://www.youtube.com/watch?v=budTmdQfXYU&t=666s)).
- **Run by itself.** Swap the chat for a schedule trigger. It has no chat message now, so add an Edit Fields node that
  sets the prompt, and a fixed ID for the memory ([NetworkChuck, 14:17](https://www.youtube.com/watch?v=budTmdQfXYU&t=857s), [15:05](https://www.youtube.com/watch?v=budTmdQfXYU&t=905s), [17:00](https://www.youtube.com/watch?v=budTmdQfXYU&t=1020s)).

## Keep it safe

In the creator's test, the agent stopped the container that was running it ([NetworkChuck, 27:42](https://www.youtube.com/watch?v=budTmdQfXYU&t=1662s)). The
creator found three answers:

- **Better instructions.** The creator says the fix is a better prompt that names the containers not to stop
  ([NetworkChuck, 28:18](https://www.youtube.com/watch?v=budTmdQfXYU&t=1698s)).
- **A smarter model.** The larger one fixed the fault, though the creator found it still inconsistent
  ([NetworkChuck, 28:18](https://www.youtube.com/watch?v=budTmdQfXYU&t=1698s), [29:25](https://www.youtube.com/watch?v=budTmdQfXYU&t=1765s)).
- **A human in the loop.** The agent says in its output that it needs approval and lists its commands. A Telegram
  message asks you to approve, and the workflow goes on only if you do ([NetworkChuck, 30:27](https://www.youtube.com/watch?v=budTmdQfXYU&t=1827s), [32:02](https://www.youtube.com/watch?v=budTmdQfXYU&t=1922s)).

## Sources

- [You NEED to Use n8n RIGHT NOW!! (Free, Local, Private)](https://www.youtube.com/watch?v=ONgECvZNI3o), NetworkChuck, 2025-07-16
- [n8n Now Runs My ENTIRE Homelab](https://www.youtube.com/watch?v=budTmdQfXYU), NetworkChuck, 2025-10-03
- [n8n will change your life as a developer...](https://www.youtube.com/watch?v=bS9R6aCVEzw), Fireship, 2025-09-29
