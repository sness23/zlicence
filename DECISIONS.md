# SciPL Design Decisions Log

A record of the substantive decisions made during the SciPL design phase, in chronological order, with the reasoning behind each. This doc exists so that future-you (and any collaborator or lawyer reviewing SciPL) can see what was decided, when, and why — without having to reconstruct it from the conversation.

---

## D1 — SciPL is source-available, not "open source" (resolved)

**Decision**: SciPL is a source-available licence, not OSI "open source" and not FSF "free software" (in the strict definitional sense).

**Reasoning**: The OSI's Open Source Definition (OSD) #6 forbids field-of-endeavor restrictions. SSPL §13 was rejected on this basis. Any SciPL-style network clause that reaches operator-authored code beyond the licensed work will be similarly rejected. Trying to fit SciPL into OSI-approval would require gutting the network clause to RPL-narrow scope, which would defeat SciPL's primary purpose (closing the host-and-hide loophole). Author has explicitly accepted this trade-off.

**Implication**: SciPL docs and the SciPL preamble must say this honestly. Do not use "open source" to describe SciPL. Use "source-available."

---

## D2 — Mandatory paid commercial use is dropped (resolved)

**Decision**: SciPL does not contain any commercial-use restriction. Anyone — including for-profit companies — can use SciPL software under the public licence as long as they comply with copyleft and network reciprocity. There is no academic exemption because none is needed; the licence treats everyone the same.

