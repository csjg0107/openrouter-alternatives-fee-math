# OpenRouter Alternatives: The Fee Math, the Privacy Trade-offs, and the One Gateway That Shows Its Work

Most "best OpenRouter alternatives" articles rank gateways by feature checklist. That skips the two questions that actually push teams off OpenRouter in the first place: how much the middleman takes, and where your prompts travel. Both have concrete answers, and a few of them contradict what the comparison tables imply.

Start with what changed recently. Stripe completed its acquisition of OpenRouter on November 10, 2026, with the product and roadmap reportedly unchanged. Then on November 22, researchers found that some inference providers weren't upholding the data policies they'd promised, and OpenRouter pulled three providers and withdrew zero-data-retention eligibility from 125 endpoints in one stroke. If your compliance review leaned on ZDR badges, you now need to re-verify them model by model — on any gateway, not just OpenRouter.

The baseline numbers for OpenRouter itself: a 5.5% fee on credit purchases (8% on Business), bring-your-own-key free up to $25,000/month of list-price inference then 5%, no self-hosting, and every request passing through their managed service. At $1,000 a month of usage, the credit fee alone is $660 a year. At $10,000 a month, $6,600. The token price underneath is roughly the same everywhere you go — what differs is the fee sitting on top of it.

## Every Vynaris plan, in one table

