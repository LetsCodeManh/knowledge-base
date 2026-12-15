---
title: "n8n"
type: explainer
line: "An open-source tool that connects apps: when something happens in one, it does something in another. Drawn as boxes, free to self-host."
topic: "Automation"
tags: [automation, workflow, no-code]
aliases: ["n8n workflow"]
related: []
updated: 2026-10-27
---

# n8n

_An open-source tool that connects apps: when something happens in one, it does something in another. Drawn as boxes, free to self-host._

n8n is a tool that connects apps: when something happens in one, it does something in another, with little or no
code. It is open source and free to run on your own machine ([NetworkChuck, 0:00](https://www.youtube.com/watch?v=ONgECvZNI3o&t=0s), [0:53](https://www.youtube.com/watch?v=ONgECvZNI3o&t=53s)), or used on n8n's
cloud ([Nate Herk | AI Automation, 6:56](https://www.youtube.com/watch?v=B6k_vAjndMo&t=416s)).

## The words

- **Workflow**: one automation ([NetworkChuck, 3:36](https://www.youtube.com/watch?v=ONgECvZNI3o&t=216s)).
- **Trigger**: what starts it, like a click, a schedule or a chat message ([NetworkChuck, 3:36](https://www.youtube.com/watch?v=ONgECvZNI3o&t=216s), [4:30](https://www.youtube.com/watch?v=ONgECvZNI3o&t=270s), [14:49](https://www.youtube.com/watch?v=ONgECvZNI3o&t=889s)).
- **Node**: one step, like reading a feed, sending a message or asking an AI. There are nodes for most services,
  and you can make your own ([NetworkChuck, 0:00](https://www.youtube.com/watch?v=ONgECvZNI3o&t=0s), [4:30](https://www.youtube.com/watch?v=ONgECvZNI3o&t=270s)).
- **Item**: one piece of data passing through. A node runs once per item: 13 articles in, 13 messages out
  ([NetworkChuck, 8:20](https://www.youtube.com/watch?v=ONgECvZNI3o&t=500s)). Each output item remembers its input: see [Item linking](item-linking-in-n8n.md).
- **Credential**: a saved login for a service, picked in each node that uses it ([NetworkChuck, 6:42](https://www.youtube.com/watch?v=ONgECvZNI3o&t=402s)).
- **Expression**: a value from an earlier step, dragged into a later one. n8n writes it as a little JavaScript;
  you do not need to know any to start ([NetworkChuck, 8:55](https://www.youtube.com/watch?v=ONgECvZNI3o&t=535s)).
- **Execution**: one run, kept so you can see what happened at each step ([NetworkChuck, 17:59](https://www.youtube.com/watch?v=ONgECvZNI3o&t=1079s)).

## AI inside

- **Basic LLM Chain**: one prompt to a model you pick, from OpenAI or Anthropic, or a local one through [Ollama](ollama.md)
  ([NetworkChuck, 14:00](https://www.youtube.com/watch?v=ONgECvZNI3o&t=840s), [14:49](https://www.youtube.com/watch?v=ONgECvZNI3o&t=889s)).
- **AI Agent**: a model with memory and tools; see [AI agent](ai-agent.md). Build one: [Your first AI agent in n8n](first-ai-agent-in-n8n.md).

## What people build

Ideas from lists of n8n automations in two videos ([Jono Catliff, 0:05](https://www.youtube.com/watch?v=niHtZBNaJ58&t=5s), [Jono Catliff, 0:00](https://www.youtube.com/watch?v=gZiCUMaxEw0&t=0s)):

- Label incoming emails, such as accounting, personal or meetings ([Jono Catliff, 0:05](https://www.youtube.com/watch?v=niHtZBNaJ58&t=5s)).
- Call a lead within about 10 seconds of a website quote form ([Jono Catliff, 0:14](https://www.youtube.com/watch?v=niHtZBNaJ58&t=14s)).
- Find jobs, rate them out of five and write a cover letter for each ([Jono Catliff, 0:40](https://www.youtube.com/watch?v=niHtZBNaJ58&t=40s)).
- Pull the line items off an uploaded receipt into a Google Sheet ([Jono Catliff, 0:59](https://www.youtube.com/watch?v=niHtZBNaJ58&t=59s)).
- Connect ChatGPT to n8n so it can make a Google Calendar event ([Jono Catliff, 0:00](https://www.youtube.com/watch?v=gZiCUMaxEw0&t=0s)).
- An AI agent that manages your to-do list, Gmail and calendar ([Jono Catliff, 0:00](https://www.youtube.com/watch?v=gZiCUMaxEw0&t=0s)).

To scrape sites for leads, see [Web scraping automations](web-scraping-automations.md). To let n8n reach your Google apps, see [Google credentials in n8n](google-credentials-in-n8n.md).

## An MCP server

One creator says n8n released its own MCP server, built with coding tools like [Claude Code](claude-code.md) in mind ([Chase AI, 0:00](https://www.youtube.com/watch?v=Gq0l4IYRIIU&t=0s)).

Build one: [Your first n8n workflow](first-n8n-workflow.md). Have Claude build them: [Let Claude Code build n8n workflows](claude-code-builds-n8n-workflows.md). Which to use:
[n8n or Claude Code for an automation?](n8n-or-claude-code.md). Fixes: [n8n MCP troubleshooting](n8n-mcp-troubleshooting.md). WhatsApp: [WhatsApp with n8n](whatsapp-with-n8n.md). The wider idea: [iPaaS](ipaas.md).

## Sources

- [You NEED to Use n8n RIGHT NOW!! (Free, Local, Private)](https://www.youtube.com/watch?v=ONgECvZNI3o), NetworkChuck, 2025-07-16
- [Claude Code is Better at n8n than I am (Beginner's Guide)](https://www.youtube.com/watch?v=B6k_vAjndMo), Nate Herk | AI Automation, 2026-01-14
- [The Only 12 n8n AI Automations You'll Ever Need (Steal These)](https://www.youtube.com/watch?v=niHtZBNaJ58), Jono Catliff, 2025-04-26
- [10 Insane AI Agent Use Cases in n8n! (steal these)](https://www.youtube.com/watch?v=gZiCUMaxEw0), Jono Catliff, 2025-05-22
- [This New n8n Tool Just Changed Claude Code Automations](https://www.youtube.com/watch?v=Gq0l4IYRIIU), Chase AI, 2026-05-01
