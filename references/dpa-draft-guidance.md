# DPA draft rules, regulations and directives (2024 consultation drafts)

> **Every instrument in this file is a DRAFT** published for public consultation in 2024. None of them is final law in the material this skill was built from. Several were written **before** the 2025 Amendment Act and now conflict with it. Those conflicts are flagged below. Use the drafts to understand **the DPA's direction of travel** and to design systems that will be ready, but always say "draft" when you cite one.
>
> Verbatim texts are in `source/dpa-drafts/`. Check https://dpa.gov.lk/guidelines.php for final versions.

| Draft | Made under | Status vs. 2025 Amendment |
|---|---|---|
| [Breach Notification Rules](#1-personal-data-breach-notification-rules-draft-10-2024) | s. 52 + s. 23 | Consistent. s. 23 is unchanged |
| [PDPIA Regulations](#2-personal-data-protection-impact-assessment-regulations-draft-10-2024) | s. 53 + s. 24 | **Partly outdated:** reg 13 (always submit) vs. amended s. 24(5) (submit on request); reg 14 refers to the consultation regime repealed from s. 25 |
| [Cross-border Instruments Directive](#3-specification-of-instruments-for-processing-personal-data-outside-sri-lanka-directive-draft-10-2024) | old s. 26(4) + s. 33(c) | **Partly outdated:** cites the old s. 26 (adequacy model). The substituted s. 26(2) still calls for DPA-specified instruments, so the list of instruments is still the best guide |
| [DPO Scale & Qualifications Regulations](#4-scale-or-magnitude-of-processing-and-qualifications-of-dpo-regulations-draft-10-2024) | s. 53 + s. 20 | Mostly consistent. s. 20(1)(b)(iii) is now set by DPA **guidelines** |
| [Fees Regulations](#5-fees-regulations-draft-10-2024) | old s. 17(6) | **Largely superseded:** amended s. 17(6) makes requests free, with fees only under Authority **rules** |
| [Rights & Appeals Regulations](#6-exercise-of-data-subjects-rights-and-appeals-regulations-draft-10-2024) | s. 53 + ss. 17(5), 19 | **Partly outdated:** cross-references the old s. 17(1)(b)/(c) and s. 19(1)(a)–(e) |
| [Inquiry Procedure Regulations](#7-inquiry-procedure-regulations-draft-10-2024) | s. 53 + s. 35 | Consistent with s. 35 |

Also listed on the DPA site but **not included** in this skill's sources: *Guidelines on Personal Data Protection Management Program*; *Classification of Data Categories Directive (draft, 13-09-2024)*. If a user needs them, point them to dpa.gov.lk.

---

## 1. Personal Data Breach Notification Rules (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-breach-notification-rules-2024.txt`

**Applies to:** controllers. A breach at a processor or any downstream sub-processor counts as the controller's breach (r. 2).

**When to notify the Authority (r. 3):** any breach that has occurred or is reasonably likely to have occurred, **unless** it is unlikely to result in risk, or likely to result in only low risk, to data subjects' rights and freedoms.

**When to notify data subjects (r. 4):** when the breach is likely to result in **high risk** to their rights and freedoms.

**Deadline (r. 5):** notify the Authority **to the extent feasible within 72 hours** after the controller (or its processor or sub-processor) becomes aware, or reasonably determines, that a breach has occurred or is reasonably likely to have occurred. If later, give reasons for the delay.

**Content for the Authority (r. 6, Schedule I):** timing and nature; categories of data subjects and data; approximate number affected; DPO or other contact; likely consequences; summary of the risk assessment; how data subjects will be notified; measures taken or proposed; a **certification** of truth by the controller, the DPO, or failing that the secretary, CEO or head. If facts are unknown, say so and keep investigating (r. 7). Amend when new material facts arise (r. 8).

**Notify data subjects at the same time** as the Authority (r. 9). Content (r. 10, Schedule II): nature and timing; categories; numbers; contact point; likely consequences; measures taken; **steps the person should take** (reset passwords, monitor financial accounts, alert service providers, how to recover lost data); a website for updates.

**Channels (r. 11):** email (clear subject line, verified sender), SMS with links to official sites, phone calls, social or messaging apps, webinars for large breaches, physical mail. **Public notice** (newspapers, web, social, radio, TV, billboards) is allowed if direct notice is disproportionate (rr. 12–14). Use plain language and readable fonts (r. 16). Send the Authority a copy of the data-subject notices (r. 17). The Authority can order more notices and recover the cost (r. 18).

**Records (r. 19):** keep written records of every breach: nature, causes, effects; mitigation; risk assessments and decisions; copies of notifications.

**Risk assessment factors (r. 20):**
- Possible harms: loss of control over data, limitation of rights, discrimination, identity theft or fraud, financial loss, **unauthorised reversal of pseudonymisation**, reputational damage, loss of confidentiality of professionally secret data, other economic, social or emotional harm.
- Likelihood depends on mitigation in place (encryption, de-identification), follow-up measures, and the nature, sensitivity, scale and scope of the data.
- **Presumed low risk** unless there is reason otherwise: data quickly recoverable from backups with no one affected; data already publicly available; data **encrypted, de-identified or tokenised with keys not compromised**; strong mitigations such as forced password resets.
- High risk = severity × likelihood.

**Developer takeaway:** encrypting at rest and keeping keys separate can turn a reportable breach into a presumed low-risk one. Log enough to answer "who, what, when, how many" within 72 hours.

## 2. Personal Data Protection Impact Assessment Regulations (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-pdpia-regulations-2024.txt`

**When required (reg 2):** the same triggers as s. 24(1). The draft defines **"systematic"** as according to a system, pre-arranged, organised, methodical, or part of a general plan or strategy, and **"extensive"** as large numbers of data subjects, large volumes of data, or high levels of detail.

**Risk-matrix trigger (reg 12):** Probability (1 Rare – 5 Almost certain) × Impact (1 Insignificant – 5 Severe). **A score of 10 or above means a PDPIA must be carried out.** A PDPIA may be done voluntarily at any time.

| Probability \ Impact | 1 Insignificant | 2 Minor | 3 Significant | 4 Major | 5 Severe |
|---|---|---|---|---|---|
| 5 Almost certain | 5 Medium | 10 High | 15 Very high | 20 Extreme | 25 Extreme |
| 4 Likely | 4 Medium | 8 Medium | 12 High | 16 Very high | 20 Extreme |
| 3 Moderate | 3 Low | 6 Medium | 9 Medium | 12 High | 15 Very high |
| 2 Unlikely | 2 Very low | 4 Low | 6 Medium | 8 Medium | 10 High |
| 1 Rare | 1 Very low | 2 Very low | 3 Low | 4 Medium | 5 Medium |

**Contents (regs 3–11, Schedule I form):**
- Contacts: responsible person; DPO.
- Overview; purpose (outcome for data subjects, benefits to controller and society); responsible unit; who was consulted (internal, processors, external experts).
- Data: types (including special categories and people with limited capacity to consent); number of data subjects; volume; sensitivity and breach harm.
- Processing: how data is collected, stored and used; nature, extent and frequency; who has access; third-party sharing (legal basis and restrictions on use, retention, onward sharing and access); **processing outside Sri Lanka and how s. 26 is met**; duration, retention period and end-of-retention handling; **s. 10 security measures**.
- Impact on **each Part I obligation**: ss. 5, 6, 7, 8, 9, 10, 11 and the s. 12 programme. Record barriers and safeguards.
- Impact on **each Part II right**: ss. 13, 14(1), 14(2), 15, 16, 18, 19.
- Risk of harm (same list as breach r. 20), assessed from the data subject's perspective (reg 9).
- Mitigations (reg 10): collect less, narrow scope, shorter retention, more security, staff training, anonymise or pseudonymise, alternative technology, data-sharing agreements, better notices, opt-outs, systems for exercising rights.
- Conclusion per risk (reg 11). Signed and dated.

**⚠ Conflicts with 2025 Amendment:**
- **reg 13** says the controller "shall deliver an electronic copy of the PDPIA to the Authority". The **amended s. 24(5)** now requires submission only **upon a written request** from the Authority. The Act prevails over a regulation. Keep the DPIA ready to produce on request.
- **reg 14** contemplates consultation where risks cannot be mitigated. **s. 25(2)–(6)** (voluntary prior consultation) were **repealed**. Mandatory consultation now survives only under **s. 25(7)**: s. 24(1) processing related to national security, public order or public health.

## 3. Specification of Instruments for Processing Personal Data Outside Sri Lanka Directive (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-cross-border-instruments-directive-2024.txt`

**⚠ Drafted under the original s. 26(4) (adequacy model).** The 2025 Amendment substituted s. 26. Adequacy decisions no longer exist (so directive 3 is moot), and instruments are now specified by directive under **s. 33(c)** for **s. 26(2)**. DPA Circular 01/2026 para 4.6 still refers to "a draft directive already published by the Authority" that "recognizes several instruments such as contractual clauses, codes of conduct, certifications, transfer impact assessments". Treat this draft as the best available indication of acceptable s. 26(2) instruments.

**Instruments (directive 4):** (a) binding corporate rules; (b) an agreement (contract); (c) a code of conduct; (d) a binding certification scheme; (e) a **cross-border processing impact assessment**; (f) a **board resolution** (for recipients the Act may not reach).

**Transfer allowed only if (directive 5):** sender and recipient are bound by BCRs or a contract; **or** the recipient follows a monitored code of conduct or is certified; **or** the sender has done a cross-border processing impact assessment.

**What qualifies (directive 6):** written, binding, enforceable obligations on the recipient (controller obligations = Part I, Part II, ss. 20–25 + a written agreement with processors; processor obligations = DPO where s. 20(1)(b) applies, s. 22(1) duties, and a written agreement), **and** enforceable rights conferred on data subjects.

**Recognised certification schemes (Schedule):** APEC **CBPR**; **Europrivacy** (ECCP); any accredited EU, Swiss or UK **GDPR** certification scheme; any other accredited certification against a law or standard substantially similar to Part I, Part II and ss. 20–25.

**Cross-border processing impact assessment (directive 7):** assess the third country's law and enforcement **plus** the recipient's binding commitments, and reasonably conclude that together they give appropriate safeguards and remedies.

**Direct processing abroad (directive 8):** if you yourself process in a third country, you must still meet your controller or processor obligations.

**Board oversight (directive 9):** for transfers to recipients outside the Act's reach, the board must ensure compliance and receive **annual reports**.

**Produce on request (directive 11):** copies of the instruments and resolutions, but this directive would only come into force **3 years** after s. 26 comes into operation (directive 12).

**Developer takeaway:** for typical SaaS hosting (AWS, GCP, Azure, Supabase, Vercel, LLM APIs), the practical path is a **signed data processing agreement (DPA/SCCs)** with the provider, plus a short **cross-border processing impact assessment**, plus a note in the privacy notice (Schedule V item 1(h)). Explicit, informed consent (s. 26(3)(a)) and contract necessity (s. 26(3)(b)) are derogations, not the default.

## 4. Scale or Magnitude of Processing and Qualifications of DPO Regulations (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-dpo-scale-qualifications-regulations-2024.txt`

**When a DPO is needed under s. 20(1)(b)(i)–(ii) (reg 2):** where core activities involve regular and systematic monitoring, or special-category processing, at a scale assessed by:
- (a) **25,000 or more data subjects**, now or expected within the next 12 months;
- (b) processing carried out by **20 or more persons**;
- (c) volume of data; (d) range of data items; (e) geographic extent of monitoring; (f) frequency, nature and purpose of monitoring; (g) duration or permanence.

**Definitions (reg 4):** "core activities" means primary business operations, not generic support functions such as payroll or IT support. "Monitoring" includes video or voice recording, recording electronic messages, **geo-location tracking**, contact tracking, **metadata tracking**, **tracking and profiling on the internet**, and monitoring connected devices. "Regular and systematic" means constantly, or at fixed times or intervals.

**DPO qualifications (reg 3):** a degree in law, public or business administration, IT, information security, computer science or a related field, **and** a good understanding of data protection laws.

**Post-2025 notes:** s. 20(1)(a) now covers only Ministries and government departments (public corporations were removed). s. 20(1)(b)(iii) categories are set by DPA **guidelines**. The DPO can be an **outsourced third party** (s. 56).

**Developer takeaway:** an analytics-heavy consumer app, a location-tracking app, or anything processing health or children's data at 25k+ users is likely to need a DPO. Publish the DPO's contact details and send them to the Authority (s. 20(4)).

## 5. Fees Regulations (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-fees-regulations-2024.txt`

The draft would allow a fee of **up to Rs. 1,000 per request** for manifestly unreasonable, unfounded, excessive or bad-faith requests, or for additional copies under s. 13, with a proportionality test and a duty to justify the fee.

**⚠ Largely superseded:** amended **s. 17(6)** says requests "shall be complied with by the controller **free of charge**", and only the Authority may set fee criteria **by rules**. DPA Circular 01/2026 para 1.3: there "should NOT be a fee for Data subject request, though fees may be levied under exceptional circumstances, on criteria to be specified by way of rules." **Default to free.**

## 6. Exercise of Data Subjects' Rights and Appeals Regulations (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-rights-and-appeals-regulations-2024.txt`

**Proof for representatives (reg 2):** for a minor, a certified birth certificate or guardianship document; for a mentally unfit person, a court order; for a physically unfit person or an authorised agent, a letter of authorisation; for an heir, a certified death certificate and proof of heirship.

**Appeals (regs 3–12):** within **3 months** of the controller's decision, in writing (registered post or the DPA's electronic channel), on the Schedule form, with the original request, the controller's decision and supporting documents. The DPA acknowledges within **7 working days**. Grounds for disallowing include out of scope, out of time, wrong appellant, or a repeat appeal, but **not technical grounds**. Decision within **3 months**, extendable in 6-week increments.

**⚠ Partly outdated:** the draft refers to the old s. 17(1)(b)/(c) and old s. 19(1)(a)–(e). The amended s. 19(1)(a)–(f) now also covers refusal of **access** (s. 13) and of **consent withdrawal** (s. 14(1)).

**Developer takeaway:** a rights-request system should capture who is making the request (self, parent, guardian, agent, heir), store the proof document, record decision dates (one-month clock under amended s. 17(1)), and include appeal-rights text in refusals (s. 17(1C)).

## 7. Inquiry Procedure Regulations (Draft 1.0, 2024)

Source: `source/dpa-drafts/draft-inquiry-procedure-regulations-2024.txt`

**Complaint (reg 2):** anyone aggrieved may complain on the Schedule form. The form asks what efforts were made to resolve the issue with the controller first.

**Process:** the Director-General appoints an Inquiry Officer (reg 3); **45 days'** notice of hearing (reg 4); a complaint may be rejected if unclear or unsupported by substantial evidence (reg 5); the officer can summon, inspect records and take oaths (reg 6). Parties may have counsel, submit evidence and cross-examine (reg 7). The inquiry should conclude within **90 days** (reg 8), is public unless confidentiality is needed, and may proceed ex parte (reg 9). Report to the DG, then the Board within a week (regs 10–11). The DPA issues a **s. 35(2) directive** or dismisses (reg 12); decision within **3 weeks** (reg 13); proceedings are confidential subject to the RTI Act (reg 14).

**Developer takeaway:** your internal complaint channel (s. 12(1)(f)) and its records are the evidence you will need if a complaint reaches the DPA.
