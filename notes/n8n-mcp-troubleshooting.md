---
title: "n8n MCP troubleshooting"
type: guide
line: "Fix the n8n MCP server when Claude Code cannot reach your n8n: variable names, local addresses, a stale setup, and a key that stays private."
topic: "Automation"
tags: [automation, mcp, n8n, troubleshooting]
aliases: ["n8n-mcp setup problems"]
related: []
updated: 2026-10-27
---

# n8n MCP troubleshooting

_Fix the n8n MCP server when Claude Code cannot reach your n8n: variable names, local addresses, a stale setup, and a key that stays private._

The community [n8n](n8n.md) MCP server lets [Claude Code](claude-code.md) work in your n8n only once it has the right
address and key ([czlonkowski, Tips](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md#:~:text=Tips)). The build steps are in [Let Claude Code build n8n workflows](claude-code-builds-n8n-workflows.md).

## The server only documents

Without an n8n address and an API key, it gives documentation and validation tools only. With them, it can manage
workflows ([czlonkowski, Tips](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md#:~:text=Tips)).

1. Name the settings `N8N_API_URL` and `N8N_API_KEY`
   ([czlonkowski, Full configuration (with n8n management tools](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md#:~:text=Full%20configuration%20%28with%20n8n%20management%20tools))).
2. For n8n on your own machine, use `http://localhost:5678` as the URL
   ([czlonkowski, Tips](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md#:~:text=Tips)).
3. Also set `WEBHOOK_SECURITY_MODE=moderate` for a local address. The default, strict, rejects local addresses, and
   moderate still blocks other private networks ([czlonkowski, Local n8n Instance Configuration](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/SELF_HOSTING.md#:~:text=Local%20n8n%20Instance%20Configuration)).

## Keep one setup, and restart

A server added with the default scope is saved in your global user settings. Added with `--scope project`, it is
saved in `.mcp.json` in the project. To move it, run `claude mcp remove` and then add it again with the other scope.
Editing the settings file by hand may need a restart of Claude Code
([czlonkowski, Tips](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md#:~:text=Tips)).

Check the result with `claude mcp list`, or `/mcp` in a conversation
([czlonkowski, Managing Your MCP Server](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md#:~:text=Managing%20Your%20MCP%20Server)).

## Keep the key out of sight

**Careful:** a key typed into a curl command lands in shell history and in the record of what Claude ran. Let the
MCP server hold it, and do not commit a `.mcp.json` that contains it.

The instance-level token (an access token for n8n's own server), `N8N_MCP_ACCESS_TOKEN`, is a separate secret from the API key and
is stored the same way ([czlonkowski, n8n Agents and Instance-Level MCP (Optional](https://github.com/czlonkowski/n8n-mcp#:~:text=n8n%20Agents%20and%20Instance%2DLevel%20MCP%20%28Optional))).

## An expression Claude gets wrong

A reference to an earlier node, `$('Name').item`, fails when n8n cannot match the
current item to one in that node, for example after two branches rejoin, and the value comes back empty with no
stop. Use `.first()`, `.last()` or `.all()[index]` instead, or set the Merge node to Combine mode
([n8n, Fix for 'Node is on another branch'](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-errors/#:~:text=Fix%20for%20%27Node%20is%20on%20another%20branch%27)).

## Sources

- [Claude Code Setup](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/CLAUDE_CODE_SETUP.md), czlonkowski, 2026-10-27
- [Self-Hosting Options](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/SELF_HOSTING.md), czlonkowski, 2026-10-27
- [n8n-MCP](https://github.com/czlonkowski/n8n-mcp), czlonkowski, 2026-10-27
- [Item linking errors | Build | n8n Docsx-twitterdiscordlinkedinyoutube](https://docs.n8n.io/data/data-mapping/data-item-linking/item-linking-errors/), n8n, 2026-10-27
