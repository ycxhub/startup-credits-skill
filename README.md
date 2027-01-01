# startup-credits-skill

A portable agent skill for **bulk-applying a startup to every startup credit and discount program it qualifies for** — cloud credits, AI infrastructure, dev tools, SaaS — without ever inventing an answer, plus triaging post-application replies to actually claim the credits.

Works with any agent that can drive a browser and ask the human questions: **Devin, Cursor, Codex, Claude Code**, or a human following it manually.

Battle-tested in production: 350+ programs cataloged, ~280 triaged and 28 applications submitted for a real Series A startup, followed by Gmail response triage, email-only follow-ups, and granted-tier verification.

## Contents

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill itself: fact-gathering questions, triage rules (including upfront credits vs. spend-matched/discount checks), fill/review/submit workflow, ledger template, post-application inbox triage & email-only follow-ups, Exa deep discovery schema, browser mechanics, eligibility-case writing |
| [`startup-credits.md`](startup-credits.md) | Bundled snapshot of the merged catalog as of 2027-01-01: 385 standing programs (285 from `startupcredits.fyi` + 100 additional verified programs) plus a separate dated `Limited-Time & Seasonal Offers` section (22 active offers with expiry dates), also hosted at [ycxlabs.com/startup-credits.md](https://ycxlabs.com/startup-credits.md) |

## What the skill does

1. **Asks the human everything once** — a 14-question fact sheet covering what the forms actually ask (funding, customers, usage volumes, GPU needs, willingness boundaries including email-only vs. calls and upfront credits vs. cashback/discounts), each answer tagged by source: human-stated / public / agent-assumption / missing.
2. **Triages the whole program list before filling anything** — cap failures, partner-gated, upfront credits vs. spend-matched/discount-only offers, signup-gated, card-gated, misfits, clean form-fills — biggest value first.
3. **Fills and reviews one form at a time** — complete answer set shown before every submission, per-form approval, nothing invented, nearest-option guessing forbidden.
4. **Keeps a ledger** — every program with status, offer type, verbatim confirmation texts, exact skip reasons, and a running dollar summary ($ applied · $ pending · $ on hold · $ ineligible).
5. **Triages post-application replies into a claimable to-do list** — buckets Gmail responses (ready to claim with redemption deadlines, already active, needs call/reply, declined), drafts no-call email-only follow-ups, and verifies granted tiers against published startup offers (drafting pushback when only a base signup tier is granted).
6. **Writes the eligibility case** when the human delegates wording — strictly from facts they provided or the company publishes.
7. **Discovers new $500+ standing programs and active seasonal offers ($100+ or 50%+ off)** using Exa `/search` (`type: "deep"`), formats them in the filter-ready semicolon-separated `Eligibility` schema, and tracks expiry dates in a separate dated section (pruning expired promos on weekly runs).

## How to use it

- **Devin / Claude Code / Cursor / Codex:** copy `SKILL.md` (and `startup-credits.md`) into your agent's skills/context and ask it to apply for startup credits for your company. The skill tells the agent what to ask you.
- The live merged catalog is at [ycxlabs.com/startup-credits.md](https://ycxlabs.com/startup-credits.md); the bundled `startup-credits.md` snapshot ensures the data survives even if hosted URLs change. Treat amounts as of the snapshot date and re-verify per program.

## Hard-won lessons baked in

- **Verify granted tiers vs. advertised offers** — vendors often auto-grant a base signup tier (e.g. $20/mo) instead of the advertised startup tier (e.g. $20K); push back over email with the published offer and submitted eligibility facts.
- **Distinguish upfront free credits from spend-matched cashback or discount-only offers** before investing application or follow-up time.
- **No-call, email-only follow-ups** — answer scoping questions proactively in writing and ask to complete credit approval asynchronously.
- **Track redemption deadlines** — promo codes and activation windows (e.g. 30-day codes, 90-day usage milestones) expire fast if buried in an inbox.
- SurveyMonkey and Vue forms ignore JavaScript autofill entirely — visual filling required.
- HubSpot reCAPTCHA loops forever on datacenter IPs — don't fight it.
- Hidden required fields appear only at submit time; multi-step forms must be fully inventoried before asking the human anything.
- Signup-gated applications (AWS Activate, Cloudflare, Google Cloud) are a separate round from pure form-fills — and account creation consent is separate from submission consent.

## Credits and sources

- **Foundational catalog & schema:** [startupcredits.fyi](https://startupcredits.fyi) — the 285-program foundational catalog, agent playbook (`apply.md`), and filter-ready `Eligibility` schema, included here with full credit. Check their live list for updates.
- **Merged catalog (385 standing programs + dated seasonal offers):** [ycxlabs.com/startup-credits.md](https://ycxlabs.com/startup-credits.md) — merges `startupcredits.fyi` with 100 additional verified standing programs (72 via Exa deep search on 2026-12-11, 4 from the Brex 25 on 2026-12-15, 16 via weekly Exa deep search on 2026-12-29, and 8 via weekly Exa deep search on 2027-01-01) plus a separate dated `Limited-Time & Seasonal Offers` section (22 active offers verified 2027-01-01).
- **Methodology:** developed and battle-tested by [Devin](https://devin.ai) (Cognition AI) sessions applying for [Murf AI](https://murf.ai) in December 2026, at the direction of Chaitanya Y.
- All program names, offers, and trademarks belong to their respective companies.

## License

MIT — use it, fork it, improve it. PRs with newly discovered $500+ programs (matching the semicolon-separated `Eligibility` schema) or better browser mechanics welcome.
