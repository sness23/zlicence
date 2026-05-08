# SCIENCE PUBLIC LICENCE — Version 1.0 — DRAFT

**Status: DRAFT. Preliminary legal critique performed May 2026. Must be reviewed by a practicing software-licensing lawyer before publication.**

SPDX-License-Identifier (proposed): `SciPL-1.0`

This file is the working draft of SciPL v1.0. It is structured as the final license document with drafting notes prepended. The drafting notes are not part of the license; they are guidance for review.

---

## DRAFTING NOTES (not part of the licence)

**This is a draft.** It has undergone an initial legal review (see `LEGAL-REVIEW.md`). It is built on the AGPLv3 (FSF, 2007) with substantive changes to ensure network reciprocity (§13), handle informal arrangements (§14), and clarify compatibility (§15).

### Sections requiring lawyer attention, in priority order

1. **§13 (Network Reciprocity)** — the novel core. Two LLM-assisted review passes have refined the trigger language, the "material user-facing functionality" test, the §13.4 carve-outs (especially §13.4(e) for secrets/credentials/personal-data), the affiliate-Control internal-use exemption, and the mixed-licence handling in §13.2(a). Practising counsel should confirm these and stress-test against concrete cloud-native deployment scenarios.
2. **§0 (Definitions)** — the new defined terms `Service`, `Operator`, `Control`, `Operator Source Code`, `Excluded Software`, and the explanatory phrase "material user-facing functionality" all carry meaningful weight in §13. Confirm internal consistency and the reach of the affiliate-Control framing.
3. **§14 (Informal Alternative Arrangements)** — currently framed as licensor's absolute discretion to enter (or decline) a separate written agreement; explicitly disclaims any duty to negotiate. Confirm this is robust against jurisdictions that recognise pre-contractual good-faith obligations.
4. **§15 (Licence Compatibility)** — now framed as a rule of construction and notice of licensing intent (not a unilateral declaration of incompatibility), with an explicit disclaimer that the section does not expand the meaning of "derivative work." This was the second-pass fix; confirm the framing holds against common combination scenarios (e.g., SciPL + Apache-2.0, SciPL + public domain, SciPL + LGPL).
5. **AGPLv3 boilerplate inlining** — §§ 1–12, 17–19 are still placeholders. Inlining must happen before publication. Each section should be cross-checked against §§ 13–15: in particular, AGPLv3 §7's "additional terms" language and AGPLv3 §13's "remote network interaction" (which is replaced wholesale by SciPL §13).
6. **The Preamble** — legally non-operative but rhetorically important. Confirm it is consistent with §§ 13–15 in framing.

### Sections adapted verbatim or near-verbatim from AGPLv3

- §1 (Source Code), §2 (Basic Permissions), §3 (No Denying Users' Rights), §4 (Conveying Verbatim Copies), §5 (Conveying Modified Source Versions), §6 (Conveying Non-Source Forms), §7 (Additional Terms), §8 (Termination), §9 (Acceptance Not Required), §10 (Automatic Licensing of Downstream Recipients), §11 (Patents), §12 (No Surrender of Others' Freedom), §16 (Revised Versions), §17 (Disclaimer of Warranty), §18 (Limitation of Liability), §19 (Interpretation).

For brevity, this draft refers to those sections by AGPLv3 reference. The final published licence will include the full text of each, copied verbatim from AGPLv3 (which the FSF permits). Lawyer review should confirm verbatim copy is appropriate for each section and flag any that need adjustment given §13's changes.

### What SciPL is not

- Not OSI-approved. §13's scope is intended to reach beyond derivative works in the manner that led to the OSI's rejection of SSPL §13 in 2019. SciPL inherits that classification. SciPL should not be described as "open source" in the OSI sense.
- Not GPL-compatible. §15 declares incompatibility with the GPL/AGPL family for purposes of single-derivative-work combination, on the basis that §13 imposes obligations the GPL/AGPL "no further restrictions" rule (GPLv3 §10) does not permit downstream licences to impose. The Program may be deployed alongside, communicate with, or interoperate with works under those licences over network or process boundaries, but may not be combined with them into a single derivative work.
- Not affiliated with the Free Software Foundation. SciPL adopts AGPLv3 boilerplate under the FSF's verbatim-copying permission but is a separate licence.

