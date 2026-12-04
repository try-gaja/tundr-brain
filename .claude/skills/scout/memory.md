---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | home, service pages, About, demo, partner, blog articles and case studies | curl -sL raw HTML: a Framer site, server-rendered, full text, no scraper credit, 24 reads | /brand renders its list by JavaScript, absent from the raw HTML |
| 2026-11-27 | company | the LinkedIn company page, the founders' profiles, the press | Exa search and fetch, 11 calls | none |
| 2026-11-27 | competitors | Coverflex and Satispay pages, server-rendered; third-party articles | curl -sL raw HTML, 22 reads; Exa fetch where curl got no answer | Zeno no answer to curl, pmi.it 403 and a paywall, guessed Satispay URLs 404 |
| 2026-11-27 | competitors | Edenred, WordPress behind a bot block | Firecrawl scrape, 3 calls | curl 403 three times |
| 2026-11-27 | competitors | pages rivals publish on the company | Exa search | none found |
| 2026-11-27 | voice | home raw HTML, colour tokens and type | curl -sL, 14 reads and 3 logo downloads | none |
| 2026-11-27 | voice | /brand shop list and the press kit Drive folder | Chrome, listing only | /brand renders no text to curl or Chrome; press kit files not downloaded from the signed-in browser |
| 2026-11-27 | voice | company and founders' LinkedIn posts | Exa fetch and search | none |
| 2026-11-27 | audience | case studies and blog posts on the site | curl -sL, 30 reads; an unencoded accent in the URL answered 404 until encoded | none |
| 2026-11-27 | audience | the Notion careers page | curl | JavaScript wall, 97 characters |
| 2026-11-27 | audience | LinkedIn jobs through job boards, press, founder interviews | Exa, 7 calls | none |
| 2026-11-27 | narrative | home, service, case and blog pages; App Store through the iTunes lookup, Google Play | curl -sL, 27 reads | none |
| 2026-11-27 | narrative | Meta and LinkedIn ad libraries | Chrome, 4 pages | Playwright held by another chat |
| 2026-11-27 | narrative | Trustpilot | none | curl 403, Exa empty |
| 2026-11-27 | audience, deeper pass | Reddit threads | Firecrawl search with includeDomains reddit.com, excerpts only | scrape unsupported, curl an empty shell, Exa fetch SOURCE_NOT_AVAILABLE |
| 2026-11-27 | audience, deeper pass | Trustpilot review page | Firecrawl scrape | curl 403 |
| 2026-11-27 | audience, deeper pass | contract texts, union papers, tax circulars | curl and Exa search | a LinkedIn job page 429 to curl |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
