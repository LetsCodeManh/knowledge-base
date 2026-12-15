---
title: "Let Claude Code build n8n workflows"
type: guide
line: "Describe a workflow in plain words and Claude Code builds it in your n8n, using the n8n MCP server and n8n skills."
topic: "Automation"
tags: [automation, mcp, skills]
aliases: ["n8n MCP"]
related: []
updated: 2026-10-25
---

# Let Claude Code build n8n workflows

_Describe a workflow in plain words and Claude Code builds it in your n8n, using the n8n MCP server and n8n skills._

An [n8n](n8n.md) teacher has [Claude Code](claude-code.md) build their workflows. They describe one, and about three
minutes later it is in their n8n, ready for its logins ([Nate Herk | AI Automation, 0:00](https://www.youtube.com/watch?v=B6k_vAjndMo&t=0s)).

## Why Claude needs help

Claude reads and writes JSON, the format n8n saves workflows in, but it does not know n8n's nodes, their settings or
how expressions are written. Two community add-ons fill that gap ([Nate Herk | AI Automation, 7:39](https://www.youtube.com/watch?v=B6k_vAjndMo&t=459s)):

- **The n8n MCP server**: an MCP server whose README counts 3,143 nodes and 2,352 workflow templates it can
  look up ([czlonkowski, Overview](https://github.com/czlonkowski/n8n-mcp#:~:text=Overview)). With your n8n address and an API key, it can also
  create, change and turn on workflows ([Nate Herk | AI Automation, 7:39](https://www.youtube.com/watch?v=B6k_vAjndMo&t=459s), [13:23](https://www.youtube.com/watch?v=B6k_vAjndMo&t=803s)).
- **n8n skills**: Skills on expressions, the server's tools, workflow patterns, checking, node settings and code.
  The video counts seven ([Nate Herk | AI Automation, 9:12](https://www.youtube.com/watch?v=B6k_vAjndMo&t=552s)); the README now lists 14
  ([czlonkowski, 📚 The 14 Skills](https://github.com/czlonkowski/n8n-skills#:~:text=%F0%9F%93%9A%20The%2014%20Skills)).

## Set up, once

1. Install VS Code and its Claude Code extension, sign in, and open an empty folder ([Nate Herk | AI Automation, 1:11](https://www.youtube.com/watch?v=B6k_vAjndMo&t=71s), [2:14](https://www.youtube.com/watch?v=B6k_vAjndMo&t=134s)).
2. Tell Claude what the project is for and ask it to write the CLAUDE.md
   ([Nate Herk | AI Automation, 5:03](https://www.youtube.com/watch?v=B6k_vAjndMo&t=303s), [10:35](https://www.youtube.com/watch?v=B6k_vAjndMo&t=635s)).
3. Give it the two GitHub links and ask it to install both. It asks for your n8n address and an API key from n8n's
   settings ([Nate Herk | AI Automation, 10:35](https://www.youtube.com/watch?v=B6k_vAjndMo&t=635s), [13:23](https://www.youtube.com/watch?v=B6k_vAjndMo&t=803s)).
4. Restart it, then test: "search for the webhook node using the n8n MCP server" ([Nate Herk | AI Automation, 15:49](https://www.youtube.com/watch?v=B6k_vAjndMo&t=949s), [16:40](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1000s)).

If it fails: [n8n MCP troubleshooting](n8n-mcp-troubleshooting.md).

## Build one

5. In plan mode, describe the workflow: when it runs, what it does, which services and models it uses
   ([Nate Herk | AI Automation, 17:26](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1046s)).
6. Answer Claude's questions and read the plan. The test's first plan would have saved a file instead of building in n8n
   ([Nate Herk | AI Automation, 18:42](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1122s)).
7. Approve. Claude builds the workflow, checks it and sends a link. Add the logins yourself, then run it
   ([Nate Herk | AI Automation, 20:17](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1217s)).

## Check its work

- **Open every node.** It picked the wrong models: GPT-4.1 for GPT-5, Sonnet 4 for Sonnet 4.5
  ([Nate Herk | AI Automation, 20:17](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1217s)).
- **Keep requests small.** A 60-node workflow left the tester's n8n cloud instance unresponsive ([Nate Herk | AI Automation, 23:46](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1426s), [26:37](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1597s)).
- **Change it by asking.** Claude edits the workflow in place ([Nate Herk | AI Automation, 23:46](https://www.youtube.com/watch?v=B6k_vAjndMo&t=1426s)).

**Careful:** the MCP server's author says never to edit production workflows with AI. Work on a copy, test it, and keep a backup
([czlonkowski, Important Safety Warning](https://github.com/czlonkowski/n8n-mcp#:~:text=Important%20Safety%20Warning)).

## n8n's own server

Since May 2026 n8n has its own MCP server. One YouTuber calls the community ones before it hacky
([Chase AI, 0:23](https://www.youtube.com/watch?v=Gq0l4IYRIIU&t=23s)). Claude writes the workflow as TypeScript, and the server checks it before it becomes JSON in
your n8n ([Chase AI, 1:55](https://www.youtube.com/watch?v=Gq0l4IYRIIU&t=115s)). To switch it on, open Settings, then instance-level MCP, enable it and make an
access token ([Chase AI, 3:57](https://www.youtube.com/watch?v=Gq0l4IYRIIU&t=237s), [4:48](https://www.youtube.com/watch?v=Gq0l4IYRIIU&t=288s)). Whether to build in n8n at all: [n8n or Claude Code for an automation?](n8n-or-claude-code.md). Reverse: [Run Claude Code from an n8n workflow](claude-code-inside-n8n.md).

## What changed

- 2026-10-27 · small: the skills grew.
  Was: seven skills ([Nate Herk | AI Automation, 9:12](https://www.youtube.com/watch?v=B6k_vAjndMo&t=552s)). Now: the README lists 14, plus a router and hooks
  ([czlonkowski, 🪝 Enforcement Layer (hooks + router](https://github.com/czlonkowski/n8n-skills#:~:text=%F0%9F%AA%9D%20Enforcement%20Layer%20%28hooks%20%2B%20router))).
- 2026-05-01 · big: n8n released an official MCP server.
  Was: Claude wrote n8n's JSON with a community MCP server and skills. Now: n8n's own server has Claude write
  TypeScript that is checked before it becomes JSON in your n8n; one YouTuber calls it the best way to make n8n
  automations with Claude Code ([Chase AI, 1:55](https://www.youtube.com/watch?v=Gq0l4IYRIIU&t=115s)).

## Sources

- [Claude Code is Better at n8n than I am (Beginner's Guide)](https://www.youtube.com/watch?v=B6k_vAjndMo), Nate Herk | AI Automation, 2026-01-14
- [n8n-MCP](https://github.com/czlonkowski/n8n-mcp), czlonkowski, 2026-10-27
- [n8n-skills](https://github.com/czlonkowski/n8n-skills), czlonkowski, 2026-10-27
- [This New n8n Tool Just Changed Claude Code Automations](https://www.youtube.com/watch?v=Gq0l4IYRIIU), Chase AI, 2026-05-01
