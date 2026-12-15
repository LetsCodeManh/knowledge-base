---
title: "Google credentials in n8n"
type: guide
line: "Connect Drive, Gmail, Docs and Sheets to n8n: make a Google Cloud project, a client ID and secret, then switch on each Google app you want."
topic: "Automation"
tags: [automation, google, credentials]
aliases: ["n8n google oauth"]
related: []
updated: 2026-10-26
---

# Google credentials in n8n

_Connect Drive, Gmail, Docs and Sheets to n8n: make a Google Cloud project, a client ID and secret, then switch on each Google app you want._

To let [n8n](n8n.md) use your Google apps, you set up a Google Cloud project. In it you make a client ID and secret. Then you switch on each app's API, the door that lets n8n talk to that app. One creator does it in under five minutes ([Nate Herk | AI Automation, 0:00](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=0s)).

**Careful:** the client secret is a password for your Google data. Keep it out of shared screenshots and files.

## 1. Start in n8n

1. In a Google node, create a new credential. n8n asks for a client ID and a client secret ([Nate Herk | AI Automation, 0:00](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=0s)).
2. Open n8n's docs from there. They send you to a Google Cloud account ([Nate Herk | AI Automation, 0:00](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=0s)).

## 2. Make the project and its consent screen

3. In Google Cloud, create a project and give it a name ([Nate Herk | AI Automation, 0:20](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=20s)).
4. Under APIs and Services, open the OAuth consent screen. Name it and add a support email ([Nate Herk | AI Automation, 0:20](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=20s)).
5. Leave the scopes as they are. Add your own email as a test user, or publish the app ([Nate Herk | AI Automation, 0:20](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=20s)).

The consent screen tells Google that n8n may reach things in your account ([Nate Herk | AI Automation, 0:20](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=20s)).

## 3. Make the client ID and secret

6. Open Credentials, then create a credential: an OAuth client ID, type "web application" ([Nate Herk | AI Automation, 1:26](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=86s)).
7. n8n shows an OAuth redirect address. Copy it and paste it into the authorized redirect field ([Nate Herk | AI Automation, 1:26](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=86s)).
8. Create it. Paste the client ID and secret into n8n, then click "Sign in with Google" and pick the test-user account ([Nate Herk | AI Automation, 1:26](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=86s)).
9. The credential goes green once the account is connected. You can reopen the client in Google Cloud to copy the ID and secret again ([Nate Herk | AI Automation, 1:26](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=86s)).

## 4. Switch on the API

Green is not enough: no data comes back yet. In Google Cloud, open enabled APIs and services, find the app (Google Drive, say) and click enable. Then refresh n8n ([Nate Herk | AI Automation, 2:40](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=160s)).

## The next Google app

For Gmail, create a new credential and sign in with Google. Then enable the Gmail API ([Nate Herk | AI Automation, 3:15](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=195s)). Docs, Sheets and Slides work the same way ([Nate Herk | AI Automation, 3:56](https://www.youtube.com/watch?v=3Ai1EPznlAc&t=236s)).

## Sources

- [Set up Google Credentials in n8n in 5 minutes (2025)](https://www.youtube.com/watch?v=3Ai1EPznlAc), Nate Herk | AI Automation, 2024-11-29
