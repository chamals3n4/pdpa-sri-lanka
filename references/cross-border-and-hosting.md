# Cross-border flows, cloud hosting and third-party APIs

Most Sri Lankan apps run on foreign infrastructure. This file explains how s. 26 (as substituted in 2025) applies to everyday stacks.

## Is it a cross-border data flow?

"Cross-border data flow" means "the movement of personal data out of the territory of Sri Lanka for the purpose of processing personal data in a third country" (s. 56). "Third country" means "any other territory or country other than Sri Lanka" (s. 56 as amended).

| Situation | Cross-border? |
|---|---|
| DB on AWS `ap-southeast-1` (Singapore), Supabase, Neon, PlanetScale, MongoDB Atlas outside Sri Lanka | **Yes** |
| Frontend on Vercel/Netlify where serverless functions handle personal data in foreign regions | **Yes** |
| Firebase, Google Workspace, Microsoft 365 storing user data | **Yes** (usually) |
| Calling OpenAI / Anthropic / Gemini APIs with user names, messages, CVs | **Yes** |
| Sentry, PostHog, Mixpanel, GA receiving user IDs, IPs, emails | **Yes** |
| SendGrid / SES / Resend sending emails to users | **Yes** (email addresses + content) |
| Twilio for OTP SMS | **Yes** |
| Local SMS gateway / local data centre with data staying in Sri Lanka | No (still a processor, so you still need a contract under s. 21) |
| Data only routed through Sri Lanka in transit | Derogation s. 26(3)(f) |

## The rule (s. 26 as substituted)

1. **s. 26(1):** you may transfer **only where** you ensure compliance with Part I, Part II and ss. 20–25. All your obligations travel with the data.
2. **s. 26(2):** you must adopt **instruments specified by a DPA directive** (under s. 33(c)) that give binding, enforceable commitments from the foreign recipient, with safeguards and remedies for data subjects.
3. **s. 26(3) derogations** ("notwithstanding" (1)): explicit consent after being told the risks; necessary for a contract with the data subject (or pre-contract steps they asked for); legal claims; public interest (Sch. I(g)); emergency; transit only; other prescribed conditions.
4. **s. 26(4)–(5):** public authorities can't transfer categories that the Minister prescribes.

DPA Circular 01/2026 (para 4.6) describes the 2025 change as giving public and private sectors "an equal opportunity to leverage global cloud infrastructure", while requiring "binding and enforceable instruments under Section 26(2)".

## Which instruments? (📝 draft directive, 2024)

No final s. 26(2) directive is in the sources. The 2024 draft (written for the old s. 26(4)) lists:
- **Agreement**: a contract with binding processor or controller obligations **and** enforceable rights for data subjects
- **Binding corporate rules** (intra-group)
- **Code of conduct** with mandatory monitoring
- **Certification**: APEC CBPR, Europrivacy, accredited GDPR certification, or similar
- **Cross-border processing impact assessment**: the foreign law and enforcement plus the recipient's commitments, which together give appropriate safeguards
- **Board resolution + annual reporting** where the recipient is outside the Act's reach

## Practical recipe for a typical startup or freelancer

1. **List every vendor** that receives personal data, with its region (see the table above). Include it in the data inventory.
2. **Accept or sign each vendor's DPA** (many offer GDPR Standard Contractual Clauses; these contain binding processor obligations and data-subject rights, which is the closest match to the draft "agreement" instrument). Save a PDF copy with the date.
3. **Pick regions deliberately.** Choose the nearest region with good protections. If a client (bank, hospital, government) has sector rules or data-localisation needs, check those first.
4. **Write a one-page cross-border processing impact note** per vendor or region: what data, why, where, the legal framework there (e.g. GDPR in the EU, PDPA in Singapore), the vendor's certifications (ISO 27001, SOC 2), encryption, access controls, and the conclusion. Template section: `assets/templates/dpia.md` §Cross-border.
5. **Disclose transfers** in the privacy notice (Sch. V 1(h)): countries or regions and vendor categories.
6. **Minimise what crosses the border:** send IDs instead of names to analytics; redact NIC and phone numbers before LLM calls; turn off IP capture; use EU or Singapore regions for SaaS tools where available.
7. **Keep the evidence:** draft directive 11 📝 would let the DPA ask for copies of instruments (that directive would start 3 years after s. 26 comes into operation).

## LLM / AI API specifics

- The AI vendor is a **processor**. You need a contract (s. 21(1)(b)). Check the vendor's terms on whether API data is used for training, and on retention.
- Purpose limitation (s. 6): don't send user data to train or fine-tune unless that is a disclosed, lawful purpose.
- Minimisation (s. 7): strip identifiers that the task doesn't need.
- Profiling or evaluation of people (e.g. CV screening, credit, risk scoring) points to a **DPIA** (s. 24(1)(a)) and, once Part II is in force, a **human review** path (s. 18).
- Special categories (health, children, biometrics) in prompts need a Schedule II condition and stronger safeguards.
