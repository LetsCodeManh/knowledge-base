---
title: "WhatsApp with n8n"
type: guide
line: "Build a WhatsApp automation in n8n on Meta's test number first, then move to your live number without losing replies."
topic: "Automation"
tags: [automation, whatsapp, n8n, webhook]
aliases: ["WhatsApp Cloud API", "WhatsApp Business in n8n"]
related: []
updated: 2026-10-27
---

# WhatsApp with n8n

_Build a WhatsApp automation in n8n on Meta's test number first, then move to your live number without losing replies._

Build a WhatsApp workflow in [n8n](n8n.md) on a test number, then move it to a live business number. The move has its own
steps, below, and a workflow left pointing at the test number stops replying to new customers
([Samtash, Step 4. Plug Everything Into n8n](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%204.%20Plug%20Everything%20Into%20n8n)).

## Build with the test number

1. Make a Meta developer account, a Meta business portfolio and a Meta app with the WhatsApp product added
   ([n8n, Requirements](https://docs.n8n.io/integrations/builtin/credentials/whatsapp/#:~:text=Requirements)).
2. In the app, open WhatsApp, then API Setup, and generate an access token. n8n's WhatsApp Business Cloud node,
   which sends messages, takes that token and the Business Account ID
   ([n8n, Using API key](https://docs.n8n.io/integrations/builtin/credentials/whatsapp/#:~:text=Using%20API%20key)).
3. The WhatsApp Trigger node, which receives them, needs the App ID and App Secret from App settings, then Basic
   ([n8n, Using OAuth2](https://docs.n8n.io/integrations/builtin/credentials/whatsapp/#:~:text=Using%20OAuth2)).
4. The node can send a message, send a template, or upload, download and delete media
   ([n8n, Operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.whatsapp/#:~:text=Operations)).

The token from the dashboard lasts about 24 hours, so a workflow that worked yesterday can fail today
([Samtash, Step 2. Generate a Permanent Access Token](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%202.%20Generate%20a%20Permanent%20Access%20Token)).

## Why replies do not arrive

An app left unpublished (Development mode) accepts a send and answers success, but Meta does not deliver the message.
To publish, add a Privacy Policy address that opens a real page
([diegomoreira, 2. The silent killer: accepted does not mean delivered](https://dev.to/diegomoreira/shipping-whatsapp-cloud-api-to-production-the-gotchas-the-docs-dont-tell-you-47e6#:~:text=2.%20The%20silent%20killer%3A%20accepted%20does%20not%20mean%20delivered)).
n8n's steps end the same way: set the app's Privacy Policy and Terms of Service addresses and switch App Mode to Live
([n8n, Requirements](https://docs.n8n.io/integrations/builtin/credentials/whatsapp/#:~:text=Requirements)).

WhatsApp also delivers a plain text reply only after the customer wrote first. To message someone first, use an
approved template ([Samtash, Step 5. Important Meta Messaging Rules (Why "New" Numbers Don't Get Replies](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%205.%20Important%20Meta%20Messaging%20Rules%20%28Why%20%22New%22%20Numbers%20Don%27t%20Get%20Replies))).

## Swap to the live number

1. Business verification must be complete, and the number must not already be on the WhatsApp Business app
   ([Samtash, Step 1. Create and Verify Your WhatsApp Business Account](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%201.%20Create%20and%20Verify%20Your%20WhatsApp%20Business%20Account)).
2. Make a permanent token from a System User in Business Settings, with the messaging and management permissions
   ([Samtash, Step 2. Generate a Permanent Access Token](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%202.%20Generate%20a%20Permanent%20Access%20Token)).
3. Point the webhook, Meta's call to your n8n address, at the live number, not the test one. The two keep separate
   histories and settings ([Samtash, Step 3. Set Up the Webhook in Meta](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%203.%20Set%20Up%20the%20Webhook%20in%20Meta)).
4. In n8n, put the live number's Phone Number ID in the node. A Phone Number ID still on the test number is the most
   common reason new customers get no reply ([Samtash, Step 4. Plug Everything Into n8n](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%204.%20Plug%20Everything%20Into%20n8n)).
5. Activate the workflow, send a message from a phone, and check in Meta's Recent Logs that the message event reached your n8n address
   ([Samtash, Step 6. Activate and Test Your Live Flow](https://samtash.com/whatsapp-business-api-with-n8n/#:~:text=Step%206.%20Activate%20and%20Test%20Your%20Live%20Flow)).

**Careful:** a permanent token works until someone revokes it. Keep it in n8n's credentials, never in a chat, a screenshot or a commit.

## Sources

- [How to Successfully Set Up WhatsApp Business API With n8n (And Go Live 2026) - Samtash](https://samtash.com/whatsapp-business-api-with-n8n/), Samtash, 2026-10-27
- [WhatsApp Business Cloud credentials | Nodes | n8n Docsx-twitterdiscordlinkedinyoutube](https://docs.n8n.io/integrations/builtin/credentials/whatsapp/), n8n, 2026-10-27
- [WhatsApp Business Cloud | Nodes | n8n Docsx-twitterdiscordlinkedinyoutube](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.whatsapp/), n8n, 2026-10-27
- [Shipping WhatsApp Cloud API to production: the gotchas the docs don't tell you - DEV CommunityNavigation menuSearchSearchCloseMore...Copy linkEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeEnter fullscreen modeExit fullscreen modeCollapseExpandDropdown menuLike comment: Like comment: Comment buttonHot](https://dev.to/diegomoreira/shipping-whatsapp-cloud-api-to-production-the-gotchas-the-docs-dont-tell-you-47e6), diegomoreira, 2026-10-27
