# SciPL Design Decisions

This document captures the design decisions for the Science Public Licence, as understood from the author's stated intent and shaped by the research in `RESEARCH.md` and `PRECEDENTS.md`. Items marked **[OPEN]** require an answer from the author before drafting can proceed.

## 1. Identity

| Decision | Value | Rationale |
|----------|-------|-----------|
| Full name | **Science Public Licence** | Available — no existing license uses this name. UK spelling "Licence" matches the author's preference. |
| Short form | **SciPL** | Heavily overloaded; expect disambiguation. |
| SPDX short identifier | `SciPL-1.0` (recommended) | `SPL-1.0` is taken by Sun Public License. |
| Versioning | **Major.minor**, e.g., `SciPL-1.0` | Matches GPL/AGPL/SSPL conventions. |
| "Or any later version" mechanic **[OPEN]** | yes/no | Inherits FSF-style stewardship pattern. Requires committing to a steward (the author, a research group, or a foundation). |

## 2. Category and honest framing

SciPL is a **source-available** software license with an **informal Marsyas-style commercial side**. It is **not** OSI-approved, **not** FSF-free, and **not** GPL-compatible.

The reason for non-OSI status is *one* feature: the network reciprocity clause (the SSPL §13-style stack disclosure). The original SciPL draft also had a mandatory paid commercial provision, which would have been a separate OSD violation; that has been dropped (see `RATIONALE.md`). SciPL's only OSD violation now is the network clause.

The license itself, the README, and any project adopting SciPL must say this in unambiguous terms in the first paragraph, and must not use the phrase "open source" to describe SciPL.

This is a deliberate trade-off. The author judges the value of preventing host-and-hide of scientific software to outweigh the cost of OSI exclusion. Future maintainers may revisit this judgment.

## 3. Permission grant — who gets what

SciPL is **free for everyone** under the public license: students, researchers, universities, hobbyists, governments, non-profits, and for-profit companies — all on the same terms. There is no academic exemption built into the license, because the license itself is not exclusionary; it just imposes copyleft and network reciprocity on whoever uses it.

This was originally going to be more complicated (with a "free for academia, paid for commercial" split). The author dropped that for the reasons in `RATIONALE.md`: the network clause does the actual work, and the academic/commercial line is hard to draw cleanly. Companies that can't comply with the network clause have an off-ramp via §4 below.

### 3.1 Activities permitted under the public license
- Use, modification, and redistribution by anyone, for any purpose, in any setting.
- Internal use, including by for-profit organizations.
- Hosted-service deployment, **subject to the network reciprocity clause** (§5).

### 3.2 The only obligations
- Conveyance / distribution requires conveying under SciPL, with Corresponding Source available (§6).
- Network deployment requires releasing the operator's source for the service stack (§5).

That's it. Nothing else is conditional.

### 3.3 Edge cases — mostly moot now
Because the license treats everyone the same, the elaborate "is a pharma intern at Genentech a covered academic" edge cases that PolyForm Noncommercial has to handle don't apply to SciPL. Anyone can use SciPL. The only real question is: can they comply with §5? If yes, free. If no, see §4.

## 4. The informal commercial side (the Marsyas model)

SciPL's public license is the only license document. There is no separate commercial license document, no published price list, and no obligation in SciPL itself to pay anyone anything.

If a company can't comply with the public license — most commonly because §5 (network reciprocity) is incompatible with their architecture, or because they want to ship SciPL'd code in a closed product — they have two options:

1. **Don't use SciPL software.** A perfectly fine outcome.
2. **Contact the author and negotiate.** The author is free to grant a custom license, charge for it, decline to grant it, or give it away. There are no published terms; arrangements are informal and case-by-case.

This is the Marsyas pattern. It works for solo academic projects because the volume of inquiries is low, the author retains full discretion, and the public license already covers ~95% of users without any negotiation.

What this means for the SciPL document itself:

- SciPL contains no clause requiring payment.
- SciPL contains no clause defining "commercial use."
- SciPL does not need a CLA strictly for dual-licensing purposes (any commercial license the author grants is granted only over code the author owns; if outside contributors retain copyright, the author can still grant their own portion). However, the author should still consider an Apache ICLA-style CLA to keep options open if they later want to grant a license that covers the whole project.

### 4.1 Practical ergonomics
The README of a SciPL'd project should say something like:

```
This project is licensed under SciPL (source-available, copyleft, with network
reciprocity). For most users — academic, hobbyist, or commercial — the public
license is all you need. If you want to use this project in a way the public
license does not permit (closed-source distribution, hosted-service deployment
without source release, etc.), email [author] and we'll discuss.
```

That's the entire commercial mechanism. No more is needed.

## 5. Network reciprocity (the "anti-host-and-hide" clause)

