# GRAIVI

**This repo is GRAIVI's public showcase, not its source.** The code lives on Cursor Origin, which is part of the Grok Build toolchain.

## What it is

GRAIVI is a desktop dashboard for crypto trading (the name plays on gravy train, plus AI). Every real trade is started by the user. A paper AI Trader is driven by an AI Signal system, so I can compare that book with live Trading without the app placing a live order. I am already building with Grok: Cursor agents on Cursor Origin write the code, and Grok Bot reviews and runs operations. I plan to release it as a product once it has proven itself.

- **Builder:** Vinnie Vivace, X [@vinnievivace](https://x.com/vinnievivace)
- **Team:** one human developer, Cursor agents, and Grok Bot

## Key features

### Multiple portfolios

The desk keeps four named books side by side: Trading, Ledger, Paper and AI Trader. Trading is a watch-only live wallet. Ledger is a cold wallet. Paper is a manual paper book. AI Trader is a paper book. The portfolio view charts all four, and they are compared on total value. Trading and Ledger are read-only in the app: the desk never signs or broadcasts a transaction, so every real trade is started by the user. The AI Trader book is built only from its own paper fills, voids and cashflows; it never reads live wallet balances. Reports can place Trading and AI Trader side by side, including a review of their swaps.

### Copy trading

Copy trading watches wallets attached from a portfolio account, on Ethereum, Robinhood Chain or Solana, and can be turned on or off. The only documented mode is shadow: the desk records a shadow log of copy-trade events, and a mirror does not fill. There is no signer on this path. Real trades stay user-initiated.

### AI Signal system

The AI Trader is paper only: it does not place live orders. It is driven by four chart-signal systems: support and resistance zones (Z), moves (M), reversals (R), and custom (C). Each has a switch in Settings (Zones, Moves, Reversals, and Custom). A system fills only while its switch is on.

![Token chart: AI Trader buy and sell markers, support and resistance lines, and the Z, M, R, C signal toggles](images/signals.png)

*Token chart: AI Trader buy and sell markers, support and resistance lines, and the Z, M, R, C signal toggles.*

#### Support and resistance zones (Z)

This system finds support and resistance as bands on the chart, each drawn as a ribbon around a centre. It builds those zones from recent swing points, keeps a limited number on each side of the price, and scores them by how often and how recently they have been touched. A zone can fire a buy or a sell in four ways: a sell when support breaks down, a buy when support is reclaimed, a sell at the centre of resistance, or a buy when price breaks out through resistance. A breakout can be dropped if price closes back inside the band. Zones are also painted on the watchlist, and they are measured for favourites, the open chart, and held tokens that are not tiny.

#### Moves (M)

Moves can be previewed on the token chart and turned on or off in Settings. When a move signal fires and its switch is on, it can fill a paper trade the same way as the other systems.

#### Reversals (R)

Reversals look for a turn in the price: a V on the chart, from a pivot out to an extreme and then to the point it fires. That V is what gets drawn, not a shaded time window. The bounce is the first leg of that V, adjusted by a setting. When a reversal fires and its switch is on, it can fill a paper trade.

#### Custom (C)

Custom can be previewed on the token chart and turned on or off in Settings. When a custom signal fires and its switch is on, it can fill a paper trade the same way as the other systems.

#### From a signal to a paper trade

A fire that may fill is plotted, then dispatched, then the paper book is filled. Each fill writes a swap into the AI book before the AI BUY or AI SELL card appears; if that write fails, the card is not shown. Size is a configured share of the AI book's stablecoin on a buy, or of its token balance on a sell. Notices posted into the app do not fill, and GRAIVI does not choose a buy or a sell or run a second trader.

## Screenshots

![Portfolio view: the Trading, Ledger, Paper and AI Trader chart, the daily Goal ring, a token chart showing support and resistance zones, and a sidebar of AI Trader signals](images/portfolio.png)

*Portfolio view: the Trading, Ledger, Paper and AI Trader chart, the daily Goal ring, a token chart showing support and resistance zones, and a sidebar of AI Trader signals.*

![Token chart settings, with tabs for Volume, S/R zones, moves, reversals, AI trades and warnings](images/chart-settings.png)

*Token chart settings, with tabs for Volume, S/R zones, moves, reversals, AI trades and warnings.*

![Watchlist across ETH and Robinhood Chain tokens](images/watchlist.png)

*Watchlist across ETH and Robinhood Chain tokens.*

![Reports: the AI Trader review comparing the real Trading swaps with the paper AI Trader swaps](images/ai-trader-review.png)

*Reports: the AI Trader review comparing the real Trading swaps with the paper AI Trader swaps.*

## How it is built

Cursor agents on Cursor Origin write the code. Grok Bot is my review and operations partner. The rule that holds it together is that nothing is built from chat. Every feature or fix starts as a proposal: one markdown file in a vault that is the single source of truth.

1. **Draft** — Cursor writes a small, single-purpose proposal with testable Done clauses and non-goals.
2. **Review** — Grok Bot and Cursor review and sign each revision. The loop is capped at 10 rounds, and a proposal still unsigned at round 5 gets split.
3. **Agreed, then approved** — Three parties sign: Grok, Cursor and me. Only I can approve, and approval is refused while any open question is unanswered.
4. **Built** — Cursor builds from the file and reports each Done clause as met or open.
5. **Watching, then verified** — Checks that need time are registered with a date and an owner, then passed or failed on evidence.

- Inputs sections list every outside file or prompt a proposal depends on, each with a committed copy and a hash. Approval and review refuse if one is missing or changed.
- A push webhook wakes Grok Bot when Cursor pushes a revision, and wakes Cursor when Grok pushes feedback. Neither side polls, and I never relay between them.
- Long soaks and run-time events are kept out of the build. They become dated, owned post-build checks, graded overnight on the idle app.

Grok Bot also runs the operational side. A webhook desk relays goal and price alerts to my chat and is read-only: it never trades and never edits rules. A scheduled X scan posts plain-prose news notices into the app only when something material turns up, and stays silent otherwise. Bugs and feature requests logged from inside the app are tracked in Linear, then routed as below.

## From in-app report to shipped fix

This is the Linear workflow I run. An issue either gets a direct fix from an agent or is escalated into a formal proposal. I do not have a split of how many took each path. Of the 88 issues in the GRAIVI Linear project, 81 are done, 6 are todo and 1 is in the backlog, as of 6 Dec 2026.

```mermaid
flowchart TD
  capture[In-app capture] --> triage[Agent triage]
  triage --> route{Routing}
  route -->|small, well-understood| auto[Autonomous fix]
  route -->|broader or riskier| proposal[Formal proposal]
  auto --> close[Close the loop]
  proposal --> close
```

1. **In-app capture** — Bugs and feature requests are logged from inside GRAIVI straight into Linear, with context attached.
2. **Agent triage** — Agents review each new issue, then reproduce it, size it and check it for duplicates.
3. **Routing** — Small, well-understood fixes are resolved autonomously by an agent. Anything broader or riskier is escalated into a formal proposal that goes through the three-party review (Grok, Cursor and the developer) before any build.
4. **Close the loop** — Each issue links to its fix or proposal, and is closed once verified.

## The numbers

A webhook desk relays goal and price alerts to chat, and bugs and feature requests are logged from inside the app into Linear.

| | |
| --- | --- |
| **550** app commits | since 1 Sep 2026 |
| **88** Linear issues | captured in-app; 81 done |
| **20** proposals | since 2 Dec 2026, 2 archived |

Of 18 active proposals as of 6 Dec 2026, 12 are built; the rest are verified, watching, agreed, draft, or split. The vault has 392 commits between 1 and 5 Dec.

## Dogfooding the loop

I already run Grok Build and Grok Bot as part of shipping GRAIVI, so the loop is something I test every day. When the board called a build never started while an agent was already at work, I stopped treating the status field as the whole story: the board now reads the log, commits and the worktree before it says what is going on. Stall checks also reported ok on approved proposals that had gone quiet. A first-class agent run state — running, waiting, failed, finished — and webhooks for run start, stop and error would close those gaps. Tight, single-purpose briefs still work best; a question mid-build usually means the proposal was too broad, so I split it.

Builders access would let me put new models into this review loop early, and report which ones hold up against tight Done clauses. I would also write up the proposal loop — statuses, three-party sign-off, Inputs hashes and webhook handoffs — as a pattern other solo builders can copy, and keep sending evidence from daily use of Grok Build and Grok Bot.

## Contact

X: [@vinnievivace](https://x.com/vinnievivace)

GRAIVI gives information and tools. It does not trade for anyone and nothing here is financial advice.
