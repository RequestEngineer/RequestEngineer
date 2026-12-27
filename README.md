![RequestEngineer · Backend Developer](./header.svg)

**Hi, I'm Andrey.** I build backend services in TypeScript and NestJS. I like working on the parts of a system where timing matters. What happens if two requests try to spend the same balance? What if a stream ends before the provider reports the final cost?

Message me on Telegram at [@RequestEngineer](https://t.me/RequestEngineer).

### [AI Gateway](https://github.com/RequestEngineer/ai-gateway)

One API for text and media models. The gateway reserves funds in PostgreSQL before calling a provider. When a stream ends without a final usage report, the charge stays open for review. I built a React dashboard to inspect those requests and manage customer keys.

[Explore the ledger](https://github.com/RequestEngineer/ai-gateway/blob/main/apps/api/src/core/ledger.service.ts) · [Read the concurrency tests](https://github.com/RequestEngineer/ai-gateway/blob/main/tests/integration/accounts.test.ts)

### [QuantForge](https://github.com/RequestEngineer/QuantForge)

How can every closed trade be profitable while the portfolio loses money? I built a Python simulator to explore that question. It tracks partial fills, fees and open inventory across 81 synthetic scenarios.

[Try the interactive backtest](https://requestengineer.github.io/QuantForge/) · [See how the ledger is tested](https://github.com/RequestEngineer/QuantForge/blob/main/tests/test_scenarios.py)

### Selected projects

| Project | What I built |
| --- | --- |
| [MiniAds](https://github.com/RequestEngineer/tg-ads-backend) | A video analytics API that batches playback events with Redis and BullMQ and records views in ClickHouse. |
| [Butcher Hero Digest](https://github.com/RequestEngineer/butcher-hero-digest) | A daily roundup of game discussions with links to the original comments. [Read a sample in Russian](https://github.com/RequestEngineer/butcher-hero-digest/blob/main/examples/2026-12-10.md). |
| [amoCRM Lead Manager](https://github.com/RequestEngineer/amocrm-lead-manager) | A Vue interface for creating and browsing deals through a NestJS API. |
| [Short URL](https://github.com/RequestEngineer/shortUrlApi) | A link shortener with custom aliases, expiration dates and click counts. |

### [Interactive timeline](https://github.com/RequestEngineer/historycomponent)

One of my favorite frontend projects. Picking a period rotates the dial, animates both years and switches the event carousel. The tricky part was keeping all three in sync when someone clicks through several periods quickly.

<details>
<summary>Preview the timeline · React, GSAP and Swiper</summary>

![A circular timeline showing 1990 to 2000 with a carousel of events below](./history.png)

</details>