### Conceptual debt

| SciPL element | Adapted from |
|-------------|--------------|
| Boilerplate (most sections) | AGPLv3 (FSF, 2007) |
| Network-reciprocity trigger (§13.1) | RPL-1.5 deployment trigger; AGPLv3 §13 |
| Stack-disclosure scope (§13.3) | SSPL-1.0 §13 with explicit cloud-native carve-outs |
| User-rights framing (§13 preamble) | CAL-1.0 user-autonomy framing |
| Informal arrangements notice (§14) | Marsyas operating model |

---

## SCIENCE PUBLIC LICENCE

Version 1.0, [DATE]

Copyright (C) [YEAR] [LICENSOR NAME]

Everyone is permitted to copy and distribute verbatim copies of this licence document, but changing it is not allowed.

### Preamble

The Science Public Licence (SciPL) is the spiritual successor to the GNU General Public License version 3 (GPLv3, 2007) and the GNU Affero General Public License version 3 (AGPLv3, 2007).

GPLv3 extended the GPL family's strong copyleft to address the threats of its time: hardware that refused to run modified software, software patents that threatened free implementations, and digital restrictions that would deny users access to their own data. AGPLv3, published five months after GPLv3, addressed a further threat: software offered to users only as a remote service, where the operator could modify the program without ever distributing it and so escape the source-disclosure obligations of classical copyleft.

AGPLv3's solution to the network-service problem (its Section 13) closed the loophole partially. Two limits were built into its design. First, AGPLv3 §13 only triggered when the operator modified the program; an operator who deployed an unmodified copy behind a proprietary stack escaped entirely. Second, AGPLv3 §13's source-disclosure obligation reached only the AGPLv3'd program itself and not the surrounding service stack, so the orchestration, integration, user-facing interfaces, and operational logic of a service could remain proprietary while the licensed component was nominally open.

In the years since 2007, the network-service deployment model has become the dominant way scientific and infrastructure software is consumed. The AGPLv3 limits have been exploited at scale. Software that the original authors intended to be open has been systematically captured into proprietary services where the implementation cannot be inspected, audited, or reproduced. The result is software that is technically free in the abstract but practically opaque in the deployments that matter.

For software whose value depends on user inspection — and scientific software is the canonical case, since the entire value of the software depends on the user being able to verify what it does — this is unacceptable. A scientific tool whose deployed pipeline cannot be inspected is a scientific tool that produces non-reproducible results. SciPL exists to address this directly.

SciPL closes the AGPLv3 §13 limits. Its network-reciprocity clause (Section 13) triggers on deployment, not on modification, and reaches operator-controlled code and configuration authored by or for the operator that are necessary to provide the material user-facing functionality of the resulting service. It carves out third-party software and third-party services outside the operator's disclosure rights, including operating systems, language runtimes, generic infrastructure, and proprietary cloud-provider services, so that compliance is achievable in modern cloud-native deployments. It frames the obligation in terms of user rights: users of a service have the right to inspect what they are running, and operators of services that include SciPL software undertake to honour that right.

SciPL accepts the costs of this position. SciPL is **source-available** software, not "open source" in the sense of the Open Source Initiative's Open Source Definition, because Section 13 reaches some operator-controlled service code and configuration beyond the licensed work itself. SciPL is intended to be **incompatible** with the GNU General Public License family for combination into a single derivative work, because Section 13 imposes obligations that those licences do not permit downstream licences to impose.

For users who cannot or will not comply with the public terms of SciPL — typically because Section 13 is incompatible with their service architecture or business model — SciPL provides for informal alternative arrangements (Section 14). The licensor may, at the licensor's sole and absolute discretion, enter into a separate written agreement with an individual licensee that modifies, waives, or replaces obligations under SciPL. The licensor is under no obligation to negotiate or enter into any such agreement. Any such agreement is not part of this Licence and does not modify the rights or obligations of any other licensee under this Licence.

