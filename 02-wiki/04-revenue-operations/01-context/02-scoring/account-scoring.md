---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-27 | status: active | trust: trusted | weight: 0.75 | source: https://tundr.tech/ · 05-projects/complete-your-brain/history.md -->

**How well an account fits Tundr, from 0 to 100, read from LinkedIn, the job ads and the national contract the company applies.** [HYPOTHESIS] the weights are our reading of the eight case studies and the logo wall of tundr.tech of 2026-11-27, before any closed deal is read; they are re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | every employee in Italy, **10** | most of the staff in Italy, **5** | no staff in Italy, **0** |
| 2 | Industry | retail and fashion, manufacturing, multi-site services, **5** | another private sector, **3** | public administration, **0** |
| 3 | Size | 50 to 1,000 employees, **25** | 15 to 49, or 1,001 to 5,000, **13** | under 15 or above 5,000, **0** |
| 4 | Workforce | staff in stores, plants or clinics across several sites, **10** | one site with staff at a till, **5** | office or remote staff only, **0** |
| 5 | The role that opens the door | an HR manager, people manager or head of engagement who arrived in the last twelve months, **10** | an HR role present, **5** | no HR role, **0** |
| 6 | The technographic tell | a national contract with compulsory welfare, or meal vouchers and a welfare platform listed among the benefits in its job ads, **20** | welfare named in the job ads with no tool, **10** | no benefit named, **0** |
| 7 | Headcount growth | headcount up by a fifth or a new site opened in the last six months, **10** | growth in the last twelve months, **5** | flat or falling, **0** |
| 8 | Hiring into the function | several store, plant or clinic roles open, **10** | one role open, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the LinkedIn headcount by location, the registered office on the company register |
| Industry | the LinkedIn industry and the ATECO code |
| Size | the LinkedIn headcount, or the employees in the latest filed accounts |
| Workforce | the company's site and its store, plant or clinic locator |
| The role that opens the door | LinkedIn, people with HR, people or engagement titles and their start date |
| The technographic tell | the national contract named in the job ads, the benefits section of the job ads, and Tundr's list of 18 contracts with compulsory welfare |
| Headcount growth | the LinkedIn headcount change over six and twelve months, the news of a new site |
| Hiring into the function | the open roles on LinkedIn and the job boards |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
