---
title: "Web scraping automations"
type: explainer
line: "Web scraping pulls listings off websites by machine. One creator pairs it with Apify and Make.com to find leads, jobs and content ideas."
topic: "Automation"
tags: [automation, scraping, leads]
aliases: ["apify", "web scraper"]
related: []
updated: 2026-10-26
---

# Web scraping automations

_Web scraping pulls listings off websites by machine. One creator pairs it with Apify and Make.com to find leads, jobs and content ideas._

Web scraping takes results off the internet by machine. Done by hand, you copy each entry down one at a time ([Jono Catliff, 0:00](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=0s)). One automation creator pairs two tools. Apify does the scraping. Make.com is an automation platform that joins many services ([Jono Catliff, 0:00](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=0s)). [n8n](n8n.md) is a similar tool.

## How it fits together

Apify has a store of ready-made scrapers, for Facebook, Instagram, TikTok and Reddit among others ([Jono Catliff, 1:34](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=94s)). The creator plugs Apify into Make.com and sends the results to a Google Sheet ([Jono Catliff, 0:00](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=0s), [11:39](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=699s)). Their workflows can be imported into your own Make account ([Jono Catliff, 1:34](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=94s)).

Apify can also crawl any site. For one specific site it needs custom code, so the creator builds a no-code scraper in Make.com instead ([Jono Catliff, 10:07](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=607s)).

## What the creator scrapes

- **Freelance jobs.** Scrape the listings, rate them against your interests, write a cover letter, and log it all in a sheet ([Jono Catliff, 4:40](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=280s)).
- **Business listings.** Scrape Google My Business or Yellow Pages. Then send each business a made-for-them SEO audit or content calendar, as a first gift of value ([Jono Catliff, 6:14](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=374s), [8:12](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=492s)).
- **Viral TikToks.** Keep a video when its views far exceed the poster's followers ([Jono Catliff, 14:41](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=881s)).
- **Job ads.** Companies hiring for a skill you sell are leads ([Jono Catliff, 17:37](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=1057s)).
- **Contacts.** An Apollo scraper exports emails past the export limit of Apollo's plan ([Jono Catliff, 18:57](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=1137s)).

A list of n8n automations includes one that scrapes Google Maps listings into Google Sheets and sends cold emails ([Jono Catliff, 0:30](https://www.youtube.com/watch?v=niHtZBNaJ58&t=30s)).

The creator keeps a person in the loop before anything is published ([Jono Catliff, 13:56](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=836s)).

**Careful:** read a site's and a tool's rules before scraping. Apollo's docs ask for a delay between scrapes ([Jono Catliff, 18:57](https://www.youtube.com/watch?v=Q2fIV5Joanw&t=1137s)).

A scraping library an agent can call: Scrapling.

## Sources

- [7 Web Scraping AI Automations You Should Steal (Apify + Make.com)](https://www.youtube.com/watch?v=Q2fIV5Joanw), Jono Catliff, 2024-11-06
- [The Only 12 n8n AI Automations You'll Ever Need (Steal These)](https://www.youtube.com/watch?v=niHtZBNaJ58), Jono Catliff, 2025-04-26
