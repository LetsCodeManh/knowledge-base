---
title: "Apfel"
type: explainer
line: "A free command-line tool that lets you use the AI model already built into your Mac. No download, no API key, and it works offline."
topic: "AI models"
tags: [local, apple, mac, cli]
aliases: ["Apfel Mac AI", "Apple on-device model"]
related: []
updated: 2026-10-26
---

# Apfel

_A free command-line tool that lets you use the AI model already built into your Mac. No download, no API key, and it works offline._

Apfel is a small open-source tool that gives you access to the AI model Apple ships inside macOS. A tech YouTuber says it is MIT licensed, a few megabytes of Swift, and needs no API key and brings no bill ([Better Stack, 0:34](https://www.youtube.com/watch?v=wiQo9gayiqU&t=34s)).

## What it uses

Apple Intelligence on a Mac carries an on-device language model of about 3 billion parameters. It sits behind a framework called Foundation Models, which Apple aimed at app developers ([Better Stack, 0:34](https://www.youtube.com/watch?v=wiQo9gayiqU&t=34s)). Apfel does not run a model itself. It is a translator: it hands your prompt to Apple's framework and reshapes the answer ([Better Stack, 3:22](https://www.youtube.com/watch?v=wiQo9gayiqU&t=202s)).

## Three ways to use it

- **A command line.** After `brew install`, you ask a question from the terminal. Nothing is downloaded because the model is already there ([Better Stack, 1:26](https://www.youtube.com/watch?v=wiQo9gayiqU&t=86s)).
- **A chat prompt** ([Better Stack, 0:34](https://www.youtube.com/watch?v=wiQo9gayiqU&t=34s)).
- **A local server.** It speaks the OpenAI API. In the same Python code, you change the base URL to localhost, and a dummy key is enough ([Better Stack, 2:55](https://www.youtube.com/watch?v=wiQo9gayiqU&t=175s)).

The creator turned off the Wi-Fi and it still answered ([Better Stack, 1:49](https://www.youtube.com/watch?v=wiQo9gayiqU&t=109s)).

## The limits

- It is a 3 billion parameter model, "not even in the same league" as GPT or Claude. It gets maybe 75 to 80% of simple shell one-liners right, and fails at math and multi-step work ([Better Stack, 4:40](https://www.youtube.com/watch?v=wiQo9gayiqU&t=280s), [5:02](https://www.youtube.com/watch?v=wiQo9gayiqU&t=302s)).
- Its [Context window](context-window.md) is under 5,000 [tokens](token.md), prompt and answer together. That is about one page ([Better Stack, 5:02](https://www.youtube.com/watch?v=wiQo9gayiqU&t=302s)).
- Apple's safety guardrails cannot be switched off. A permissive mode only softens them ([Better Stack, 5:37](https://www.youtube.com/watch?v=wiQo9gayiqU&t=337s)).
- The model stays Apple's. You cannot download it or run it off an Apple machine ([Better Stack, 5:37](https://www.youtube.com/watch?v=wiQo9gayiqU&t=337s)).

The creator suggests it for small jobs: commit messages from a diff, tagging, classification and short summaries ([Better Stack, 4:10](https://www.youtube.com/watch?v=wiQo9gayiqU&t=250s)).

## What it is not

It is not [Ollama](ollama.md). Ollama downloads open models you can swap and tune. Apfel wraps the one model already installed, so there is no choice ([Better Stack, 3:22](https://www.youtube.com/watch?v=wiQo9gayiqU&t=202s)). It is one example of a Local model.

## Sources

- [No API Key. No Cloud. Just Mac AI (Apfel)](https://www.youtube.com/watch?v=wiQo9gayiqU), Better Stack, 2026-07-07
