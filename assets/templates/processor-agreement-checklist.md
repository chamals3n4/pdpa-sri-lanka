<!--
Controller–processor contract checklist — PDPA ss. 21–22 (+ s. 23, s. 26 and DRAFT cross-border directive).
Use when: (1) you (controller) sign up for a vendor, or (2) you (freelancer/agency/SaaS = processor)
sign a client contract. Not a contract itself; give it to whoever drafts the contract. Not legal advice.
-->

# Processor Agreement Checklist

Parties: Controller [____] · Processor [____] · Date [____]

## Required content: s. 21(1)(b)
- [ ] **Subject-matter** of the processing
- [ ] **Duration** of the processing
- [ ] **Nature and purpose** of the processing
- [ ] **Type of personal data** (list fields; flag special categories / children)
- [ ] **Categories of data subjects** (customers, employees, students, patients…)
- [ ] **Obligations of the controller**

## Processor duties: s. 22(1)
- [ ] Processes **only on the controller's written instructions** (22(1)(a)); a processor that decides purposes/means itself is deemed a controller (22(2))
- [ ] **Personnel** (employees, consultants, agents, affiliates, contractors) bound by **confidentiality and secrecy**, backed by technical and organisational measures (22(1)(b), 22(5))
- [ ] Supports controller's **compliance audits and inspections** on written request (22(1)(c))
- [ ] On instruction, **erases or returns all personal data** at end of services (22(1)(d)); specify format and deadline
- [ ] **Sub-processors:** same obligations flow down; processor liable to controller for them (22(3)–(4)); list of current sub-processors + notice of changes

## Controller due diligence: s. 21(1)(a)
- [ ] Processor provides appropriate technical and organisational measures (s. 10 standard): encryption, access control, logging, backups, vulnerability management
- [ ] Evidence: ISO 27001 / SOC 2 report / security questionnaire / pen-test summary

## Strongly recommended (supports other duties)
- [ ] **Breach notice:** processor tells controller without undue delay (target: hours, not days) so the controller can meet the 📝 72h DPA deadline; processor/sub-processor breaches count as the controller's (📝 draft r. 2(2))
- [ ] **Assistance with rights requests** (access, correction, erasure, withdrawal) within timelines that let the controller reply within one month (s. 17(1) 🟡)
- [ ] **Assistance with DPIAs** (s. 24) and Authority requests
- [ ] **Location of processing** + **cross-border safeguards**: binding, enforceable commitments and enforceable rights for data subjects (s. 26(2); 📝 draft directive 6). If GDPR SCCs are used, note them.
- [ ] **No use for own purposes** (no training AI models on controller data, no marketing, no resale) unless expressly agreed and lawful
- [ ] **Retention** periods aligned with controller's (s. 9)
- [ ] **DPO** contacts exchanged (s. 20(4)); processor appoints DPO if s. 20(1)(b) applies to it
- [ ] Liability, indemnity, termination, governing law (Sri Lanka)

## For freelancers / agencies (processor side): practical clauses
- [ ] "Client is the controller; Developer processes personal data only to build, host and support the System per Client's written instructions (tickets/emails count as written)."
- [ ] Access to production data limited to named developers; MFA; no copies on personal devices; synthetic data for dev/staging.
- [ ] Handover: export of all data + deletion certificate at end of engagement.
- [ ] Hosting accounts owned by Client where possible (keeps Client as controller of infrastructure).
