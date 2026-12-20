# Tip the Room

**An AI agent settles the money for small shows: fans place a PayPal hold, and everyone is charged only if enough join by the deadline.**

**[Try it in your browser](https://tip-the-room.pages.dev)** (no sign-up) · [Watch the 2:44 video](https://youtu.be/g3QXUhDtc4Y) · [How it works](#how-it-works) · [Limits](#what-this-does-and-does-not-show) · [Run it yourself](#run-it-yourself)

[![Two sample shows, Juniper Vale and Marlow Finch, shown as lit marquee signs while the first fans take their holds; the page tag reads PayPal sandbox, sample shows](docs/demo.gif)](https://tip-the-room.pages.dev)

<sub>A recording of the live site. Both shows are fictional, and the fans' holds are real PayPal sandbox holds.</sub>

> [!IMPORTANT]
> **PayPal sandbox only: play money, no real money moves.** This was built for the PayPal AI Hackathon (2026). Every artist, room and fan in the demo is fictional.

The AI never moves money. Every capture (charge), cancel, payout and refund must pass a plain-code check in [`src/core/guard.ts`](src/core/guard.ts) against five rules the artist signed and froze, and anything outside those rules waits for the artist to approve. The [57 test files (879 tests)](tests/) pass with `npm test`.

## What you can do

- **Hold a spot** at a sample show with the PayPal sandbox popup. Your hold is not a charge.
- **Check pace now** to jump forward in time. If a show is behind, the AI proposes lowering the target or extending the deadline, and waits for the artist to press and hold to approve.
- **Skip to the deadline** to watch a full show charge every hold and pay the room, the opener and the artist in one PayPal payout batch, while the other show misses its target and cancels every hold.
- **Start your own show** by typing one sentence. The AI drafts it, code checks every amount against your sentence, and you sign the rules. You get a share link and QR code.
- **Read the ledger** on a show's page: every hold, charge, cancellation and payout with its PayPal sandbox id, plus a log of which signed rule allowed each step.

The step-by-step judge walkthrough is in [docs/details.md](docs/details.md#what-a-judge-can-do-about-5-minutes).

## How it works

```mermaid
flowchart LR
  A[Fans hold spots] --> B[Show page]
  B --> C[Agent on a Cloudflare Durable Object]
  C --> D[Mandate guard]
  D --> E[PayPal sandbox]
  F[Workers AI] -. drafts and notes .-> C
```

| Part | Code | What it does |
|---|---|---|
| Mandate | [`mandate.ts`](src/core/mandate.ts), [`rules.ts`](src/core/rules.ts) | The five signed rules, frozen and hashed so they cannot change afterwards |
| Guard | [`guard.ts`](src/core/guard.ts) | Allows, blocks or asks for approval on each money action, and names the rule behind the answer |
| Agent | [`campaign-agent.ts`](src/worker/do/campaign-agent.ts), [`executor.ts`](src/agent/executor.ts) | One agent per show, woken by alarms for pace checks and the deadline |
| PayPal | [`src/paypal/`](src/paypal) | A small REST client for holds, captures, voids, payouts and webhooks |
| AI | [`ai-jobs.ts`](src/agent/ai-jobs.ts) | Drafts the show, proposes pace fixes and writes settlement notes. A built-in template takes over if the AI is down or its daily budget is spent |

The five rules: fans are only held until the target is reached; then every hold is charged; everyone is paid the split they signed; if the deadline passes short, every hold is cancelled; and the agent asks the artist first before changing the target or deadline, or refunding. Every money call is idempotent, so a retry cannot pay twice.

More on charging time, tools and the PayPal Agent Toolkit evaluation is in [docs/details.md](docs/details.md#how-it-works).

## What this does and does not show

- **Sandbox only.** Fictional shows and play money. Real artists would need PayPal's [multiparty platform](https://developer.paypal.com/docs/multiparty/) and live credentials, which this project does not have.
- **Charging can fail late.** PayPal guarantees held funds for 3 days of the 29 a hold lasts. A show is charged when it tips, so a late charge can fail and is recorded as a failed charge. The 21-day campaign cap is a design choice that keeps shows inside the 29 days.
- **Renewing holds is unverified.** Real fans' holds are not renewed.
- **Demo capacity is capped** to stay on Cloudflare's free tier. When a cap is reached, the page says so and when it refills.

The [complete list of limits](docs/details.md#known-limits) covers webhooks, read limits, payouts and calling a show off.

## Run it yourself

You need Node 22.13 or later. The tests need no network.

```bash
npm install
npm test            # 879 unit tests across 57 files, no network
npm run typecheck   # type check for the site and the Worker
npm run build       # needs VITE_API_BASE set to an https URL
```

Running against PayPal needs a sandbox app with a US business account and Payouts enabled. Setup, the sandbox check and the local Worker are in [docs/details.md](docs/details.md#run-it-locally).

## Credits

Marquee signs use [three.js](https://threejs.org) and [GSAP](https://gsap.com); the ledger uses [AG Grid Community](https://www.ag-grid.com). Which model did what is in the [build log](docs/build-log.md).

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
