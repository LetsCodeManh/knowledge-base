---
title: "Host an automation outside Codex"
type: guide
line: "Have Codex build a scheduled or event-triggered automation, then run it on Trigger.dev so it stops using your Codex weekly allowance."
topic: "Automation"
tags: [automation, codex, hosting]
aliases: ["Trigger.dev automation", "automation usage limit"]
related: []
updated: 2026-10-26
---

# Host an automation outside Codex

_Have Codex build a scheduled or event-triggered automation, then run it on Trigger.dev so it stops using your Codex weekly allowance._

Codex can schedule tasks, but each one just sends a message to the chat, so it eats your weekly usage limit. Instead, let Codex write the automation as code and host it on Trigger.dev, a service that runs code on a schedule ([Nate Herk | AI Automation, 0:00](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=0s), [1:36](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=96s)). You need a Codex subscription plus Trigger.dev and GitHub accounts ([Nate Herk | AI Automation, 0:51](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=51s)). This is one creator's walkthrough. For building a whole small app of your own, see Hyper-specific app.

First decide whether the job is fixed steps or an agent loop; the more fixed it is, the less it needs the full Codex agent ([Nate Herk | AI Automation, 5:57](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=357s)).

## Steps

1. **Plan first.** Describe the job and let Codex ask questions: where to send it, when, and which calendar ([Nate Herk | AI Automation, 2:04](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=124s), [3:52](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=232s)).
2. **Keep keys in a .env file.** Plugin connections do not carry over to Trigger.dev, and one file is easy to copy ([Nate Herk | AI Automation, 7:53](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=473s)).
3. **Build and test locally.** Ask Codex to confirm it works before moving anything ([Nate Herk | AI Automation, 9:00](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=540s)). The teacher's test brief cost about 1.33 cents ([Nate Herk | AI Automation, 11:16](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=676s)).
4. **Connect GitHub and Trigger.dev** by command line, with a private repository. GitHub keeps every version of the code ([Nate Herk | AI Automation, 11:54](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=714s), [14:11](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=851s)).
5. **Move the keys.** They stay out of Git, so they go into Trigger.dev's environment variables ([Nate Herk | AI Automation, 13:25](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=805s), [16:45](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=1005s)).
6. **Test one hosted run before turning the schedule on.** If it fails, copy the run's details to Codex and ask for a fix ([Nate Herk | AI Automation, 11:54](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=714s), [16:45](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=1005s)).
7. **Enable it.** The free plan may start a run up to an hour late ([Nate Herk | AI Automation, 7:53](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=473s)).

**Careful:** Never put API keys in the code repository; keep them in the .env file and the host's settings.

## When no message arrives

A hosted run can be green and still send nothing. In the example, a switch was set to false, and later the run skipped the send because the same message had already gone out ([Nate Herk | AI Automation, 17:34](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=1054s), [18:43](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=1123s)). The teacher stresses testing to learn why it behaves so ([Nate Herk | AI Automation, 18:43](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=1123s)).

## Event-triggered

A webhook lets an event, such as a form submission, start the code. In the example, Codex built a simple form and the backend the form triggers ([Nate Herk | AI Automation, 20:13](https://www.youtube.com/watch?v=FqnNL8fnUWo&t=1213s)).

## Sources

- [How to Build AI Automations (that don’t eat your usage limit)](https://www.youtube.com/watch?v=FqnNL8fnUWo), Nate Herk | AI Automation, 2026-09-16
