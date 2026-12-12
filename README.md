# PDPA Sri Lanka Agent Skill

An open [Agent Skill](https://agentskills.io) that makes AI coding agents aware
of Sri Lanka's **Personal Data Protection Act, No. 9 of 2022**, as amended by
**Act No. 22 of 2025**.

Your agent can review code, help design features, generate compliance
documents, and answer PDPA questions. Answers cite sections and the current
in-force status of each provision. The skill works with Claude Code, Cursor,
GitHub Copilot, Codex, and any other tool that supports `SKILL.md`.

> [!IMPORTANT]
> Core obligations take effect on **1 January 2027** (Gazette Extraordinary
> No. 2498/16): sections 2–3, Part I, and Part III. Part II (data subject
> rights), Part IV (marketing), and Part VII (penalties) aren't in force yet.

## Install

Choose the option that matches your tool:

- [Skills CLI](#skills-cli-recommended): Claude Code, Codex, Cursor, GitHub
  Copilot, Gemini CLI, and other agents
- [Claude.ai and Claude desktop](#claudeai-and-claude-desktop): upload in the
  browser or the desktop app
- [Manual install](#manual-install): copy the folder yourself

### Skills CLI (recommended)

You need [Node.js](https://nodejs.org) installed.

1. Open a terminal in your project folder.
1. Run the following command:

   ```sh
   npx skills add chamals3n4/pdpa-sri-lanka
   ```

1. When prompted, select the agents you use.

To install the skill for all your projects instead of one, add the `-g` flag:

```sh
npx skills add chamals3n4/pdpa-sri-lanka -g
```

### Claude.ai and Claude desktop

Skills are available on all Claude plans. On Team and Enterprise plans, an
admin must allow them.

1. Download the skill:
   1. On this repository's GitHub page, click **Code** > **Download ZIP**.
   1. Unzip the file and rename the folder from `pdpa-sri-lanka-main` to
      `pdpa-sri-lanka`. The folder name must match the skill name.
   1. Compress the `pdpa-sri-lanka` folder into a new ZIP file.
1. Turn on code execution. Go to **Settings** > **Capabilities** and turn on
   **Code execution and file creation**. In newer layouts, this setting is
   called **Create and edit files**.
1. Upload the skill:
   1. In the sidebar, click **Plugins**, or go to
      [claude.ai/plugins](https://claude.ai/plugins).
   1. Click **Add** > **Upload plugin**.
   1. Select the ZIP file you created.

The skill appears under **Your plugins**.

> [!NOTE]
> If your sidebar shows **Customize** instead of **Plugins**, go to
> **Customize** > **Skills**, click **+** > **Create skill** >
> **Upload a skill**, and select the ZIP file.

### Manual install

1. Download the skill: click **Code** > **Download ZIP**, unzip it, and rename
   the folder to `pdpa-sri-lanka`.
1. Move the folder into the skills directory for your tool:

   | Tool | One project | All projects |
   | --- | --- | --- |
   | Claude Code | `.claude/skills/` | `~/.claude/skills/` |
   | Codex | `.agents/skills/` | `~/.agents/skills/` |
   | Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
   | GitHub Copilot (VS Code) | `.github/skills/` | `~/.copilot/skills/` |
   | Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` |

   For example, a Claude Code project install ends up at
   `.claude/skills/pdpa-sri-lanka/SKILL.md`.

1. Restart your agent so it loads the skill.

### Check the installation

Ask your agent a PDPA question, for example:

```text
Which parts of the PDPA are in force on 1 January 2027?
```

If the skill is loaded, the answer cites sections of the Act and mentions
Gazette Extraordinary No. 2498/16.

## What it does

| Example request | What the agent does |
| --- | --- |
| "Review this repo for PDPA issues." | Reports issues with severity, `file:line`, PDPA section, and a fix. Can apply the fixes. |
| "I'm adding a signup form with NIC and phone number." | Questions each field, picks a lawful basis, writes the notice, encrypts the NIC, and adds retention. |
| "Write our privacy policy, DPIA, or breach runbook." | Fills in templates from your actual stack and vendors, checked against Schedule V. |
| "Is it OK to host on Supabase in Singapore?" | Explains amended section 26: what's allowed, which instruments apply, and what to disclose. |
| "We leaked a database backup." | Walks through containment, assessment, the 72-hour DPA notice (draft rules), and user notices. |

## Repository structure

```text
pdpa-sri-lanka/
├── SKILL.md                         # Agent workflows and rules
├── references/
│   ├── commencement-status.md       # What's in force
│   ├── act-consolidated.md          # Unofficial consolidated Act
│   ├── dev-checklist.md             # Duties as engineering checks
│   ├── cross-border-and-hosting.md  # Cloud, SaaS, and LLM APIs
│   ├── dpa-draft-guidance.md        # DPA 2024 drafts
│   ├── glossary-and-faq.md          # Terms and common questions
│   └── source/                      # Official texts, verbatim
└── assets/
    └── templates/                   # Notices, DPIA, runbook, letters
```

## Sources

All legal content comes from official texts. Verbatim copies are in
[`references/source/`](references/source/).

- Personal Data Protection Act, No. 9 of 2022
- Personal Data Protection (Amendment) Act, No. 22 of 2025
- Gazettes Extraordinary No. 2341/59, 2366/08, 2427/34, and 2498/16
- DPA Circular No. 01/2026
- DPA consultation drafts (2024) on breach notification, PDPIA, cross-border
  instruments, DPOs, fees, rights and appeals, and inquiry procedure

## Maintain the skill

When the DPA or the Minister publishes something new:

1. Add the verbatim text to `references/source/`.
1. Update `references/commencement-status.md`, including the "status as of"
   date.
1. If a draft becomes final, update `references/dpa-draft-guidance.md` and
   remove the 📝 draft markers it affects in `references/dev-checklist.md` and
   the templates.

## Disclaimer

This skill provides engineering guidance, not legal advice. The consolidated
Act is **unofficial**: the official Acts take precedence, and the Sinhala text
takes precedence over the English (section 57). DPA drafts aren't final law.
Get qualified legal advice for contracts, regulator engagement, and high-risk
processing.
