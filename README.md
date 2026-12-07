# startup-credits-skill

A portable agent skill for **bulk-applying a startup to every startup credit and discount program it qualifies for** — cloud credits, AI infrastructure, dev tools, SaaS — without ever inventing an answer.

Works with any agent that can drive a browser and ask the human questions: **Devin, Cursor, Codex, Claude Code**, or a human following it manually.

Battle-tested in production: ~280 programs triaged, 28 applications submitted for a real Series A startup in two days.

## Contents

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill itself: fact-gathering questions, triage rules, fill/review/submit workflow, ledger template, browser mechanics, eligibility-case writing |
| [`program-list-startupcredits-fyi.md`](program-list-startupcredits-fyi.md) | Snapshot of the 281-program startupcredits.fyi list as of 2026-12-05, bundled so the data survives even if the site disappears |

## What the skill does

1. **Asks the human everything once** — a 14-question fact sheet covering what the forms actually ask (funding, customers, usage volumes, GPU needs, willingness boundaries), each answer tagged by source: human-stated / public / agent-assumption / missing.
2. **Triages the whole program list before filling anything** — cap failures, partner-gated, signup-gated, card-gated, misfits, clean form-fills — biggest value first.
3. **Fills and reviews one form at a time** — complete answer set shown before every submission, per-form approval, nothing invented, nearest-option guessing forbidden.
4. **Keeps a ledger** — every program with status, verbatim confirmation texts, exact skip reasons, and a running dollar summary ($ applied · $ pending · $ on hold · $ ineligible).
5. **Monitors the inbox afterwards** — program replies, verification emails, grant decisions.
6. **Writes the eligibility case** when the human delegates wording — strictly from facts they provided or the company publishes.

## How to use it

- **Devin / Claude Code / Cursor / Codex:** copy `SKILL.md` (and the program list) into your agent's skills/context and ask it to apply for startup credits for your company. The skill tells the agent what to ask you.
- The program list snapshot is a baseline; the skill includes a discovery section for finding newer $1K+ programs beyond it. Treat amounts as of the snapshot date and re-verify per program.

## Hard-won lessons baked in

- SurveyMonkey and Vue forms ignore JavaScript autofill entirely — visual filling required.
- HubSpot reCAPTCHA loops forever on datacenter IPs — don't fight it.
- Hidden required fields appear only at submit time; multi-step forms must be fully inventoried before asking the human anything.
- Signup-gated applications (AWS Activate, Cloudflare, Google Cloud) are a separate round from pure form-fills — and account creation consent is separate from submission consent.

## Credits and sources

- **Program list data:** [startupcredits.fyi](https://startupcredits.fyi) — the 281-program list and its own agent playbook (`apply.md`), snapshotted here with gratitude. If you use this repo, check their live list for updates.
- **Methodology:** developed and battle-tested by [Devin](https://devin.ai) (Cognition AI) sessions applying for [Murf AI](https://murf.ai) in December 2026, at the direction of Chaitanya Y.
- All program names, offers, and trademarks belong to their respective companies.

## License

MIT — use it, fork it, improve it. PRs with newly discovered programs or better browser mechanics welcome.