This is SciPL's distinguishing feature.

### 5.1 Trigger
Use of SciPL software, modified or unmodified, to provide a service to third parties over a computer network triggers §5.

This trigger is broader than AGPL §13 (which requires modification) — closer to RPL's deployment trigger and SSPL's service trigger.

### 5.2 Scope **[OPEN — this is the most important open question]**

Three options, in order of strength:

**Option A — RPL-style (narrow, OSI-approvable):**
The operator must release Corresponding Source for the SciPL'd Program *and any code the operator has authored or modified that links to or extends the Program.*

- Pro: OSI-approvable in principle (RPL-1.5 is approved).
- Pro: Tractable to comply with.
- Con: Doesn't reach the surrounding stack. Host-and-hide still possible: write all your business logic *not* directly linked to the SciPL'd Program.

**Option B — SSPL-style (broad, the author's stated intent):**
The operator must release the **Service Source Code** for the entire service: management software, user interfaces, APIs, automation, monitoring, backup, storage, and hosting software, sufficient that any user could run an instance of the service from the released source.

- Pro: Genuinely closes host-and-hide.
- Pro: Matches the author's stated values.
- Con: SciPL is automatically not-open-source under OSI (already true regardless), GPL-incompatible (already true regardless), and inherits SSPL's reputational baggage.
- Con: Drafting precision is hard — see `CRITIQUE.md` on edge cases.

**Option C — Hybrid:**
Like B, but with explicit carve-outs for "infrastructure software unrelated to the service's distinctive function": OSes, language runtimes, generic databases, generic web servers, and proprietary cloud-provider services that are not under the operator's control. The operator must release everything *they author or operate* that constitutes the distinctive functionality of the service.

- Pro: Honest about what's actually being asked for.
- Pro: More compliable than pure SSPL.
- Con: More drafting work. The "distinctive function" line is judgment-laden.

**Recommendation given the author's stated values**: Option B with sharper drafting than SSPL, plus a clear list of carve-outs that addresses the kernel-included-in-the-stack absurdity. This is essentially Option C as a clarified version of B.

### 5.3 Form of release
- Public, royalty-free, under SciPL itself.
- Must be available at no charge to all users of the service for the duration of the service plus a reasonable post-shutdown period.
- Must be downloadable from a publicly accessible network server.

### 5.4 Internal-use exemption
Any operator that has obtained an informal commercial license from the author under §4 is exempt from §5 to the extent the informal license specifies.

By default, **internal-only deployments** (the service is reachable only by the operating organization's own members, not by third parties) do not trigger §5. The clause activates when third parties interact with the service over a network. This means a university running a SciPL'd tool internally on its own cluster does *not* have to publish its cluster orchestration; a university running a SciPL'd tool as a public service over the internet *does*.

This exemption applies equally to academic and commercial operators — the trigger is "service to third parties," not "operator type."

## 6. Strong copyleft on distribution

Inherits GPLv3-style copyleft on conveyance:
- Distributing SciPL software (modified or not) requires distributing under SciPL.
- "Corresponding Source" must accompany or be available with the distribution.
- Anti-tivoization (installation information) — **[OPEN]** include or not?
- Patent grant — **[OPEN]** GPLv3-style explicit patent grant included? Strongly recommended — yes.

## 7. Compatibility

### 7.1 With itself
SciPL-1.0 software combines with SciPL-1.0 software trivially.

### 7.2 With other licenses
- **Compatible**: licenses that impose no restrictions beyond SciPL's (essentially: SciPL itself, public domain, CC0, BSD-0). SciPL is the more restrictive license in any combination, so the combined work is SciPL.
- **Incompatible**: GPL, AGPL, MPL, EPL, Apache 2.0 (in copyleft contexts), and most other reciprocal or permissive licenses with restrictions GPLv3 §7 / SciPL's analog do not allow.

This is the practical price of stack-disclosure obligations. The author should be willing to accept that SciPL-licensed projects cannot reuse most of the FOSS ecosystem in the linkage / combination sense (use as separate deployed processes is fine; combination into a single derivative work is not).

### 7.3 Workaround for SciPL projects that need GPL libraries
A practical pattern: SciPL'd code communicates with GPL-licensed dependencies over IPC / network / process boundaries, not via in-process linkage. This keeps them as separate works and avoids combination. Document the pattern in the SciPL FAQ.

## 8. Contributor License Agreement

**SciPL projects probably want a CLA, but it's not strictly required** in the simplified design. The dual-licensing arrangement is informal: the author grants commercial licenses ad hoc over code they own. Outside contributors who retain copyright in their own contributions can still contribute under SciPL via DCO; the author just won't be able to grant a commercial license that covers those specific contributions.

In practice, for a small single-author scientific project, this is fine. If a commercial inquiry comes in, the author either:

1. Grants a license over the parts they own (most contributions, in most projects).
2. Gets sign-off from the relevant outside contributors for that specific deal.
3. Declines, if the contributor mix makes it impossible.

This is exactly how Marsyas operates.

If the project grows and outside contributions become a significant portion of the codebase, *then* migrate to an Apache ICLA-style CLA. Until then, DCO + SciPL is enough.

### 8.1 If a CLA is adopted
Use **Apache ICLA-style**: contributor retains copyright, grants the project entity a perpetual, irrevocable, sublicensable license. Don't use copyright assignment — it's a much higher social ask for not-much-extra benefit.

### 8.2 CLA tooling
- CLA Assistant (<https://cla-assistant.io/>): GitHub bot for CLA workflow.
- EasyCLA (Linux Foundation): heavier but more featured.

### 8.3 DCO is fine for the unsimplified case
For most SciPL'd projects, DCO sign-offs (`Signed-off-by:` in commits) are sufficient. <https://developercertificate.org/> for the standard text.

## 9. Termination

GPLv3-style termination on violation, with the GPLv3 §8 cure provisions:
- Automatic termination on violation.
- First-time violators have 30 days to cure after notice.
- Reinstatement on cure unless the licensor expressly refuses.

## 10. Warranties and liability

GPLv3-style: explicit disclaimer of all warranties, limitation of liability to the maximum extent permitted by law, with consumer-protection-jurisdiction carve-outs.

## 11. Governing law **[OPEN]**

Most copyleft licenses don't specify governing law (they rely on copyright law's territorial application). PolyForm and Prosperity also don't.

If SciPL specifies, recommend Canadian law (the author's jurisdiction, based on context) with disputes in the licensor's home province. If SciPL leaves it unspecified, accept that enforcement is jurisdiction-by-jurisdiction.

**Recommendation**: leave unspecified for v1.0; revisit if first commercial-license dispute reveals a gap.

## 12. Sunset clause **[OPEN]**

Optional: SciPL versions could automatically convert to a permissive license (Apache-2.0, MIT) after N years.

- Pro: long-term openness signal; "Fair Source" branding becomes available.
- Pro: limits the harm of any drafting bug (it self-cures by sunset).
- Con: weakens the network-reciprocity protection for old versions; commercial users would just wait.
- Con: misaligned with "I want this to *always* be open" if that's the author's sentiment.

**Recommendation**: include a long sunset (10–15 years) so that ancient versions become permissive but current development stays SciPL. Models this on the academic norm that papers eventually enter common knowledge.

## 13. Foundation / steward **[OPEN]**

If SciPL adopts "or any later version," there must be a designated steward whose later versions licensees may opt into. Options:

- The author personally (simple, brittle if the author becomes unavailable).
- A small foundation, modeled on the KDE Free Qt Foundation.
- An existing FOSS foundation that takes on SciPL stewardship.

**Recommendation**: for v1.0, designate the author personally. Revisit when SciPL has community traction and a steward foundation becomes worth standing up.

## 14. Documentation that ships with SciPL

Every SciPL'd project should have:

- `LICENSE` — the SciPL text.
- `CONTRIBUTING.md` — including CLA or DCO instructions (see §8).
- `LICENSING-FAQ.md` — common questions ("does the network clause apply to my deployment?", "what does §5 actually require me to release?", "what if I can't comply?").
- A clear "contact for non-public-license arrangements" pointer in the README.
- REUSE-compliant license metadata.

There is **no** `LICENSE-COMMERCIAL.md` shipped — commercial arrangements are handled informally by the author, case by case (the Marsyas model).

A canonical `SciPL-PROJECT-TEMPLATE/` directory with all of the above should ship alongside the license itself.

## 15. Drafting plan (simplified)

With mandatory paid commercial dropped, drafting is much smaller. The remaining work:

1. **Decide network clause scope**: RPL-narrow (Option N2 in `NETWORK-RECIPROCITY.md` §9) vs. SSPL-broad-with-carve-outs (Option N4) vs. just-use-AGPL (Option N1). The biggest live decision.
2. **Write SciPL-1.0-DRAFT.md** based on AGPLv3 boilerplate + chosen network clause.
3. **Get one lawyer review**. SFLC pro-bono, Heather Meeker, or Kyle Mitchell.
4. **Revise to SciPL-1.0-RC1.md**.
5. **Submit to SPDX for identifier registration**.
6. **Adopt SciPL on the author's first reference project**.

Time estimate: 1–2 months. The simplification (no PolyForm-style noncommercial section, no commercial license document, no CLA infrastructure) cuts the work meaningfully.

If the answer to step 1 is "just use AGPL" — it ships today, with zero drafting work. That's a legitimate landing place.