**Reasoning**: The original SciPL sketch had "free for academia, paid for commercial." On reflection (with the author's input), this was overkill for a single-author scientific project. It would have:
- Required a separate commercial licence document.
- Required precise drafting of "academic" vs "commercial" with all the PolyForm Noncommercial edge cases (pharma interns, B-corps, university spinouts, etc.).
- Been a *second* OSD violation (in addition to the network clause).
- Required CLA infrastructure for legally-clean dual licensing.
- Generated enforcement burden the author cannot carry.

The simplification removes all of that. The network clause does the philosophical work; commercial users who can comply are welcome; commercial users who cannot comply use the §14 informal-arrangements path.

**Implication**: Drafting effort is reduced significantly. SciPL is "AGPLv3 with three changes" rather than "PolyForm + SSPL + GPLv3 + commercial license document."

---

## D3 — Marsyas-style informal commercial side (resolved)

**Decision**: SciPL's commercial side is informal. There is no published commercial-licence document, no price list, no obligation in the licence itself for anyone to pay anything. The licensor handles non-public-licence inquiries directly, case-by-case, at sole discretion.

**Reasoning**: This is the Marsyas operating model — the user's reference example. It works for solo academic projects because:
- The volume of inquiries is low.
- The licensor retains full discretion.
- The public licence covers ~95% of users without any negotiation.
- It avoids the legal-administrative overhead of a productized commercial licence.

The licence captures this in §14 (Informal Alternative Arrangements) — a notice, not a contract. The licensor can decline, charge, or grant gratis as they see fit.

**Implication**: No `LICENSE-COMMERCIAL.md` ships with SciPL. The README of a SciPL'd project just says "contact for non-public arrangements."

---

## D4 — Network clause path: N4 (SSPL-broad with cloud-native carve-outs and CAL-style framing) (resolved)

**Decision**: SciPL adopts the N4 design from `NETWORK-RECIPROCITY.md` §9. The network clause:
- **Triggers on deployment**, not modification (closes AGPL §13 Hole 1).
- **Reaches operator-authored distinctive functionality**, not just the licensed work (closes AGPL §13 Hole 2).
- **Carves out non-derivative third-party software** explicitly: OSes, language runtimes, generic infrastructure, proprietary cloud-provider services, hardware (so compliance is achievable).
- **Frames the obligation in user-rights terms** (CAL-1.0 style): users of a service have the right to inspect what they are running.
- **Internal-use exemption**: services accessible only to members of the operating organization are exempt.

**Reasoning**: The author was asked the decision test:

> "Imagine that within a year of releasing your software, a company forks it, runs it unmodified behind a proprietary stack, and sells access. They cite your work on their landing page but never publish a line of their own code. They make $X million per year doing this and contribute nothing back. Does that scenario fundamentally violate what you want for your work?"

Author's answer: yes. AGPL doesn't catch this scenario (no modification → §13 doesn't trigger). N2 (RPL-narrow) doesn't catch it either (the operator's secret sauce is in *separate* code that talks to the unmodified Program). Only N3 / N4 catch it.

N4 over N3 because N4 has the cloud-native carve-outs and the user-rights framing, both of which are needed for a clause that's actually compliable in 2026 cloud deployments.

**Implication**: SciPL §13 is the novel core of the licence. It must get the most lawyer attention.

---

## D5 — "Spiritual successor to GPLv3 and AGPLv3" framing (resolved)

**Decision**: SciPL's preamble explicitly frames the licence as the spiritual successor to GPLv3 (2007) and AGPLv3 (2007). The preamble cites the AGPL drafting history honestly: the FSF originally floated a network clause as GPLv3 §7(b)(4) in early 2006, removed it, and shipped a separate AGPLv3 instead. In the 19 years since, no further GPL-family licence has closed the §13 limits. SciPL fills that vacuum.

**Reasoning**: The framing is historically accurate and defensible. It positions SciPL not as a competitor to AGPL but as the next step in a tradition the FSF started but did not complete. This makes SciPL harder to dismiss as a vanity license.

**Implication**: The preamble is one of SciPL's most important rhetorical choices. It should be polished and legally non-operative (the body of the licence does the operative work; the preamble does the framing).

---

## D6 — Naming (partially resolved)

**Decision**:
- Full name: **Science Public Licence** (UK "Licence" spelling).
- Colloquial: **SciPL**.
- SPDX identifier: **SciPL-1.0** (because `SPL-1.0` is taken by Sun Public License v1.0, OSI-approved 2005).

**Reasoning**: "Science Public Licence" is available across OSI/SPDX/license registries. The UK spelling distinguishes it from US-spelled licences. The SPDX identifier `SciPL-1.0` avoids collision with the existing Sun Public License entry (`SPL-1.0`).

**Open**: The author has the option of "Sness Public Licence" (named after themselves) but explicitly declined ("not that vain lol"). Confirmed Science Public Licence.

---

## D7 — Drafting strategy (resolved)

**Decision**: SciPL is "AGPLv3 with three substantive changes":

1. **§13 (Network Reciprocity)** — fully rewritten from AGPLv3 §13.
2. **§14 (Informal Alternative Arrangements)** — new, novel section.
3. **§15 (Licence Compatibility)** — new, novel section (honest disclosure of GPL incompatibility).

All other sections (§§1–12, §§16–20) are adapted verbatim or near-verbatim from AGPLv3 under the FSF's permission to copy this licence document verbatim.

**Reasoning**: AGPLv3 boilerplate is well-tested, lawyer-familiar, and free to copy. Reinventing those sections would introduce drafting bugs and add nothing of value. The novel sections are the ones that need real attention.

**Implication**: Lawyer review focuses on §13, §14, §15. The rest is mostly copy-paste.

---

## D8 — Contributor agreement (resolved as DCO-default)

**Decision**: SciPL projects default to **DCO** (Developer Certificate of Origin, `Signed-off-by:` in commits). CLA is optional and not required for the simplified design.

**Reasoning**: The dual-licensing model is informal (D3). The licensor only ever grants alternative licences over code they own. Outside contributors who retain copyright in their own contributions can contribute under SciPL via DCO; the licensor just won't be able to grant a commercial-style alternative license that covers those specific contributions.

For most SciPL'd projects (especially small ones), this is fine. If the project grows and the contributor mix matters for a specific commercial inquiry, the licensor can negotiate sign-off from those contributors at that point.

**Implication**: SciPL'd projects do not need CLA infrastructure to function. If outside contributions become a major fraction of the codebase, the licensor can migrate to an Apache ICLA-style CLA at that point.

---

## D9 — Drafting deliverables (in progress)

**Decisions** so far:
- `SciPL-1.0-DRAFT.md` — the actual licence text in draft form. **Created.**
- The draft must be reviewed by a working software-licensing lawyer before publication. SFLC, Heather Meeker, or Kyle Mitchell are candidates. **Pending.**
- After lawyer review and revision, the licence becomes `SciPL-1.0`.
- Submit to SPDX for identifier registration. **Pending.**
- Adopt SciPL on the author's first reference project. **Pending — author's choice of project.**

---

## D10 — Open questions still to resolve

The remaining live questions, deferrable to drafting iteration:

- Anti-tivoization clause from GPLv3 §6 — include? (recommendation: yes)
- Sunset clause (e.g. SciPL converts to Apache-2.0 after N years) — include? (recommendation: optional, 10-15 years if included)
- Steward identity for "or any later version" mechanic — author personally for v1.0; revisit later
- First reference project to release under SciPL — author's choice
- Public identification as the SciPL author — author's choice

These are all in `QUESTIONS.md` Tier B/C/D.

---

## D11 — Two LLM-assisted legal review passes (resolved May 2026)

**Decision**: Two iterative review passes were performed on `SciPL-1.0-DRAFT.md` by LLM systems acting in a software-licensing-counsel role. Material changes were accepted; one recommendation (governing-law clause) was rejected on public-licence-tradition grounds. The full record of the second pass is in `LEGAL-REVIEW.md`. The draft is now considered ready for a final pass by a practising software-licensing attorney before publication.

**Substantive changes accepted from the review passes**

- §0 Operator definition: added affiliate "Control" framework (≥ 50% voting power, contractual control, common control). Closes shell-company exploit of internal-use exemption.
- §0 Service definition: API interactions explicitly included as a third interaction modality.
- §0 Operator Source Code: scope language tightened from "constitutes the distinctive functionality" to "necessary to provide the material user-facing functionality." More legally tractable; "necessary" is a test a court can evaluate.
- §0 Material user-facing functionality: configuration-as-code (Terraform, Helm charts, orchestration manifests) explicitly within scope.
- §13.2(a): mixed-licence operator code handled via "to the extent you have the right to license it under this Licence, and otherwise under terms that permit recipients to read, copy, modify, and run." Earlier draft had assumed operators could relicense everything under SciPL — incorrect for stacks containing third-party copyleft components.
- §13.2(b): retention period now keyed to "after public access to the Service has permanently ceased" (more precise than "after the Service is shut down").
- §13.2(d): scope of anti-circumvention prohibition narrowed to "Operator Source Code that you are required to make available under this Section."
- §13.4(e) (NEW): secrets / credentials / private keys / personal data / trade-secrets-not-embodied-in-code / law-violating-disclosures explicitly carved out. Critical for legal compliance — without this, the licence would have required disclosures that themselves violate other laws.
- §13.5: keyed to "personnel of the Operator" plus "natural persons acting on behalf of the Operator within the scope of their engagement." Affiliate scope follows the new "Operator" definition.
- §13.6(a): release notice must identify both the existence of mixed licensing and which licence each part is under (recipients need to know what governs each part).
- §14: licensor's discretion stated as absolute. "No obligation to respond, negotiate, or enter into any such agreement." Defends against jurisdictions that could otherwise read §14 as a "promise to negotiate in good faith."
- §15: re-framed as a "rule of construction and notice of licensing intent"; explicitly disclaims expanding the meaning of "derivative work" under applicable law. Defuses the strongest critique of SSPL — that it tries to expand copyright through licensing language. SciPL §15 explicitly does not.
- §16: steward role formalized; initial steward is the licensor, who may designate a successor by public notice.

**Recommendation rejected**

- A governing-law clause was added to §20 in the second review pass and reverted in the cleanup pass. Reason: AGPLv3, GPLv3, MIT, Apache, MPL, BSD, RPL, and even SSPL all omit governing-law clauses, on a long-standing public-licence practitioner consensus that contract-first framing weakens copyright-conditional enforcement, exposes the licensor to consumer-protection challenges in some jurisdictions, and does not prevent foreign-jurisdiction lawsuits (which are a function of personal jurisdiction, not choice of law). The clause may be revisited if SciPL acquires institutional adopters who require a chosen-law framework; for v1.0 of a single-author scientific licence, omission is the more defensible default.

**On LLM legal review**

LLMs in a legal-review role tend to produce competent corporate-contracts-style suggestions and miss public-licence-tradition nuances. The governing-law recommendation is the canonical example. This is fine for iterative drafting; before publication, a practising software-licensing attorney (SFLC pro bono, Heather Meeker, or Kyle Mitchell) should review.

**Implication**: `SciPL-1.0-DRAFT.md` is now in shape for final practising-counsel review. After that review, it becomes `SciPL-1.0` and proceeds to SPDX submission and adoption on a reference project. AGPLv3 boilerplate sections still need to be inlined verbatim before publication.

---

## D12 — AGPLv3 boilerplate inlined (resolved May 2026)

**Decision**: Sections 1–12 and 17–19 of SciPL-1.0-DRAFT now contain the verbatim AGPLv3 text (FSF, 19 November 2007), with the following substitutions and structural changes applied:

- `License` → `Licence` throughout, except in proper-name references to the GNU GPL/AGPL themselves (e.g., "GNU General Public License") and in the SPDX header convention (`SPDX-License-Identifier`).
- `this License` → `this Licence` wherever the antecedent is the licence document itself (now SciPL).
- §7(a) cross-reference: `sections 15 and 16 of this License` → `sections 17 and 18 of this Licence`. Required by SciPL's renumbering: AGPLv3's warranty (§15), liability (§16), and interpretation (§17) shift to SciPL §§ 17–19 because of the three new sections (§§ 13–15).
- Verb forms (`licensed`, `licensing`, `licensee(s)`) preserved in their US/UK-shared spelling. Only the noun "licence" takes the British form.

**Author-protection paragraph added to §16**: AGPLv3 §14's fourth paragraph ("Later licence versions may give you additional or different permissions. However, no additional obligations are imposed on any author or copyright holder as a result of your choosing to follow a later version.") was carried over to SciPL §16. This protects authors who release SciPL'd software with "or any later version" from being exposed to obligations under future licence versions they did not author. The earlier draft of §16 had omitted it.

**§0 cleanups during inlining**:
- The "Appropriate Legal Notices" definition was expanded from a brief paraphrase to the full AGPLv3 text (which adds the menu-prominent-item rule and clarifies what the notice must state).
- The "Corresponding Source" introductory line was changed to a pointer to §1 (the now-inlined full definition), removing the previous external reference to "AGPLv3 §1".

**Sections deliberately not inlined**:
- AGPLv3 §13 (Remote Network Interaction; Use with the GNU General Public License). Replaced wholesale by SciPL §13 (Network Reciprocity). The "Use with the GNU General Public License" sub-provision in AGPLv3 §13 is not carried over — SciPL §15 declares incompatibility with the GPL/AGPL family for single-derivative-work combination.
- AGPLv3 §14 (Revised Versions of this License). Replaced by SciPL §16, which substitutes a SciPL stewardship mechanism for AGPLv3's FSF stewardship. Otherwise tracks AGPLv3 §14 closely.
- AGPLv3 Preamble. Replaced by SciPL preamble, which establishes SciPL as the spiritual successor to GPLv3 and AGPLv3 and explains the host-and-hide motivation.

**Implementation note**: Inlining was done programmatically via a Python script (`/tmp/inline_agpl.py`) to ensure consistent application of substitutions across all sections and to avoid manual transcription errors. The script reads the AGPLv3 text fetched from `https://www.gnu.org/licenses/agpl-3.0.txt` and substitutes the AGPL section bodies into the SciPL placeholder positions. A pre-inline backup is preserved at `SciPL-1.0-DRAFT.md.before-inline` until the final practising-counsel review confirms the inlining.

**Verification performed**:
- Zero remaining `[Adapted verbatim from AGPLv3 §N.]` placeholders.
- Zero erroneous `licenced` / `Licenced` / `licencing` / `Licencing` / `licencee` substitutions.
- The five remaining `License` instances all correctly preserved (proper-name references and SPDX headers).
- §7(a) cross-reference correctly says "sections 17 and 18 of this Licence".
- Section structure preserved as §0, §1–§20.

**Implication**: The draft is now a complete licence document, not a skeleton with placeholders. It can be sent to practising counsel for final review. Pre-publication tasks: practising-counsel review, fill bracketed placeholders (date, year, licensor name, canonical URL, contact), SPDX submission for `SciPL-1.0`, adoption on a reference project.

---

## D13 — Third revision pass: §13 restructuring, Operator Group split, §2/§9 hooks (resolved May 2026)

**Decision**: A third revision pass made several substantive structural improvements to SciPL-1.0-DRAFT, plus a QC sweep caught and fixed three drafting bugs. The pass changes are recorded here for the legal-review trail.

### Substantive structural changes

- **New §13.3 "Rights in Operator Source Code"** — explicit copyright and patent grants flowing from Operators to recipients of Operator Source Code released pursuant to §13. Three paragraphs: (i) copyright licence to read/copy/modify/run/propagate/convey; (ii) patent licence in claims that would be infringed by those activities, excluding claims infringed only by recipient's further modification; (iii) carve-out for OSC released under non-SciPL terms per §13.2(a). Old §13.3–§13.7 renumbered to §13.4–§13.8. Cross-references throughout the document updated.

- **"Operator Group" added as a separate defined term in §0** — the affiliate-Control concept is now distinct from the "Operator" definition. "Operator" refers to the directly-controlling entity (or each of them, in joint-control cases). "Operator Group" refers to the Operator and its affiliates (entities that Control, are Controlled by, or are under common Control with the Operator). Sections that need affiliate scope (§13.4 OSC scope, §13.6 internal-use exemption, the Service definition) use "Operator Group"; sections that need narrow scope use "Operator."

- **§2 (Basic Permissions) modified** — added the SciPL-specific hook: "operating the Program as part of a Service is permitted only subject to Section 13." This anchors §13 enforcement in the basic-permission grant rather than relying on §13 standing alone.

- **§9 (Acceptance Not Required) modified** — extended acceptance-by-conduct to include operating as a Service: "operating the Program as part of a Service is permitted only under Section 13. Therefore, by modifying or propagating a covered work, or by operating the Program as part of a Service, you indicate your acceptance of this Licence to do so."

- **§13.7(b) anti-gatekeeping language added** — Operator Source Code must be made available "without fee, individualized approval, non-disclosure agreement, or other discretionary gatekeeping. Authentication, registration, rate limiting, or similar controls may be used only to the extent reasonably necessary to prevent abuse and must not materially impair ordinary access by users of the Service."

- **Drafting-notes framing softened on AGPLv3 inlining** — the AGPLv3-derived sections (§§ 1–12, 17–19) are now described as "provisionally inlined" with substitutions, not as verbatim copies. The status banner notes that counsel must restore to verbatim AGPLv3 wording or confirm an independent redraft before publication. This is the correct cautious position: the substitutions (License → Licence, §7(a) renumbering, the §2 and §9 SciPL hooks) take SciPL out of the FSF's verbatim-copying permission, so SciPL cannot claim to be a verbatim copy of AGPLv3.

### QC fixes applied during the pass

- **Service definition (§0) parse-error fix** — original wording "any party other than the Operator, or other than personnel of the Operator acting within the scope of their engagement" parses as "[not Operator] OR [not personnel]," which is logically true for almost every party and makes the Service definition too broad. Rewrote to "a party who is neither the Operator (or a member of the Operator Group) nor a natural person acting on behalf of the Operator or Operator Group within the scope of their engagement," correctly excluding both. Also extended to Operator Group to align with §13.6.

- **Conceptual debt table cross-reference fix** — the entry "Stack-disclosure scope (§13.3)" was a stale reference to the pre-renumbering §13.3 (now §13.4 "Scope of Operator Source Code"). Updated to §13.4.

- **OSC definition parallelism fix** — clause (a) said "modifications the Operator has made," while clause (b) extended to "Operator or a member of the Operator Group." Made (a) parallel: "modifications the Operator or a member of the Operator Group has made."

### What this round did NOT change

- The four paths analysis (D1, D4) — still N4 (SSPL-broad with cloud-native carve-outs and CAL-style framing).
- The Marsyas-style informal commercial side (D3) — still §14, untouched.
- §15 compatibility framing (D11) — still rule-of-construction, no expansion of "derivative work."
- §20 governing law (D11) — still omitted, on public-licence-tradition grounds.
- §16 stewardship (D11) — still licensor-as-initial-steward with successor-designation by public notice.

### Implication

The draft is now structurally complete. The remaining open items per `SciPL-1.0-DRAFT.md` are: (i) practising-counsel review (the AGPL-inlining must be restored to verbatim or confirmed as independent redraft); (ii) bracketed placeholders to fill (date, year, licensor name, canonical URL, contact); (iii) SPDX submission for `SciPL-1.0`; (iv) adoption on a reference project.

---

## How to use this log

When making subsequent SciPL design decisions, append a new D-numbered entry. When revisiting a decision, edit the existing entry in place but add a "Revised: [date]" note with the new reasoning. Don't delete entries.

This log is the single source of truth for "what did we decide and why." If a doc anywhere in this directory disagrees with this log, the log wins until updated.
