# SciPL-1.0 — Draft Outline (Skeleton, NOT the License)

This is a section-by-section skeleton mapping each part of SciPL to its source. After the simplification (Marsyas-style commercial side, no academic exemption), SciPL is essentially **AGPLv3 with a different §13**. Most of the surrounding text is AGPLv3 boilerplate.

It is **not** license text. Drafting cannot begin until the open question in `QUESTIONS.md` (network clause scope) is settled.

## Front matter

```
                  SCIENCE PUBLIC LICENCE
                       Version 1.0

                Copyright (C) [year] [author]

[Pointer to the canonical text on a stable URL]
```

## Preamble (modeled on GPLv3's, retoned for SciPL)

The preamble should establish SciPL as **the spiritual successor to GPLv3 and Affero AGPLv3**. Topics to cover, in roughly this order:

1. **Lineage.** SciPL stands in the GPL/AGPL tradition. GPLv3 (2007) extended copyleft to address the threats of its time — Tivoization, software patents, DRM. AGPLv3 (2007) added a network-deployment clause to address the early SaaS loophole. SciPL extends that work to address the gaps AGPLv3 left open: unmodified deployments and stack-disclosure scope.

2. **Why a successor was needed.** Cite the AGPL drafting history honestly: the FSF originally floated a network clause as part of GPLv3 §7(b)(4) in 2006, removed it, and shipped a separate AGPLv3 instead. In the 19 years since, no further GPL-family license has closed the remaining gaps. SciPL fills that vacuum.

3. **What SciPL does that AGPLv3 doesn't.** Triggers on deployment, not modification. Reaches the operator-authored service stack, not just the licensed Program. With explicit carve-outs for OSes, runtimes, generic third-party infrastructure, and proprietary cloud-provider services so that compliance is achievable.

4. **User-rights framing.** Users of a service have the right to inspect what they are running. The clause is an empowerment of users, not just an obligation on operators.

5. **Honest disclosure.** SciPL is **source-available**, not "open source" in the OSI sense. The OSI position on SSPL applies to SciPL. SciPL is **not GPL-compatible** because its broader §13 scope is a "further restriction" that GPLv3 §10 does not permit.

6. **Informal commercial side.** Commercial / non-public-license arrangements are handled informally by the licensor on a case-by-case basis (the Marsyas model). The SciPL license itself contains no commercial provisions.

7. **Why scientific software in particular.** SciPL exists because the host-and-hide pattern is especially destructive to scientific reproducibility. A scientific tool whose deployed pipeline cannot be inspected is a scientific tool that produces non-reproducible results. SciPL is named for that domain even though it is not technically restricted to it.

## §0 Definitions

- **The Licensor**: the copyright holder of the Program.
- **Program**: software released under SciPL.
- **You**, **Licensee**: the recipient.
- **Convey**: identical to GPLv3's "convey."
- **Modify**: identical to GPLv3's.
- **Corresponding Source**: identical to GPLv3's, including build scripts and installation information.
- **Service**: a deployment of the Program (modified or unmodified) such that any third party can interact with it over a computer network.
- **Operator**: the party that controls a Service.
- **Operator Source Code**: defined in §5 — the source code the Operator must release. Scope depends on chosen network-clause path (see `QUESTIONS.md` Q1).

Source: GPLv3 §0–§1, AGPLv3 §0; novel terms for §5.

## §1 Permission grant

You may use, modify, redistribute, convey, and deploy the Program for any purpose, subject to §§ 2–7.

Source: AGPLv3 §2 simplified — no fields-of-endeavor restriction.

## §2 Conveyance and copyleft

Any Conveyance of the Program (modified or unmodified) must:

- Carry this Licence in full.
- Make Corresponding Source available to recipients.
- Preserve copyright and licence notices.
- Not impose further restrictions.

Modified versions, when conveyed, must be conveyed under this Licence.

Source: GPLv3 §§ 4–6 adapted.

## §3 Network reciprocity (the anti-host-and-hide clause)

If you operate a Service that uses the Program, you must:

(a) Make the Operator Source Code available to all users of the Service, at no charge, via a publicly accessible network server, under this Licence.

(b) Provide notice within the Service of how to obtain the Operator Source Code.

(c) Continue to make the Operator Source Code available for a reasonable period after the Service is shut down.

**Operator Source Code** means [scope depends on chosen path; see below]:

- **Path 2 (RPL-narrow)**: the source code for the Program, your modifications to the Program, and any code you have authored that directly extends or wraps the Program.
- **Path 4 (SSPL-with-carve-outs, recommended)**: the source code for the Program, your modifications, and any code you have authored, configured, or operate that constitutes the **distinctive functionality** of the Service, sufficient that a third party could run an instance of the Service from the released source code. Excluded: operating systems, programming language runtimes and standard libraries, general-purpose third-party software used unmodified under another license, and proprietary services provided by third parties not under your control.

