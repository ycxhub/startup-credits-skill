---
name: startup-credit-applications
description: Bulk-apply a startup to every startup credit/discount program it qualifies for and triage post-application replies. Use when asked to apply for startup credits, cloud credits, or free-tier programs (e.g. from ycxlabs.com/startup-credits.md, startupcredits.fyi, or a list the human gives) on behalf of a founder. Portable to any agent (Devin, Cursor, Codex, Claude) that can drive a browser and ask the human questions.
---

# Startup Credit Applications

Apply a startup to every credit program it qualifies for, at scale, without ever inventing an answer — then triage replies, avoid unnecessary calls, and verify granted tiers. Battle-tested across 350+ programs and 28 submissions.

The live merged program catalog is hosted at `https://ycxlabs.com/startup-credits.md`, and this skill ships with an up-to-date bundled copy in `startup-credits.md` (385 standing programs + 22 active limited-time/seasonal offers as of 2027-01-01: 285 from `https://startupcredits.fyi/apply.md` — full credit to startupcredits.fyi for the foundational catalog and schema — plus 100 additional standing programs and a dated `Limited-Time & Seasonal Offers` section, all verified against each vendor's official page). If the human gives a URL or pastes their own list, fetch and parse it first.

**Bundled reference copy.** This skill ships with `startup-credits.md` so the data survives even if hosted URLs disappear. Use it as the baseline; treat amounts inside as of the latest verification date and re-verify each program's current terms on its official page before applying. Check the dated **`Limited-Time & Seasonal Offers`** section first for time-sensitive holiday, end-of-season, or New Year promos ($100+ value or 50%+ off) — always check each entry's `- Expires:` date before recommending or applying, and prune expired offers on weekly refresh runs.

**Discovery beyond the list.** The snapshot is not exhaustive. Supplement it with weekly deep web research targeting both **(1) standing startup credit programs ($500+ value)** and **(2) active limited-time / seasonal / holiday offers ($100+ value or 50%+ off)** across all startup software categories (AI tokens, GPUs, AI memory & content graphs, workplace productivity, dev tools, marketing, analytics, AI video, AI audio, AI music, and build/growth SaaS):
- Use **Exa `/search` with `type: "deep"`** (or equivalent deep web search, respecting any user-specified spend cap) to uncover vendor startup pages and active seasonal promos beyond aggregators: query patterns like `"startup credits program"`, `"cloud credits for startups"`, `"AI startup credits"`, `"holiday sale 50% off"`, `"end of year"` / `"new year"` SaaS deals, plus vendor-category terms relevant to the company's stack.
- Check vendor/startup-community aggregators and cloud-provider startup pages directly; new programs launch constantly and amounts change. Always verify every newly discovered standing program or seasonal offer against its official vendor page before adding or applying.
- **Catalog schema (filter-ready).** Format every newly discovered entry to match the `startupcredits.fyi/apply.md` / `ycxlabs.com/startup-credits.md` schema so downstream tools can parse and filter programs reliably:
  ```markdown
  ### <Vendor>: <Program Name>
  - Offer: <Headline offer and cap (up to $X)>
  - Category: <Category>
  - Apply: <Official application URL>
  - Without an investor: <What direct applicants get, if applicable>
  - Eligibility: <Semicolon-separated atomic criteria: founding age; funding cap; stage; headcount; geography; new-customer rule; partner requirement; card requirement>
  - How to apply: <Concrete steps>
  - Regions: <Geographic scope, if restricted>
  - Expires: <YYYY-MM-DD, or Unknown (re-verify weekly) when the official page omits an end date — required for entries in the Limited-Time & Seasonal Offers section>
  - Notes: <Offer structure (upfront credits vs spend-matched/discount), expiry, caveats>
  - Verified: YYYY-MM-DD
  ```
  Keep `- Eligibility:` strictly semicolon-separated and specific — it drives automated filtering by founding age, funding raised, stage, headcount, and region. Place time-bound promos under the separate dated `## Limited-Time & Seasonal Offers` section (sorted by soonest `YYYY-MM-DD` expiry first, followed by `Unknown (re-verify weekly)` entries), prune any expired `YYYY-MM-DD` entries on every weekly run, and re-verify `Unknown (re-verify weekly)` entries on their official pages (pruning any whose promo has ended).
- Any program or seasonal offer found this way goes through the same triage and approval flow as catalog programs — never apply just because it exists.

## Phase 0 — Fact sheet (ONE message, never drip)

Ask the human for everything in a single batched message. Record every answer in a **fact sheet** with its source, and keep it updated:

```
FACT SHEET
fact | value | source: [human] said it / [public] company site or public record / [agent] agent wording or assumption (must be flagged) / [missing] never provided — never guess
```

Minimum questions — ask ALL of these up front; they recur across many forms:

1. Legal entity name, type, country, incorporation date, founding year, address, website
2. Contact person: first/last name, title, work email, phone (with country code), personal LinkedIn
3. Funding stage, total amount raised, investor names — and whether any investor gives partner/referral codes or partner-program access
4. Employee count
5. Cloud provider(s) and monthly cloud/AI spend; GPU spend if any
6. Product one-liner and a proof-of-funding link (Crunchbase or company LinkedIn)
7. Paying customer count (offer ranges: 0 / 1–10 / 11–100 / 101–500 / 500+)
8. Monthly usage volumes relevant to their product category (e.g. STT hours for voice, API calls for infra)
9. Expected usage growth next 4 months, and what would trigger integrating a new vendor in 30–60 days
10. Website monthly traffic
11. GPU types needed, count, deployment timeline (AI infra programs)
12. Willingness boundaries: share annual revenue? upload a pitch deck? agree to a published case study? marketing-consent checkboxes? take vendor scoping/discovery calls or strictly **email-only**? apply only to **upfront free credits**, or also **spend-matched cashback / discount-only** offers?
13. Are there vendor categories they do NOT want applications sent to (competitors)?
14. May you create accounts on their behalf with their work email where a program requires one? (Signup may be pre-authorized in bulk — but every application SUBMISSION still needs its own per-form approval. These are separate consents.)

Confirm the working rules with the human (recommend these exact defaults):
1. Round 1 = form filling only. Skip — but LOG with the exact reason — anything needing a credit card, a captcha or ANY human-verification check (including a one-click "verify you are human" box), an account signin, or failing eligibility caps.
2. Skip investor-partner-gated programs when they hold no qualifying partner.
3. Nothing is invented: any missing fact becomes a batched question, never a guess.
4. One form at a time: show the complete answers, submit only on explicit per-form approval.
5. If the human delegates wording ("use your best judgement"), use only facts they gave or the company publishes, and label your framing as agent-written when showing answers.

**Source discipline:** an answer given for one program is a fact about the company only if it is actually a company fact (e.g. customer count). A use-case answer written for one vendor must never be silently reused as a fact for another vendor — re-derive or re-ask per program, and never upgrade an `[agent]` framing into a `[human]` fact.

## Phase 1 — Triage the whole list before filling anything

Biggest-value first, classify every program in one pass:

- **EXPIRED** — for entries under `Limited-Time & Seasonal Offers`, check `- Expires:` against today's date: skip any offer whose `YYYY-MM-DD` date has passed, and re-verify `Unknown (re-verify weekly)` entries on their official page before queuing.
- **CAP FAIL** — read eligibility first (founding year, total raised, employees, geography, stage). Log exact cap.
- **PARTNER-GATED** — requires a specific bank/VC/accelerator relationship. Log it.
- **OFFER-TYPE CHECK (upfront credits vs. spend-matched / discount-only)** — before investing application or follow-up time, verify whether the offer is **upfront free credits**, **spend-matched cashback / deposit-match** (requires spending or depositing real cash first), or **discount-only** (percentage off paid plans). Flag spend-matched and discount-only offers explicitly and skip/park them unless the human opted in.
- **SIGNUP-GATED** — application requires an account or IS an account registration → round 2, log "needs account signup, otherwise eligible".
- **CARD-GATED** — requires payment method → round 2.
- **MISFIT** — product category irrelevant or direct competitor.
- **CLEAN** — pure form fill (upfront free credits, plus spend-matched or discount-only offers if the human opted in) → round-1 queue.

Maintain a **ledger** from the first minute, updated as you go:

```
LEDGER  (statuses: QUEUED / FILLED-AWAITING-APPROVAL / SUBMITTED / SKIPPED / ROUND2 / CAPTCHA-BLOCKED)
program | value | offer_type (credits / match / discount) | status | confirmation text verbatim, or exact skip reason, or what round 2 needs
```

Maintain a running dollar summary at the top of the ledger and report it at every milestone:
**$ value applied (submitted) · $ value pending approval · $ value on hold (round 2) · $ value ineligible/skipped** — summing each program's advertised maximum, with a count of programs per bucket, and noting where a program advertises no fixed amount or is spend-matched/discount-only.

## Phase 2 — Fill, review, submit (one at a time)

1. Inventory the ENTIRE form first — click through every Next/step so hidden required questions are known before asking the human anything. Required fields (State, dropdowns) often appear only at submit time.
2. Fill only facts from the fact sheet. Leave unknowns empty; batch them as numbered questions.
3. Never pick the nearest dropdown option when none fits — flag it.
4. Show the human the complete answer set, marking which parts (if any) are agent framing. Submit only on explicit approval.
5. If any captcha/human-verification appears at submit: STOP. Do not click it even once. Log captcha-blocked.
6. Record the confirmation text verbatim in the ledger.

## Eligibility case writing

When a form asks why the startup qualifies, or for use-case volume, and the human delegates wording:
- Facts only: their stated numbers and public claims. Never invent metrics, volumes, or customer names.
- Structure: what the company does → scale proof (only if given) → why THIS vendor's product fits their stated usage → volume signals they provided (spend, traffic, hours).
- Label the framing as agent-written when showing answers so the human can reword.

## Phase 3 — Post-application inbox triage & follow-up

If you have read access to the applicant's inbox (e.g. Gmail MCP), check it daily for program replies and maintain a **claimable to-do list** rather than raw email dumps. Never send email from their mailbox without separate explicit permission — **draft** replies for the human to review and send.

1. **Triage every vendor reply into four buckets:**
   - **Ready to claim** — approved credits, promo codes, or activation links waiting on the founder. Always extract and track **redemption and usage deadlines** (e.g. 30-day promo codes, 90-day data/usage windows) and sort by soonest expiry first.
   - **Already active** — credits automatically applied to the account/console. Record the exact credited amount and expiry date.
   - **Needs reply / verification / call** — vendor asked qualifying questions, requested verification docs or founder/email verification (e.g., named-person confirmation link), or proposed a scoping/discovery call.
   - **Declined / waitlist** — log the stated reason and whether re-application is possible.
2. **No-call, email-only follow-up strategy:** When the founder does not want calls and a vendor asks to book a scoping or discovery call, draft a concise email-only reply that proactively answers their likely qualifying questions in writing (product use case, architecture/stack, expected usage/spend, deployment timeline) and asks to complete credit approval asynchronously over email.
3. **Verify granted tier vs. published startup offer (push back on downgrades):** Compare the actual credit amount or plan tier granted in the approval email or console against the vendor's published startup program offer. Vendors frequently auto-provision only a base self-serve signup tier (e.g., $20/mo starter credit instead of the advertised $20K startup tier). When a grant falls short, flag the gap and draft a polite, fact-backed email citing the published startup program offer and the startup's submitted eligibility details to request the proper tier.
4. **Re-check offer structure before spending follow-up time:** If a vendor reply reveals that the "credits" are actually spend-matched cashback, a deposit match, or a discount-only offer rather than upfront free credits, flag it to the human before investing further email back-and-forth.

## Browser mechanics — ONE way to do it (Chrome+CDP); adapt if your agent has a different browser tool

The core requirement is: fill forms, click visually when JS fails, never lose filled state. If your environment drives the browser differently, keep the principles and swap the implementation.

- Chrome DevTools Protocol: list tabs at `http://localhost:<debug-port>/json/list`, evaluate JS via websocket with `suppress_origin=True`.
- Open new tabs with PUT `/json/new?<url>` — NEVER navigate a tab away from a filled form; unsaved fills are lost on navigation.
- Native setter fill pattern, then input+change events:
  `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(el,val); el.dispatchEvent(new Event('input',{bubbles:true})); el.dispatchEvent(new Event('change',{bubbles:true}))`
  (swap prototype for HTMLTextAreaElement / HTMLSelectElement as needed)
- Custom dropdowns and many React submit buttons ignore JS clicks — click visually.
- **SurveyMonkey and Vue-controlled forms ignore JS fills entirely** (values render, validation fails). Fill visually: click field, select-all, retype. Unresponsive field trick: click, End, type a space, Backspace, Tab.
- HubSpot forms with invisible reCAPTCHA loop forever on datacenter IPs — don't fight; log captcha-blocked.
- Verification emails: read them yourself from the inbox access instead of interrupting the human.

## Finish

Deliver: the ledger (every program with status + verbatim confirmations / exact reasons / round-2 needs), the post-application claimable to-do tracker (with redemption deadlines and drafted replies), plus — if asked — a memory file of facts, decisions and lessons so future runs skip re-discovery.
