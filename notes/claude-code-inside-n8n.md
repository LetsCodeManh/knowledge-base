---
title: "Run Claude Code from an n8n workflow"
type: guide
line: "n8n logs in to a machine over SSH and runs Claude Code there, so a workflow gets its files, skills and agents, and can hold a conversation."
topic: "Automation"
tags: [claude-code, ssh, automation, sessions]
aliases: ["n8n SSH node", "n8n orchestrates Claude Code"]
related: []
updated: 2026-10-25
---

# Run Claude Code from an n8n workflow

_n8n logs in to a machine over SSH and runs Claude Code there, so a workflow gets its files, skills and agents, and can hold a conversation._

An [n8n](n8n.md) workflow can start [Claude Code](claude-code.md) on a server and read its answer. n8n stays the
orchestrator, which starts and routes the work, and Claude Code does the hard part. One networking creator found this
simpler than writing their own wrapper ([NetworkChuck, 0:24](https://www.youtube.com/watch?v=s96JeuuwLzc&t=24s), [2:09](https://www.youtube.com/watch?v=s96JeuuwLzc&t=129s)).

## What you need

An n8n and a terminal AI tool. Claude Code needs a paid plan, and Gemini CLI is free with limits
([NetworkChuck, 0:24](https://www.youtube.com/watch?v=s96JeuuwLzc&t=24s)). The tool installs on any Linux-based machine, including a Mac, a Windows PC with WSL, a
Raspberry Pi or the server that runs n8n ([NetworkChuck, 1:18](https://www.youtube.com/watch?v=s96JeuuwLzc&t=78s)).

## Connect and run

1. Add an SSH node, action "Execute command". Make a credential for the machine: its address, a user, and a password or
   private key ([NetworkChuck, 2:53](https://www.youtube.com/watch?v=s96JeuuwLzc&t=173s)).
2. Test with `hostname`, then `claude --version` ([NetworkChuck, 3:42](https://www.youtube.com/watch?v=s96JeuuwLzc&t=222s)). If it fails, the cause is often how n8n
   reaches the machine over SSH ([NetworkChuck, 3:42](https://www.youtube.com/watch?v=s96JeuuwLzc&t=222s)).
3. Run `claude -p "your question"`. The `-p` flag prints the answer, with no one at the keyboard
   ([NetworkChuck, 4:35](https://www.youtube.com/watch?v=s96JeuuwLzc&t=275s)).

## What you gain

- **Its [context](context-window.md).** Put `cd` and a folder before the command, and Claude Code answers from the files there
  ([NetworkChuck, 4:35](https://www.youtube.com/watch?v=s96JeuuwLzc&t=275s), [5:31](https://www.youtube.com/watch?v=s96JeuuwLzc&t=331s)).
- **No extra bill per run.** The creator says the [tokens](token.md) come from your Claude subscription ([NetworkChuck, 5:31](https://www.youtube.com/watch?v=s96JeuuwLzc&t=331s)).
- **Skills and agents.** A prompt can name a skill, and Claude Code can start three Subagents for three
  checks ([NetworkChuck, 5:31](https://www.youtube.com/watch?v=s96JeuuwLzc&t=331s), [6:21](https://www.youtube.com/watch?v=s96JeuuwLzc&t=381s)). The creator calls such runs heavy on tokens ([NetworkChuck, 7:07](https://www.youtube.com/watch?v=s96JeuuwLzc&t=427s)).

## Keep a conversation

Each run is a fresh start unless you pass a session ID. Make one in a Code node, then run `claude -p "..."
--session-id <id>`. A second SSH node with `-r <id>` resumes it, so "why is one of them down?" makes sense
([NetworkChuck, 7:58](https://www.youtube.com/watch?v=s96JeuuwLzc&t=478s), [8:52](https://www.youtube.com/watch?v=s96JeuuwLzc&t=532s)).

The creator built a Slack bot on this. A message starts a run. The reply comes with a "done?" choice, and an IF node
loops back with `-r` until you say yes ([NetworkChuck, 9:54](https://www.youtube.com/watch?v=s96JeuuwLzc&t=594s), [11:33](https://www.youtube.com/watch?v=s96JeuuwLzc&t=693s)).

## Sources

- [I'll never use n8n the same......](https://www.youtube.com/watch?v=s96JeuuwLzc), NetworkChuck, 2025-12-10
