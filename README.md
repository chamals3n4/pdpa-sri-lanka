# pdpa-sri-lanka: an Agent Skill for Sri Lanka's Personal Data Protection Act

An open [Agent Skill](https://agentskills.io) that makes your AI coding agent (Claude, Cursor, Copilot, Codex, and any tool that supports `SKILL.md`) PDPA-aware. It reviews your code, helps design features, generates documents, and answers questions about the **Personal Data Protection Act, No. 9 of 2022 as amended by Act No. 22 of 2025**, with section citations and the correct in-force status.

> **Core obligations start 1 January 2027** (Gazette Ext. No. 2498/16): ss. 2–3, Part I and Part III. Part II (rights), Part IV (marketing) and Part VII (penalties) are still pending.

## What it does

| Ask your agent… | It will… |
|---|---|
| "Review this repo for PDPA issues" | Read your schemas, routes, logging, configs and vendors, and give a report with severities, `file:line`, PDPA sections and fixes. It can then apply the fixes |
| "I'm adding a signup form with NIC and phone" | Challenge each field, pick a lawful basis, write the notice text, encrypt the NIC, add retention, and generate the code |
| "Write our privacy policy / DPIA / breach runbook" | Fill templates from your actual stack and vendors (Schedule V coverage checked) |
| "Is Supabase in Singapore OK?" | Explain amended s. 26: what's allowed, which instruments, and what to disclose |
| "We leaked a DB backup" | Walk the breach runbook: contain, assess, the 72-hour DPA notice (draft rules), user notices |

## Install

Copy the `pdpa-sri-lanka/` folder into your agent's skills directory:

- **Claude Code:** `.claude/skills/pdpa-sri-lanka/` (project) or `~/.claude/skills/pdpa-sri-lanka/` (all projects)
- **Claude.ai / desktop:** upload the packaged `.skill` / zip in Settings → Skills (if your plan or organisation allows it)
- **Other agents:** the skills folder your tool documents (the format is the same everywhere)

## Contents

```
pdpa-sri-lanka/
├── SKILL.md                          # workflows + ground rules for the agent
├── references/
│   ├── commencement-status.md        # what's in force & Gazette timeline (update this when a new Gazette lands)
│   ├── act-consolidated.md           # unofficial consolidation: 2022 Act + 2025 amendments merged & marked
│   ├── dev-checklist.md              # every duty → engineering checks, with severities
│   ├── cross-border-and-hosting.md   # cloud regions, SaaS vendors, LLM APIs under s. 26
│   ├── dpa-draft-guidance.md         # the DPA's 2024 drafts, with conflicts vs. 2025 Amendment flagged
│   ├── glossary-and-faq.md           # PDPA ↔ GDPR ↔ DPDP terms + common dev questions
│   └── source/                       # verbatim official texts (Act, Amendment, Gazettes, Circular 01/2026, drafts)
└── assets/
    └── templates/                    # privacy notice, data inventory, DPIA, breach runbook, processor checklist, DSR letters
```

## Sources

All legal content is built only from official texts (verbatim copies in `references/source/`):
- Personal Data Protection Act, No. 9 of 2022: documents.gov.lk
- Personal Data Protection (Amendment) Act, No. 22 of 2025: dpa.gov.lk
- Gazettes Ext. No. 2341/59 (2023), 2366/08 (2024), 2427/34 (2025), 2498/16 (2026)
- DPA Circular No. 01/2026 (7 Aug 2026)
- DPA consultation drafts (2024): breach notification rules, PDPIA regulations, cross-border instruments directive, DPO regulations, fees regulations, rights & appeals regulations, inquiry procedure regulations

## Maintaining

When the DPA or the Minister publishes something new:
1. Add the verbatim text to `references/source/`.
2. Update `references/commencement-status.md` (table, timeline, "status as of" date).
3. If a draft becomes final, update `dpa-draft-guidance.md` and remove the 📝 markers it affects in `dev-checklist.md` and the templates.

## Disclaimer

Engineering guidance, not legal advice. `act-consolidated.md` is an **unofficial** consolidation. The official Acts prevail, and the Sinhala text prevails over the English (s. 57). DPA drafts are not final law. Get qualified legal advice for contracts, regulator engagement and high-risk processing.