One of the alternatives deserves its own section early, because it attacks the fee problem directly. [Vynaris](https://vynaris.com/?via=i7m8f9h4) is an OpenAI-compatible routing gateway where every response carries a receipt: which model actually served the request, what it cost, and what the frontier model you originally asked for would have cost. It's also the only gateway I've found that publishes its billing rules as pledges rather than a marketing page.

Here are all the plans currently shown on the official site:

| Plan | Price | Billing | Key differences | Buy |
| --- | --- | --- | --- | --- |
| Prepaid credit | $20 / $50 / $100 / $250 / $500 top-ups | One-time; credit never expires | Full router with `model: auto`, per-request receipt, spend caps per key. Routing fee: 3% of provider cost until your monthly usage passes $500, then 1% for the rest of the month | [sign up and add prepaid credit](https://vynaris.com/?via=i7m8f9h4) |
| S plan | $20/month | Monthly; each renewal adds credit to your balance | Same router, on autopilot — no manual top-ups | [start on the S plan](https://vynaris.com/?via=i7m8f9h4) |
| L plan | $50/month | Monthly; each renewal adds credit to your balance | Everything in S, plus the four privately hosted uncensored models and the option to pay in Monero (XMR, +20%) straight to their wallet, no payment processor involved | [start on the L plan](https://vynaris.com/?via=i7m8f9h4) |
| XL plan | $150/month | Monthly; each renewal adds credit to your balance | Everything in L with a larger monthly credit allotment | [start on the XL plan](https://vynaris.com/?via=i7m8f9h4) |
| Enterprise self-host | $5,000/year | Annual | The gateway installed on your own infrastructure, routed through your own provider accounts at your rates — Vynaris never appears in the compute bill | [review the enterprise details](https://vynaris.com/?via=i7m8f9h4) |

Three things to know before you click: there is no free signup credit, and a human has to add at least $20 before the first billable request. The hosted uncensored models are only available on the $50 and $150 monthly plans — not on top-ups or the $20 plan. And the uncensored tier has its own published rates, e.g. Qwen3.6-35B at $1.00/$5.00 per million input/output tokens, DeepSeek-V4-Flash at $2.00/$11.00, GLM-5.3 at $5.00/$20.00, all 128K context, with transcript storage forced off on those requests.

## The fee math, run to the end

Here's the comparison most roundups stop short of. Assume a steady $1,000/month of model spend and look at the gateway's cut over a year, using each vendor's own pricing page:

- OpenRouter: 5.5% on credits → **$660/year**
- Requesty: 5% markup → **$600/year**
- Cloudflare AI Gateway: 5% on Unified Billing credits → **$600/year**
- Portkey: $49/month base → **$588/year**
- Vercel AI Gateway: $0 token markup, but paid add-ons ($0.10 per 1,000 requests for zero-data-retention routing or provider allowlists, $0.05 per 1,000 traces)
- LiteLLM self-hosted: no fee — you pay for servers and someone to maintain them
- Vynaris: 3% on the first $500, 1% after → 3% × $500 + 1% × $500 = **$20/month, $240/year**

The shape matters as much as the level. Percentage fees grow linearly with your spend forever. Vynaris's fee flattens after $500/month — at $2,000/month it's $30, at $5,000 it's $60, always trending toward 1%. And the difference versus OpenRouter is not small: at $5,000/month, you're comparing $60 against $275, every month.

One honest counterpoint: self-hosting LiteLLM is genuinely free in fees, and it's the right answer for some teams. The hidden cost is people. Someone owns upgrades, monitoring, and key rotation, and with a 62,000-star repo logging 2,000+ commits a month, "upgrade fatigue" is a real line item. If you have a platform team, take the free gateway. If you don't, $240 a year is cheaper than the engineer-hours.

## What the receipt actually looks like

Every Vynaris response ships a `vynaris` JSON block plus headers like these (taken from their docs):


x-vynaris-request-id: req_8f2a91
x-vynaris-served-model: qwen3-8b-ft
x-vynaris-cost-usd: 0.000418
x-vynaris-baseline-usd: 0.0182
x-vynaris-saved: 98%


You send a frontier model name or `model: auto`; if the router substitutes a smaller model, the substitution is disclosed in the response, not buried. The `/v1/usage` endpoint gives per-request cost against direct-equivalent cost, and `/v1/ledger` is an append-only record of deposits and usage. That last part matters if procurement ever asks you to audit AI spend — most gateways give you a dashboard, not an exportable, per-request accounting trail.

Is right-sizing real? The published research says the mechanism works: FrugalGPT (arXiv:2305.05176) showed cascades matching GPT-4 accuracy at up to 98% lower cost on evaluated tasks; RouteLLM (arXiv:2406.18665) kept roughly 95% of GPT-4 performance on MT-Bench at about 85% lower cost; Hybrid LLM (arXiv:2404.14618, ICLR 2024) moved 40% of queries to a small model with no measured quality drop. Your traffic will differ from any benchmark, which is exactly why the per-request receipt is the right design — you verify savings on your own workload instead of trusting someone's table.

## A pricing trap the comparison tables miss

Frontier models cost the same everywhere. Claude Sonnet 5, GPT-5, and Gemini 2.5 Flash carry identical list prices across OpenRouter, Vercel, and Requesty, so the gateway fee decides your bill — that part of the comparison tables is correct.

Open-weight models do not behave this way. One tested example: DeepSeek V3.2 output cost $0.38 per million tokens on OpenRouter and $1.85 on Vercel — a 4.9× gap, driven by which host runs the weights, not by the gateway's headline fee. So before you switch to any "zero markup" gateway, price your actual model list on that gateway, not just the fee. A 0% fee on a 4.9× token price is a worse deal than 5.5% on the cheap price. Vynaris bills routed models at the upstream provider's list price plus the routing fee, which sidesteps this particular trap, but the general advice holds for the whole market.

## Where Vynaris will disappoint you

An honest recommendation includes the reasons to walk away:

- **No free ride.** Signup includes no credit; $20 is the floor for a first billable request. If you want to evaluate with someone else's money, look elsewhere.
- **Narrow catalog.** The public pricing table lists roughly 30 major models. OpenRouter claims 600+ models across 80+ providers, and Requesty's models endpoint returned 809 routes. If you need long-tail or niche models, this isn't your shelf.
- **Anthropic wire format isn't native yet.** The Anthropic SDK works via a `base_url` override to the OpenAI-compatible endpoint, but the native `/v1/messages` format is documented as pending. Claude Code and Cursor work fine today through the documented harness configs.
- **The 3% intro fee.** It's below OpenRouter's 5.5% and Requesty's 5%, but LiteLLM's 0% wins on fee level alone if you can absorb the ops burden.
- **Uncensored access is plan-gated.** If that's why you came, prepaid credit and the $20 plan won't get you there.

## Privacy and payment, without the marketing gloss

By default, keys are metadata-only: request details like models, token counts, cost, and latency are kept, but content is not. If you manually enable additional providers for a key, those providers may retain content under their own policies, and Vynaris will then store full request/response pairs for debugging and routing improvement — that's disclosed on their privacy page rather than hidden in terms. On the hosted uncensored models, transcript storage is forced off regardless of key settings; only billing and reliability metadata are retained.

For payment, the $50 and $150 plans can be paid in Monero at a 20% premium, sent directly to their wallet with no payment processor in the path, credited after two network confirmations. Cards and stablecoins go through a merchant-of-record partner. It's a niche feature, but nobody else in this comparison offers it at all.

The operational behavior is also worth noting, because most gateways fail silently in ways that burn money. A 402 means your balance hit zero: the request was never sent upstream and nothing was charged, so retrying is pointless — top up. A 502 means upstream failure, where retrying is reasonable. Keys are 55 characters, shown once, revocable individually, with optional per-key spend caps. Balance can never go materially negative.

## When a different alternative is the better answer

Some of these gateways do things Vynaris doesn't attempt:

- **LiteLLM** — MIT-licensed Python SDK and proxy, 100+ providers through your own keys, virtual keys, budgets, and fallbacks you configure in code or YAML. Pick it when strict data residency demands the gateway live in your own cluster and you have someone to run it.
- **Requesty** — the closest hosted like-for-like swap, with EU data residency on every plan and 295 routes pinned to regions via host-first model IDs like `bedrock/claude-sonnet-5@eu-central-1`. Expect to rewrite every model string when you move. It charges 5%.
- **Vercel AI Gateway** — zero token markup, same `provider/model` IDs, 499 catalog entries from 51 owners, billed alongside the rest of your Vercel usage. Sensible if you're already all-in on Vercel; just re-price open-weight models per the trap above.
- **Cloudflare AI Gateway** — free core analytics, caching, and rate limiting across 20+ providers. Good fit if you want observability more than a catalog swap; several features are still labeled beta in their docs.
- **Portkey** — routing, guardrails, and audit logs in one managed product at $49/month, with a path to self-hosting. Worth noting their open-source gateway repo went quiet recently, and the roadmap now follows its new owner.
- **Amazon Bedrock** — for teams that have already decided everything lives in AWS contracts.
- **Staying on OpenRouter** — if you're prototyping and want one bill across hundreds of models, a 5.5% fee is cheaper than running infrastructure. Just don't rely on ZDR claims without re-checking them after the November 22 endpoint withdrawals.

## The short version

If your priority is the widest catalog or self-hosted control, LiteLLM or Requesty will serve you better than anything here. If you route high-volume mixed traffic and want the fee to shrink as you grow — while seeing, on every single response, what model answered and what it saved you — Vynaris is the only gateway in this field built around proving it. Lock-in is low by construction: the API is OpenAI-compatible, so leaving means changing one line of base URL, and their published shutdown terms promise 90 days' notice with unused credits refunded.

If that trade sounds right, 👉 [pick your plan on Vynaris](https://vynaris.com/?via=i7m8f9h4) — start with a $20 top-up to verify the receipt math on your own traffic before committing to anything monthly. The credit doesn't expire, and the worst case is you learn your exact routing savings for the price of a lunch.
