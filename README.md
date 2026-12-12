# PDPA Sri Lanka agent skill

`pdpa-sri-lanka` is an open [Agent Skill](https://agentskills.io) that helps AI
coding agents work with Sri Lanka's Personal Data Protection Act (PDPA). It
works with Claude, Cursor, GitHub Copilot, Codex, and any other tool that
supports `SKILL.md`.

With this skill installed, your agent can review code, help design features,
generate compliance documents, and answer questions about the PDPA. Answers
include section citations and the current in-force status of each provision.

The skill covers the **Personal Data Protection Act, No. 9 of 2022**, as amended
by the **Personal Data Protection (Amendment) Act, No. 22 of 2025**.

> [!IMPORTANT]
> Core obligations take effect on **1 January 2027** (Gazette Extraordinary
> No. 2498/16). This covers sections 2–3, Part I, and Part III. Part II (data
> subject rights), Part IV (marketing), and Part VII (penalties) aren't in
> force yet.

## Contents

- [What the skill does](#what-the-skill-does)
- [Install the skill](#install-the-skill)
- [Repository structure](#repository-structure)
- [Sources](#sources)
- [Maintain the skill](#maintain-the-skill)
- [Disclaimer](#disclaimer)

## What the skill does

The following table shows example requests and how the agent responds.

| Example request | What the agent does |
| --- | --- |
| "Review this repo for PDPA issues." | Reads your schemas, routes, logging, configuration, and vendors. Produces a report with severities, `file:line` locations, PDPA sections, and fixes, and can apply the fixes. |
| "I'm adding a signup form with NIC and phone number." | Questions the need for each field, picks a lawful basis, writes the notice text, encrypts the NIC, adds retention rules, and generates the code. |
| "Write our privacy policy, DPIA, or breach runbook." | Fills in templates using your actual stack and vendors, and checks coverage against Schedule V. |
| "Is it OK to host on Supabase in Singapore?" | Explains amended section 26: what's allowed, which instruments apply, and what to disclose. |
| "We leaked a database backup." | Walks through the breach runbook: containment, assessment, the 72-hour notice to the Data Protection Authority (DPA) under draft rules, and user notices. |

## Install the skill

The repository root is the skill folder. Clone or copy it into your agent's
skills directory and name the folder `pdpa-sri-lanka`.

### Claude Code

To make the skill available in one project, run the following command from the
project root:

```sh
git clone https://github.com/chamals3n4/pdpa-sri-lanka.git .claude/skills/pdpa-sri-lanka
```

To make the skill available in all projects, run the following command:

```sh
git clone https://github.com/chamals3n4/pdpa-sri-lanka.git ~/.claude/skills/pdpa-sri-lanka
```

### Claude.ai and Claude desktop

1. Download the repository as a ZIP file.
1. In Claude, go to **Settings** > **Skills**.
1. Upload the ZIP file.

> [!NOTE]
> Skill uploads might not be available on your plan, or your organization might
> have turned them off.

### Other agents

Copy the folder into the skills directory that your tool documents. The skill
format is the same across tools.

## Repository structure

```text
pdpa-sri-lanka/
├── SKILL.md                          # Workflows and ground rules for the agent
├── references/
│   ├── commencement-status.md        # What's in force and the Gazette timeline
│   ├── act-consolidated.md           # Unofficial consolidation of the 2022 Act and 2025 amendments
│   ├── dev-checklist.md              # Each legal duty mapped to engineering checks, with severities
│   ├── cross-border-and-hosting.md   # Cloud regions, SaaS vendors, and LLM APIs under section 26
│   ├── dpa-draft-guidance.md         # DPA 2024 drafts, with conflicts against the 2025 Amendment flagged
│   ├── glossary-and-faq.md           # PDPA, GDPR, and DPDP terms, plus common developer questions
│   └── source/                       # Verbatim official texts
└── assets/
    └── templates/                    # Privacy notice, data inventory, DPIA, breach runbook,
                                      # processor checklist, and data subject request letters
```

## Sources

All legal content comes from official texts only. Verbatim copies are in
[`references/source/`](references/source/).

- Personal Data Protection Act, No. 9 of 2022 (documents.gov.lk)
- Personal Data Protection (Amendment) Act, No. 22 of 2025 (dpa.gov.lk)
- Gazettes Extraordinary No. 2341/59 (2023), No. 2366/08 (2024), No. 2427/34
  (2025), and No. 2498/16 (2026)
- DPA Circular No. 01/2026 (7 August 2026)
- DPA consultation drafts (2024):
  - Breach notification rules
  - PDPIA regulations
  - Cross-border instruments directive
  - DPO regulations
  - Fees regulations
  - Rights and appeals regulations
  - Inquiry procedure regulations

## Maintain the skill

When the DPA or the Minister publishes a new Gazette, circular, or rule, do the
following:

1. Add the verbatim text to `references/source/`.
1. In `references/commencement-status.md`, update the status table, the
   timeline, and the "status as of" date.
1. If a draft becomes final, update `references/dpa-draft-guidance.md`. Then
   remove the 📝 draft markers that the change affects in
   `references/dev-checklist.md` and in the templates.

## Disclaimer

This skill provides engineering guidance, not legal advice.

- `act-consolidated.md` is an **unofficial** consolidation. The official Acts
  take precedence.
- The Sinhala text of the Act takes precedence over the English text
  (section 57).
- DPA drafts aren't final law.

Get qualified legal advice for contracts, engagement with the regulator, and
high-risk processing.