The terms and conditions for use, copying, distribution, modification, and network deployment follow.

### TERMS AND CONDITIONS

#### 0. Definitions

"This Licence" refers to version 1.0 of the Science Public Licence.

"Copyright" also means copyright-like laws that apply to other kinds of works, such as semiconductor masks.

"The Program" refers to any copyrightable work licensed under this Licence. Each licensee is addressed as "you". "Licensees" and "recipients" may be individuals or organizations.

To "modify" a work means to copy from or adapt all or part of the work in a fashion requiring copyright permission, other than the making of an exact copy. The resulting work is called a "modified version" of the earlier work or a work "based on" the earlier work.

A "covered work" means either the unmodified Program or a work based on the Program.

To "propagate" a work means to do anything with it that, without permission, would make you directly or secondarily liable for infringement under applicable copyright law, except executing it on a computer or modifying a private copy. Propagation includes copying, distribution (with or without modification), making available to the public, and in some countries other activities as well.

To "convey" a work means any kind of propagation that enables other parties to make or receive copies. Mere interaction with a user through a computer network, with no transfer of a copy, is not conveying.

An interactive user interface displays "Appropriate Legal Notices" to the extent that it includes a convenient and prominently visible feature that (1) displays an appropriate copyright notice, and (2) tells the user that there is no warranty for the work (except to the extent that warranties are provided), that licensees may convey the work under this Licence, and how to view a copy of this Licence. If the interface presents a list of user commands or options, such as a menu, a prominent item in the list meets this criterion.

"Corresponding Source" is defined in Section 1.

