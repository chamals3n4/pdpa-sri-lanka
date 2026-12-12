# PDPA commencement status — what is in force, and when

**Status as of: 12 December 2026.** Built from the official Gazettes in `source/commencement-gazettes.txt` and the Amendment Act in `source/amendment-act-22-2025.txt`.

> **Maintainers:** this is the one file to update when a new commencement Gazette comes out. Change the table, add a timeline row, and bump the date above. Nothing else in the skill should hard-code dates.

## Quick answer

| Provision | What it covers | Status |
|---|---|---|
| Section 1 | Short title, how commencement works | In force since 19 Mar 2022 (Speaker's certificate) |
| **Section 2** | Who and what the Act applies to, including outside Sri Lanka | **In force from 1 Jan 2027** |
| **Section 3** | PDPA prevails over other laws if they conflict | **In force from 1 Jan 2027** |
| **Part I (ss. 4–12)** | Processing obligations: lawful basis, purpose, minimisation, accuracy, retention, security, transparency, accountability programme | **In force from 1 Jan 2027** |
| Part II (ss. 13–19) | Data subject rights: access, withdraw consent / object, rectify, erase, automated decision review, appeals | **Not yet in force.** Waiting for a future Gazette |
| **Part III (ss. 20–26)** | DPO, controller–processor duties, breach notification, DPIA, risk mitigation, cross-border transfers | **In force from 1 Jan 2027** |
| Part IV (s. 27) | Marketing / "solicited messages" (SMS, email, calls) need consent | **Not yet in force** |
| Part V (ss. 28–35) | Data Protection Authority, its powers, inquiries and directives | In force since 17 Jul 2023 |
| Part VI (ss. 36–37) | Director-General and staff | In force since 1 Dec 2023 |
| Part VII (ss. 38–40) | Administrative penalties (up to Rs. 10 million per non-compliance), exemptions | **Not yet in force** |
| Part VIII (ss. 41–42) | Fund of the Authority | In force since 1 Dec 2023 |
| Part IX (ss. 43–55) | Miscellaneous: rules, regulations, guidelines (incl. new s. 51A) | In force since 1 Dec 2023 |
| Part X (ss. 56–57) | Definitions; Sinhala text prevails | In force since 1 Dec 2023 |
| Amendment Act No. 22 of 2025 | Changes to ss. 1, 12, 17, 18, 19, 20, 24, 25, 26, 51A, 52, 53, 56, Sch. VI | Certified 30 Oct 2025. It has no separate commencement clause. Amended sections take effect when their Part is in operation |

## Timeline (from the Gazettes)

| Date | Instrument | Effect |
|---|---|---|
| 19 Mar 2022 | Speaker's certificate, Act No. 9 of 2022 | Act passed; only s. 1 operative |
| 17 Jul 2023 | Gazette Ext. No. 2341/59 (21 Jul 2023), Order under s. 1(5) | Part V (Data Protection Authority) in operation. Board appointed Aug 2023 |
| 1 Dec 2023 | Gazette Ext. No. 2366/08 (8 Jan 2024), para (a) | Parts VI, VIII, IX, X in operation |
| *(18 Mar 2025)* | Gazette Ext. No. 2366/08, para (b) | *Had set Parts I, II, III and VII for 18 Mar 2025. **Cancelled.*** |
| 14 Mar 2025 | Gazette Ext. No. 2427/34 | Repealed para (b) of 2366/08, so the 18 Mar 2025 date was cancelled |
| 30 Oct 2025 | Amendment Act No. 22 of 2025 certified | s. 1(3) now allows commencement "on such date or dates" (phased) |
| 7 Aug 2026 | DPA Circular No. 01/2026 | Public-sector guidance; replaces Circular 01/2024 |
| 13 Jul 2026 (published 22 Jul 2026) | Gazette Ext. No. 2498/16 | Appoints **1 Jan 2027** for s. 2, s. 3, Part I and Part III |
| **1 Jan 2027** | — | Core compliance regime starts |

## What "not yet in force" means in practice

Be careful with this. Don't overstate it in either direction.

1. **Part II rights are not yet legally enforceable as rights.** But several provisions that *are* in force from 1 Jan 2027 already point at them:
   - **s. 11 + Schedule V item 1(j), (k)**: the privacy notice must tell people that the Part II rights exist and how to exercise them, and that they can complain to the Authority.
   - **s. 12(1)(h)**: the Data Protection Management Programme must "facilitate the exercise of rights of data subjects under sections 13, 14, 15, 16 and 18".
   - **s. 12(1)(f)**: the programme needs a mechanism to receive complaints.
   - **s. 24(1)**: a DPIA must assess impact on "the rights of data subjects under Part II".
   - **s. 26(1)** (as substituted): cross-border flows are allowed only where compliance with "Part I, Part II and sections 20–25" is ensured.

   **Engineering advice:** build access, correction, deletion and consent-withdrawal flows now. Part I and Part III already expect the machinery to exist, and Part II can be switched on by a single Gazette.

2. **Part VII penalties are not yet in force.** But Part V (s. 35) has been in force since 2023. After an inquiry, the Authority can issue binding **directives** to cease processing, to rectify, or to **pay compensation** to an aggrieved person (s. 35(2)(c)). From 1 Jan 2027 there are Part I and Part III obligations to inquire about. The Rs. 10 million penalty in s. 38 is for failing to comply with a s. 35 directive, and it needs Part VII to be in operation. DPA Circular 01/2026 para 2.2 notes that the DPA "would only investigate complaints, hear appeals, etc., once the relevant governing provisions are brought into operation".

3. **Part IV (marketing messages) is not yet in force.** Getting consent and offering opt-out is still the right design, because Part I lawful-basis rules apply to the personal data used for marketing anyway.

4. **The Sinhala text prevails** if the Sinhala and Tamil texts are inconsistent (s. 57; Amendment Act s. 16). This skill works from the English text.

## How to answer "is X in force?"

- Find the section number in `act-consolidated.md`, then look up its Part in the table above.
- Give the date and the Gazette number.
- If the provision is in Part II, IV or VII, say it is not yet in force, then mention any in-force provision that points at it (see the list above).
- If the user is asking about a date after 12 Dec 2026, tell them a newer Gazette may exist. They should check https://dpa.gov.lk and https://documents.gov.lk.
