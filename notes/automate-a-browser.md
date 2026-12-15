---
title: "Automate a browser"
type: guide
line: "Let Claude Code open a real browser, click through a site, test an app and fix its bugs, then repeat the job on a schedule."
topic: "Automation"
tags: [browser, playwright, testing]
aliases: ["Playwright CLI", "browser automation", "browser use"]
related: []
updated: 2026-10-26
---

# Automate a browser

_Let Claude Code open a real browser, click through a site, test an app and fix its bugs, then repeat the job on a schedule._

Give [Claude Code](claude-code.md) control of a browser. It can then test an app, collect details from web pages or work inside a site where you are logged in. An automation teacher shows how, using Playwright CLI, a command-line tool that drives a browser ([Nate Herk | AI Automation, 0:00](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=0s)).

## Steps

1. **Install it through Plan mode.** Ask Claude Code to research the tool, plan the install and run it. It then tests with a script that opens a page and takes a screenshot ([Nate Herk | AI Automation, 0:33](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=33s)).
2. **Prefer the command-line tool to an MCP server.** The teacher found that the Chrome DevTools server fills the [Context window](context-window.md) with tool descriptions ([Nate Herk | AI Automation, 0:33](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=33s)). A command-line tool saves [tokens](token.md) ([Nate Herk | AI Automation, 17:32](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=1052s)).
3. **Ask it to test its own work.** Say to fill in every field and note each bug. Ask for a headed browser, which shows on screen so you can watch; headless runs unseen ([Nate Herk | AI Automation, 4:30](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=270s)). Each bot is a script Claude writes ([Nate Herk | AI Automation, 5:35](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=335s)).
4. **Let it loop.** In the demo it found two bugs, fixed them, reran the test and passed ([Nate Herk | AI Automation, 6:24](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=384s), [7:33](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=453s)). See Feedback loop.
5. **Tell it not to stop early.** Its first tries often fail. Google blocked the script, so it switched to another search engine, and it kept going until it had five phone numbers ([Nate Herk | AI Automation, 9:20](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=560s)).
6. **Use a logged-in site.** Claude offers three ways: reuse your browser profile, log in by hand once, or connect to a running browser ([Nate Herk | AI Automation, 10:09](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=609s)). With the first, you log in by hand on the first run and the session is saved ([Nate Herk | AI Automation, 11:00](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=660s)).
7. **Make it a skill, then schedule it.** A script plus a skill makes the job repeatable ([Nate Herk | AI Automation, 2:11](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=131s)). The teacher runs scheduled tasks in the desktop app, where an [agent](ai-agent.md) works through each run and retries after an error ([Nate Herk | AI Automation, 14:45](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=885s)).

**Careful:** A script in a logged-in account acts as you. In the demo it liked and unliked posts, and a scheduled bot sometimes replied twice ([Nate Herk | AI Automation, 11:50](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=710s), [16:04](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=964s)).

## Expect rough edges

The teacher says it is normal for a script to need four or five rounds. Each run improves it ([Nate Herk | AI Automation, 11:50](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=710s), [13:35](https://www.youtube.com/watch?v=J-6pnl5DQg8&t=815s)).

## Sources

- [Claude Code + Playwright Automates Literally Anything](https://www.youtube.com/watch?v=J-6pnl5DQg8), Nate Herk | AI Automation, 2026-04-25