A "**Service**" means any deployment of the Program (modified or unmodified) such that any party other than the Operator can interact with the Program over a computer network, whether the interaction is direct (e.g. a user submitting requests through a user interface), indirect (e.g. a user's request reaching the Program through other software the Operator controls), or via an Application Programming Interface (API).

An "**Operator**" means the natural person or legal entity that controls a Service. Where multiple parties jointly control a Service — for example, by sharing operational responsibility, by federating components of the Service, or by structuring the Service across affiliated entities — each such party is an Operator, but each Operator is responsible under Section 13 only for Operator Source Code that the Operator controls or has the right to disclose. For purposes of this Licence, "Operator" includes the Operator and any entity that Controls, is Controlled by, or is under common Control with the Operator.

"**Control**" means the possession, direct or indirect, of the power to direct or cause the direction of the management and policies of an entity, whether through the ownership of more than fifty percent (50%) of the voting power, by contract, or otherwise.

The "**Operator Source Code**" of a Service means the source code for:

(a) the Program, including any modifications the Operator has made to it; and

(b) any other software and configuration files, in each case authored by or for the Operator and controlled by the Operator, that are necessary to provide the material user-facing functionality of the Service —

sufficient that a third party of ordinary skill could install and run an instance of the Service using only the released Operator Source Code, the Program, and Excluded Software under §13.4.

"Material user-facing functionality" means the functionality that a reasonable user would understand as part of the Service being offered, other than functionality supplied solely by software listed in §13.4 (Excluded Software). By way of example and without limiting the meaning of the term, material user-facing functionality typically includes bespoke pre-processing or post-processing of inputs and outputs; integrations with data sources, models, or other services; user interfaces and APIs developed for the Service; workflow or orchestration logic authored for the Service; and configuration and configuration-as-code (including but not limited to Terraform, Helm charts, and orchestration manifests) authored for the Service that is necessary to cause the Service to operate as offered to users.

#### 1. Source Code

[Adapted verbatim from AGPLv3 §1.]

#### 2. Basic Permissions

[Adapted verbatim from AGPLv3 §2.]

#### 3. Protecting Users' Legal Rights From Anti-Circumvention Law

[Adapted verbatim from AGPLv3 §3.]

#### 4. Conveying Verbatim Copies

[Adapted verbatim from AGPLv3 §4.]

#### 5. Conveying Modified Source Versions

[Adapted verbatim from AGPLv3 §5.]

#### 6. Conveying Non-Source Forms

[Adapted verbatim from AGPLv3 §6.]

#### 7. Additional Terms

[Adapted verbatim from AGPLv3 §7. Note: §7's "no further restrictions" provision is what makes SciPL incompatible with the GPL family. Section 15 of this Licence acknowledges this honestly.]

#### 8. Termination

[Adapted verbatim from AGPLv3 §8. Includes the 30-day cure provision and reinstatement.]

#### 9. Acceptance Not Required for Having Copies

[Adapted verbatim from AGPLv3 §9.]

#### 10. Automatic Licensing of Downstream Recipients

[Adapted verbatim from AGPLv3 §10.]

#### 11. Patents

[Adapted verbatim from AGPLv3 §11. Includes the patent grant and the patent-litigation termination provision.]

#### 12. No Surrender of Others' Freedom

[Adapted verbatim from AGPLv3 §12.]

#### 13. Network Reciprocity

If you operate a Service that uses the Program, this Section requires you to make available the Program, any modifications to it, and the Operator Source Code to the extent and in the manner set out below.

##### 13.1 Trigger

If you operate a Service that uses the Program, you must comply with this Section. This obligation applies whether or not you have modified the Program and regardless of the form in which the Program participates in the Service.

##### 13.2 Obligation

For the duration of operation of the Service, and for a period of not less than three years after public access to the Service has permanently ceased, you must:

(a) make the Operator Source Code available to any party who interacts with the Service, at no charge, by means of a publicly accessible network server, under the terms of this Licence to the extent you have the right to license it under this Licence, and otherwise under terms that permit recipients to read, copy, modify, and run that Operator Source Code;

(b) keep the Operator Source Code current with the version of the Service that is operating, with updates published within a reasonable period after deployment of any change;

(c) provide, within the Service or in documentation that any user of the Service can readily access, prominent notice of how the Operator Source Code may be obtained;

(d) take no measures, technological or contractual, that prevent users of the Service from obtaining, modifying, or running the Operator Source Code that you are required to make available under this Section.

##### 13.3 Scope of Operator Source Code

The Operator Source Code, as defined in §0, includes the Program and any code or configuration files authored by or for the Operator, controlled by the Operator, and necessary to provide the material user-facing functionality of the Service. The release must be sufficient that a third party of ordinary skill could install and run an instance of the Service using the released materials together with Excluded Software.

Whether code or configuration is within scope shall be determined by its function in the Service as operated. Software or configuration that is functionally trivial, purely incidental, purely administrative, generic infrastructure, or third-party software that you did not author and do not control is not within the scope of this Section. Software or configuration that materially affects the behaviour, outputs, integrations, workflow, or user-facing characteristics of the Service is within scope if it otherwise falls within the definition of Operator Source Code.

##### 13.4 Excluded Software

For purposes of this Licence, the items listed in this §13.4 are "Excluded Software."

The following are not within the scope of Operator Source Code, and you are not required by this Section to release source code, object code, configuration, credentials, or other material for them:

(a) operating system kernels and their first-party utilities, where the kernel and utilities are distributed by their authors under licences other than this Licence;

(b) programming language runtimes, standard libraries, compilers, and interpreters, where these are distributed under licences other than this Licence and used as-is;

(c) third-party software that you obtain under a licence other than this Licence and use without modification, including but not limited to general-purpose databases, message queues, web servers, key-value stores, and similar generic infrastructure;

(d) services operated by third parties not under your control, including but not limited to public cloud-provider compute, storage, networking, queue, identity, machine-learning, observability, billing, and managed-database services that you consume but do not operate;

(e) secrets, credentials, private keys, access tokens, personal data, trade secrets not embodied in Operator Source Code, and other information whose public release would itself violate law or a binding obligation independent of this Licence; and

(f) the hardware on which the Service runs.

This list of exclusions is intended to make compliance achievable in cloud-native deployments. It is not intended to permit Operators to escape this Section by misclassifying operator-authored code or configuration as "infrastructure". Code or configuration that otherwise falls within the definition of Operator Source Code remains within scope regardless of whether it is deployed via, alongside, or in dependence on Excluded Software.

##### 13.5 Internal-Use Exemption

This Section does not apply to a Service that is accessible only to personnel of the Operator and to natural persons acting on behalf of the Operator within the scope of their engagement. For this purpose, personnel includes employees, officers, faculty, students, contractors, temporary workers, and affiliated researchers acting for the Operator in that capacity.

A Service that is accessible to any party other than such personnel or such natural persons acting on behalf of the Operator — including but not limited to customers, members of the public, members of other organizations, attendees of a public service, or contractors of other organizations operating in their own capacity — is subject to this Section.

Where an Operator operates a Service for its own members and a related Service for the public, the public Service is subject to this Section regardless of the existence of the internal Service.

##### 13.6 Form of Release

Operator Source Code released under this Section must be:

(a) accompanied by a notice identifying which parts are provided under this Licence and which, if any, are provided under other terms pursuant to §13.2(a), and identifying the licence under which each such part is provided;

(b) made available via at least one publicly accessible network server that any user of the Service can reach without authentication or registration, except as reasonably necessary to prevent abuse;

(c) downloadable as a single archive or repository (including build scripts and configuration), or via a version-control system that is publicly readable;

(d) accompanied by sufficient documentation for a third party of ordinary skill to install and run an instance of the Service.

##### 13.7 Alternative Arrangements

Section 14 provides for alternative arrangements with the licensor. Where you have entered into a separate written agreement with the licensor that addresses obligations under this Section, the terms of that separate agreement govern your obligations under this Section to the extent stated in that agreement.

#### 14. Informal Alternative Arrangements

This Licence does not, by itself, provide for any commercial or paid arrangement. The licensor may, at the licensor's sole discretion, enter into a separate written agreement with any individual licensee that modifies, waives, or replaces any obligation under this Licence, including without limitation Section 13.

The licensor's discretion to enter into such agreements is absolute. The licensor is under no obligation to respond to, negotiate, or enter into any such separate agreement, to offer such agreements on uniform terms, or to offer any such agreement at all. Any such agreement is separate from this Licence and does not modify any other licensee's rights or obligations under this Licence.

To request an alternative arrangement, contact the licensor through the contact information published with the licensed work.

#### 15. Licence Compatibility

This Licence is intended to be incompatible, for purposes of creating or conveying a single derivative work, with the GNU General Public License (any version), the GNU Affero General Public License (any version), and any other licence that prohibits the imposition of additional downstream obligations of the kind imposed by Section 13.

Accordingly, you may not combine the Program with code under any such licence in a manner that would require the resulting single derivative work to be distributed, licensed, or made available simultaneously under both this Licence and such other licence. The Program may be deployed alongside, may communicate with, and may interoperate over network or process boundaries with works under such licences without thereby creating a single derivative work.

This statement is intended as a rule of construction and notice of licensing intent. It does not expand the meaning of "derivative work" or any analogous concept under applicable law.

#### 16. Revised Versions of this Licence

The steward of this Licence may publish revised and new versions of the Science Public Licence. Such versions will be similar in spirit to the present version, but may differ in detail to address new problems or concerns. The initial steward of this Licence is the licensor of the Program, who may designate a successor steward by public notice.

Each version is given a distinguishing version number. If the Program specifies that a certain numbered version of this Licence "or any later version" applies to it, you have the option of following the terms and conditions either of that numbered version or of any later version published by the steward. If the Program does not specify a version number, you may choose any version ever published by the steward.

If the Program specifies that a proxy can decide which future versions of this Licence can be used, that proxy's public statement of acceptance of a version permanently authorises you to choose that version for the Program.

#### 17. Disclaimer of Warranty

[Adapted verbatim from AGPLv3 §15.]

THERE IS NO WARRANTY FOR THE PROGRAM, TO THE EXTENT PERMITTED BY APPLICABLE LAW. EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT HOLDERS AND/OR OTHER PARTIES PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM IS WITH YOU. SHOULD THE PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

#### 18. Limitation of Liability

[Adapted verbatim from AGPLv3 §16.]

IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MODIFIES AND/OR CONVEYS THE PROGRAM AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE PROGRAM (INCLUDING BUT NOT LIMITED TO LOSS OF DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY YOU OR THIRD PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER PROGRAMS), EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

#### 19. Interpretation of Sections 17 and 18

[Adapted verbatim from AGPLv3 §17.]

If the disclaimer of warranty and limitation of liability provided above cannot be given local legal effect according to their terms, reviewing courts shall apply local law that most closely approximates an absolute waiver of all civil liability in connection with the Program, unless a warranty or assumption of liability accompanies a copy of the Program in return for a fee.

#### 20. Severability

If any provision of this Licence is held to be unenforceable in any jurisdiction, that finding shall not affect the enforceability of any other provision in that jurisdiction or the enforceability of any provision in any other jurisdiction.

END OF TERMS AND CONDITIONS

---

## How to Apply this Licence to Your Programs

If you develop a new program and you want it to do the most good for users while preventing host-and-hide of your work, the recommended way is to make it free software which everyone can redistribute, modify, and run and which, if operated as a network service to third parties, requires the operator to release the source required by Section 13.

To do so, attach the following notices to the program. It is safest to attach them to the start of each source file to most effectively state the exclusion of warranty; and each file should have at least the "copyright" line and a pointer to where the full notice is found.

```
[one-line description of the program]
Copyright (C) [year] [name of author]

This program is licensed under the Science Public Licence v1.0
(SPDX: SciPL-1.0), as published by [licensor / steward]. You may
use, modify, and redistribute it under the terms of that licence.

If you operate this program as a network service to third parties,
the licence may require you to publish the Program, your
modifications to it, and certain operator-authored code and
configuration necessary to provide the service. See Section 13
of the licence.

For arrangements not covered by the public licence (for example,
service deployments where Section 13 is incompatible with your
architecture), contact [licensor contact].

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
licence for details.

SPDX-License-Identifier: SciPL-1.0
```

The full text of the Science Public Licence is available at [canonical-url].

---

## Appendix: Drafting commentary (not part of the licence)

### Why the trigger is "deployment of a Service" rather than "modification"

This closes the first AGPLv3 §13 hole. The AGPLv3 only triggered on modification of the program; an Operator deploying an unmodified copy escaped entirely. SciPL §13 triggers on any service deployment, modified or not. This was the user's primary complaint about AGPL.

### Why "material user-facing functionality" rather than "all programs you use"

This is the SSPL drafting problem corrected. SSPL §13's "all programs that you use to make the Program available as a service" is incoherent in cloud-native deployments — taken literally, it would require the Operator to release the kernel, AWS Lambda, the laptop the developer used. SciPL instead uses "material user-facing functionality" together with explicit carve-outs (§13.4) so that compliance is achievable while still reaching operator-authored service logic that materially affects what users receive.

### Why the internal-use exemption

This addresses the case of universities, labs, and other organizations running SciPL software for their own internal purposes. Without the exemption, every internal cluster running a SciPL'd tool would be obligated to publish its orchestration. That would be a significant burden on small academic groups and would discourage adoption with no corresponding benefit. The exemption is keyed to personnel of the operating organization and persons acting on its behalf within the scope of their engagement; a service open to anyone else is subject to §13.

### Why the user-rights framing

This is borrowed from CAL-1.0. Framing the obligation as "users have the right to inspect what they are running" rather than "operators must release their stack" is more philosophically defensible against the "this is just SSPL" critique, and it more accurately describes what the Licence is actually doing. The obligation runs to the users of the service; the operator is the duty-bearer but not the beneficiary.

### Why §15 (Licence Compatibility) is in the licence

Many drafted licences omit honest compatibility statements and leave practitioners to discover incompatibilities through litigation. SciPL §15 states the GPL/AGPL incompatibility plainly. This is uncomfortable but honest, and it prevents naive combinations that would create unenforceable license states.

### What §14 is and isn't

Section 14 is a notice that informal arrangements are possible. It is not a contractual obligation on the licensor to grant arrangements, not a statement that arrangements are uniform, and not a unilateral offer. The licensor retains absolute discretion. The Marsyas operating model is the precedent.

### Style choices

- "Licence" (UK spelling) throughout to distinguish from the GPL family.
- Numbered sections following AGPLv3 ordering where applicable, with new sections (§13, §14, §15) inserted at relevant points.
- Boilerplate sections referenced rather than inlined for draft brevity. The published licence will inline AGPLv3 text verbatim under the FSF's permission to copy this licence document verbatim.

### Resolved during the May 2026 review pass

- §0 Service definition: API interactions explicitly included.
- §0 Operator: affiliate "Control" definition (≥ 50% voting power, contractual control, common control) added; joint-operator scope limited to "Operator Source Code that the Operator controls or has the right to disclose."
- §0 Material user-facing functionality: configuration-as-code (Terraform, Helm charts, orchestration manifests) explicitly within scope.
- §13.2(a): mixed-licence operator code addressed via "to the extent you have the right to license it under this Licence, and otherwise under terms that permit recipients to read, copy, modify, and run."
- §13.2(d): scoped to "Operator Source Code that you are required to make available under this Section" (does not reach unrelated code).
- §13.4(e): secrets / credentials / personal data / trade-secrets / law-violating disclosures carved out. Critical for legal compliance.
- §13.5 internal-use exemption: now keyed to "personnel of the Operator" with the affiliate-control definition; "scope of engagement" qualifier added.
- §13.6(a): notice must identify both that other terms apply and which other licence each part is under.
- §14: licensor's discretion stated as absolute; no obligation to respond, negotiate, offer uniform terms, or grant any agreement.
- §15: framed as a rule of construction and notice of licensing intent rather than a unilateral declaration of incompatibility; explicitly does not expand the meaning of "derivative work."
- §16: stewardship formalized; initial steward is the licensor, who may designate a successor by public notice.

### Remaining open items

- **§20 governing law** — deliberately omitted, following the AGPLv3 / GPLv3 / MIT / Apache / MPL tradition. Public-licence practitioner consensus (FSF, Software Freedom Conservancy, Heather Meeker, Kyle Mitchell) is that a governing-law clause in a public copyleft licence is net-negative for global enforceability: it re-frames the licence as contract-first rather than copyright-condition-first, can weaken enforcement in jurisdictions with strong consumer-protection regimes, and does not in fact prevent foreign-jurisdiction lawsuits (which are a function of personal jurisdiction, not choice of law). The clause may be revisited if SciPL acquires institutional adopters who require a chosen-law framework. For v1.0 of a single-author scientific licence, omission is the more defensible default.
- **AGPLv3 boilerplate sections (§§ 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 17, 18, 19)** — still placeholder references in this draft. The published version must inline AGPLv3 text verbatim under the FSF's permission to copy this licence document verbatim. Each inlined section should be cross-checked against §§ 13–15 for any wording that conflicts with SciPL's added obligations (most notably, AGPLv3 §7's "additional terms" language and §13's "remote network interaction" — the latter is replaced wholesale by SciPL §13).
- **Patent grant scope (§11, AGPLv3 verbatim)** — when an Operator releases Operator Source Code under SciPL pursuant to §13.2(a), the §11 patent grant in the Operator's essential patent claims attaches to that release as a consequence of releasing "under the terms of this Licence." For mixed-licence parts released under non-SciPL terms (per the second clause of §13.2(a)), the patent grant runs under the underlying licence. This works as drafted but should be confirmed by practicing counsel during the inlining of §11.
- **Bracketed placeholders** — `[DATE]`, `[YEAR]`, `[LICENSOR NAME]`, `[licensor / steward]`, `[licensor contact]`, `[canonical-url]` all need to be filled in for v1.0 publication.
- **Final practising-counsel review** — the draft has been improved through two LLM-assisted review passes (this file's revision history). Before publication on a real project, one pass with a practising software-licensing lawyer is recommended. SFLC pro bono, Heather Meeker, or Kyle Mitchell are the natural candidates.
