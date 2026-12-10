<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Abhay Sharma, backend engineer" />
</p>

<p align="center">
  <a href="https://abhay-portfolio.pages.dev">Portfolio</a> ·
  <a href="https://abhay-portfolio.pages.dev/blog/">Blog</a> ·
  <a href="https://abhay-portfolio.pages.dev/projects/">Projects</a> ·
  <a href="https://linkedin.com/in/abhaysharma12">LinkedIn</a> ·
  <a href="https://x.com/letmecodeee">X</a>
</p>

I build backends and care about the boring parts: correctness under retries, latency, and what happens at 3 a.m. when something fails. I work at Ecowell India on a production service app, and I study at IIT Madras.

## Featured

**[PayRail](https://github.com/Git-of-abhay/payrail)** · Python, Flask, PostgreSQL
Money transfers that can't double-spend. Row locks taken in account order, `Idempotency-Key` retries, a transactional outbox, and HMAC-signed webhooks with SSRF checks. Load-tested on one laptop at 1,000 transfers/s with zero failures.

**[Mini Redis](https://github.com/Git-of-abhay/mini-redis)** · Python, asyncio
A Redis-compatible server written to learn how Redis works: RESP, TTL, LRU eviction, MULTI/EXEC, and an append-only file. It reaches about half of real Redis 7.2.4's throughput in my benchmark (SET 52%, GET 56%).

**[CF Insights](https://github.com/Git-of-abhay/cfinsights)** · React
Analytics for Codeforces profiles.

## Production work

At Ecowell (private code) I cut a screen's response time from 6.7 s to 0.15 s, about 45× on half a CPU. The write-up, with the before and after numbers, is on the blog: [How I made Ecowell 40 times faster on half a CPU](https://abhay-portfolio.pages.dev/blog/how-i-made-ecowell-40-times-faster-on-half-a-cpu/).

## Open source

Working through small, well-scoped issues in other people's projects:

| Repo | Change | Status |
|---|---|---|
| [herdr-jev](https://github.com/flaviomartil/herdr-jev) | [`--version` reads from `package.json`](https://github.com/flaviomartil/herdr-jev/pull/30) | open |
| [herdr-jev](https://github.com/flaviomartil/herdr-jev) | [tests for the bounded file readers](https://github.com/flaviomartil/herdr-jev/pull/31) | open |
| [herdr-jev](https://github.com/flaviomartil/herdr-jev) | [tests for office room assignment](https://github.com/flaviomartil/herdr-jev/pull/32) | open |

## Right now

- Building more backend projects in public, one idea at a time
- Learning how databases and caches fail, then writing it up on the [blog](https://abhay-portfolio.pages.dev/blog/)
- Competitive programming on Codeforces as `unlinked_list` (peak 1218) and Meta Hacker Cup 2025 Round 2

## Stack

**Languages** Python · JavaScript/TypeScript · C++ · SQL  
**Backend** Node.js · Express · Flask · Django · PostgreSQL · Redis concepts  
**Frontend and mobile** React · React Native (Expo) · Next.js  
**Tools** Git · Docker · AWS (EC2) · Render · Cloudflare

## Ask me about

Idempotent APIs, why a database call is the real bottleneck, and how to make a service fast on a very small server.
