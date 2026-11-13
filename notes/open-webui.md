---
title: "Open WebUI"
type: guide
line: "Put a chat window on top of Ollama so you and others can use local models in a browser, with sign-ups you approve and models you limit."
topic: "AI models"
tags: [local, ollama, chat, self-hosted]
aliases: ["Open Web UI", "private AI server", "local ChatGPT"]
related: []
updated: 2026-10-26
---

# Open WebUI

_Put a chat window on top of Ollama so you and others can use local models in a browser, with sign-ups you approve and models you limit._

Open WebUI is a chat page for [Ollama](ollama.md). A networking creator in 2024 used it to run their AI at home, with chat histories and several models ([NetworkChuck, 0:00](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=0s)). Any computer will do, but a graphics card makes it faster ([NetworkChuck, 2:38](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=158s)). Their demo used Llama 2, a local model ([NetworkChuck, 6:09](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=369s)).

1. **Install Ollama.** Test it by opening http://localhost:11434 in a browser. Localhost means this computer, and 11434 is the port, a numbered door. Then run `ollama pull llama2` and `ollama run llama2` ([NetworkChuck, 2:58](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=178s), [6:09](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=369s)).
2. **Install Docker.** Open WebUI runs in a Docker container, a packaged app that runs in isolation ([NetworkChuck, 8:19](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=499s)).
3. **Start Open WebUI.** One `docker run` command pulls it and points it at Ollama. It uses port 8080 ([NetworkChuck, 8:19](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=499s), [9:10](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=550s)).
4. **Sign up.** Open http://localhost:8080. The first account becomes the admin ([NetworkChuck, 9:32](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=572s)).
5. **Add models.** `ollama pull codegemma`, then pick it from the dropdown. You can add a second model to one chat, and mention one in a message to make it answer ([NetworkChuck, 10:08](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=608s), [11:07](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=667s)).

## Control who uses what

- **Approve sign-ups.** A new user waits as pending until the admin approves them ([NetworkChuck, 13:03](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=783s)).
- **Limit models and chats.** The admin can whitelist models per user and stop users deleting chats ([NetworkChuck, 13:53](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=833s)).
- **Make a restricted model.** A model file names a base model and a System prompt between triple quotes. The creator's school helper guides a student through an essay and refuses to write it ([NetworkChuck, 13:53](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=833s), [14:45](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=885s)).

**Careful:** Anyone with your machine's address can reach the sign-up page, so keep approval on ([NetworkChuck, 13:03](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=783s)).

## Extras

- Upload files, and use an image model such as llava to describe pictures ([NetworkChuck, 11:57](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=717s)).
- Make images by linking Stable Diffusion, run through Automatic1111 ([NetworkChuck, 19:23](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=1163s)).
- Chat inside Obsidian, a notes app, with the BMO Chatbot plugin ([NetworkChuck, 22:01](https://www.youtube.com/watch?v=Wjrdr0NU4Sk&t=1321s)).

## Sources

- [host ALL your AI locally](https://www.youtube.com/watch?v=Wjrdr0NU4Sk), NetworkChuck, 2024-05-03