This obligation reflects the principle that users of a service have the right to inspect what they are running.

You are exempt from this section if:

- You have obtained an alternative arrangement from the Licensor (the Licensor may grant such arrangements informally; see project README for contact), **or**
- The Service is deployed only for use by your own organization and is not made available to third parties.

Source: AGPLv3 §13 + SSPL §13 + RPL-1.5 deployment trigger; user-rights framing borrowed from CAL-1.0.

**[OPEN: which path. See `QUESTIONS.md` Q1 and `NETWORK-RECIPROCITY.md` §9.]**

## §4 Informal commercial / alternative arrangements (notice only)

This Licence does not provide for paid arrangements directly. The Licensor may, at their sole discretion, grant individual licensees an alternative license that modifies or waives obligations in this Licence (notably §3). Such alternative licenses are not part of this Licence and do not affect the rights of any other licensee.

To request an alternative arrangement, contact the Licensor.

Source: novel; documents the Marsyas-style operating model.

## §5 Patent grant

Each contributor grants you a non-exclusive, worldwide, royalty-free patent licence under contributor's essential patent claims to use, modify, and convey the Program.

If you bring patent litigation against any party alleging that the Program or a contribution to it infringes your patents, your patent licence is terminated.

Source: GPLv3 §11 adapted.

## §6 Trademark

This Licence does not grant any rights in the Licensor's trademarks, trade names, or service marks.

Source: GPLv3 §7(d), Apache-2.0 §6.

## §7 Termination

Your rights under this Licence terminate automatically if you violate it. If you cease violation within 30 days of notice, your rights are reinstated. Persistent or repeat violation results in permanent termination.

Source: GPLv3 §8.

## §8 Warranty disclaimer and limitation of liability

THE PROGRAM IS PROVIDED "AS IS"... [GPLv3 §§ 15–17 verbatim or close paraphrase]

Source: GPLv3 §§ 15–17.

## §9 Compatibility statement

This Licence is not compatible with the GNU GPL, GNU AGPL, or any licence requiring the Program to be conveyed under terms inconsistent with §3.

You may not combine the Program with code under such licences in a manner that creates a single derivative work.

Source: novel; honest disclosure.

## §10 Future versions

The Licensor may publish revised or new versions of this Licence. If the Program specifies "SciPL-1.0 or any later version," you may apply the terms of any later version published by [designated steward].

If no version is specified, you may apply this version (1.0) only.

Source: GPLv3 §14 adapted.

**[OPEN: steward identity and "or any later version" mechanic. See `QUESTIONS.md` Q9.]**

## §11 Severability

If any provision of this Licence is held unenforceable, the remaining provisions remain in effect.

Source: standard.

---

## Appendix A — How to apply this Licence to your project

Standard "include this notice in every file" template. GPLv3 has good boilerplate to adapt:

```
[file description]
Copyright (C) [year] [author]

This file is part of [project], which is licensed under the Science
Public Licence (SPDX: SciPL-1.0). For terms, see LICENSE in the
project root or https://[canonical-url].

For arrangements outside the public Licence (e.g. closed-source use,
or hosted-service deployment without source release), contact the
Licensor.

SPDX-License-Identifier: SciPL-1.0
```

## Appendix B — Notes for adopters

Brief checklist of what a SciPL'd project should ship: LICENSE, CONTRIBUTING.md (with DCO or optional CLA), LICENSING-FAQ.md, REUSE compliance, and a "contact for non-public arrangements" pointer in the README.

## Appendix C — Conceptual debt

A short, honest acknowledgement of which prior licenses SciPL borrows from and how.

---

## Drafting order

When the network-clause path (Q1) is settled:

1. Start from AGPLv3 verbatim. Most of SciPL is just AGPLv3.
2. Add Definitions (§0) — extend AGPLv3's with `Service`, `Operator`, `Operator Source Code`.
3. Replace AGPLv3 §13 with SciPL §3 (the chosen scope from `NETWORK-RECIPROCITY.md` §9).
4. Add §4 (notice of informal alternative arrangements).
5. Add §9 (compatibility statement — honest "not compatible with GPL/AGPL").
6. Update §10 (future versions) to SciPL stewardship.
7. Preamble — write last.
8. Send to lawyer for review.

Total drafting work after the simplification: maybe 10-20 hours of writing + 1-3 lawyer-review iterations. Not the multi-month effort the original design implied.
