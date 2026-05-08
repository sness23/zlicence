# SciPL — Honest Hostile Critique

This document gives the strongest version of the case **against** SciPL as the author has described it. It's here so that the design phase confronts the hardest objections rather than discovering them in public after release.

> **Update note**: After settling on the Marsyas-style informal commercial side, several of the original critiques no longer apply (specifically anything about mandatory paid commercial use, contributor enthusiasm under CLAs, and dual-licensing economics). Those sections have been retained but marked **[NO LONGER APPLIES]** to preserve the record. The critiques about the network clause itself and about non-OSI status remain in force.

The author's stated motivation — preventing host-and-hide of scientific software, in a world where AGPL has demonstrably failed to do so — is real and legitimate. None of what follows disputes that. The critique is specifically of the *license design choices* SciPL is making to address it.

## 1. SciPL is not "open source." Calling it one anyway is harmful.

(Still applies — but now for *one* reason rather than two.)

The OSI has a 25-year-old definition. OSD #6 forbids discrimination against fields of endeavor. SSPL was rejected because §13 is read as discriminating against the field of operating SaaS services. SciPL inherits that rejection if it adopts an SSPL-style network clause.

This is not a technicality. Every time a license claims "open source" while violating OSD, it does two things:

- It dilutes a hard-won shared vocabulary that the FOSS community uses to know what they're getting.
- It makes adoption harder for the *next* genuinely open license, because legal review departments now distrust the term.

If the SciPL docs use "open source" to describe SciPL — even casually, even with caveats — they will be (correctly) criticized. The label SciPL deserves is **source-available**.

(With the simplified design, the *original* OSD #5 violation — discrimination against companies via mandatory commercial fees — is gone. Only the network-clause violation remains. This makes SciPL a more philosophically coherent license: it has one OSD violation, for one principled reason.)

## 2. SciPL is not GPLv3-derived. Saying so misrepresents it.

The author's intent says "based on GPLv3 or even a later version." But GPLv3 §7 + §10 explicitly forbid the additional restrictions SciPL adds (commercial discrimination, stack-disclosure obligations). Therefore:

- An SciPL'd codebase **cannot** lawfully include GPLv3 code.
- A GPLv3 codebase **cannot** lawfully include SciPL'd code.
- "SciPL or any later version of the GPL" is meaningless: the GPL family disowns SciPL.

What the author can honestly say: "SciPL is a separate license that adopts GPLv3's *boilerplate* and *vocabulary* (Corresponding Source, conveyance, etc.). It is not part of the GPL family."

## 3. The stack-disclosure clause has the SSPL problem.

MongoDB tried this in 2018–2019. The OSI rejected SSPL. Red Hat and Debian refuse to ship SSPL software. Bruce Perens called it "encumbering entirely separate programs which are simply used together with the licensed program."

The author's framing — "scientific transparency" rather than "MongoDB needs protection from AWS" — is more sympathetic, but legally and technically the clause does the same thing. Expect:

- OSI rejection if submitted.
- Major Linux distributions declining to package SciPL'd software.
- Corporate legal departments treating SciPL'd dependencies the way they treat AGPL — as radioactive — and routing around them.
- Compliance ambiguity in real cloud deployments. Does AWS's Lambda runtime count as "hosting software" the operator has to release? AWS doesn't release it. Now what?

The author should be willing to say: "yes, I accept these costs, because the alternative is host-and-hide." But the costs need to be priced in.

## 4. "Free for academia, paid for commercial" is harder than it sounds. **[NO LONGER APPLIES]**

The original SciPL design had this. The simplified SciPL doesn't — there's no academic exemption, because the public license treats everyone the same. The whole edge-case minefield (pharma interns, B-corps, hospital systems) is irrelevant.

Section retained as a record; the underlying critique has been addressed by changing the design.

## 5. Dual-licensing depends on a CLA. CLAs reduce contributor enthusiasm. **[NO LONGER APPLIES]**

The simplified SciPL doesn't depend on a CLA. The Marsyas-style informal commercial arrangement only requires the author to grant licenses over code they own. Outside contributors can use DCO. If a commercial inquiry comes in and the contributor mix makes a full project license impossible, the author declines or renegotiates.

Section retained as a record. CLAs may still be useful but are no longer mandatory.

## 6. The economics of dual-licensing only work above a certain scale. **[NO LONGER APPLIES]**

The simplified SciPL doesn't have an economic model that depends on commercial license revenue. The license is what it is regardless of whether anyone ever pays for an off-the-books arrangement. No license-management overhead, no sales channel, no enforcement framework needed.

Section retained as a record.

## 7. Enforcement is the unspoken problem.

(Still applies, in a much narrower form.)

The simplified SciPL has nothing to enforce *against unpaid users* — there are no unpaid users; everyone is on the public license. What remains to enforce is **§5 violations**: a SaaS operator using SciPL'd software without releasing the stack.

This is a smaller surface but still real. Realistic enforcement scenarios:

- A startup hosts a SciPL'd tool without releasing source. The author discovers it. The author can:
  1. Send a polite "please comply or contact me about an arrangement" email. Often this works.
  2. Escalate to a legal letter (lawyer fees: $$).
  3. Sue (legal fees: $$$).

- A large corp does the same. They have lawyers. They'll outlast you.

- A foreign-jurisdiction entity does the same. International litigation.

The *Artifex v. Hancom* precedent confirms that public licenses are enforceable as contract. But practical enforcement still depends on the licensor having resources, and the violator having something to lose. Most SciPL'd projects won't see meaningful enforcement against bad actors. The license is doing 90% of its work just by *existing* — well-intentioned actors comply with the public terms; bad actors will need to be left alone.

## 8. The "release the whole stack" obligation is technically incoherent in cloud-native deployments.

Modern services are composed of:

- Application code (the operator's).
- Container images (the operator's, plus dependencies).
- Orchestrator (Kubernetes, Nomad — third-party).
- Service mesh, sidecars (third-party).
- Cloud provider services (proprietary, not the operator's).
- Managed databases, caches, queues (proprietary, third-party).
- Build / CI / CD tooling (mixed).
- Observability (mixed).

If SciPL §13 says "the whole stack," does it require the operator to:

- Force AWS to release Lambda? (They can't.)
- Force Snowflake to release their query planner? (They can't.)
- Re-architect away from proprietary cloud services entirely? (Massive undertaking.)
- Release every Helm chart and Terraform file? (Probably yes, and the operator will hate it.)

SSPL §13 simply hand-waves this. SciPL needs to confront it. Either:

- Accept the absurdity (SciPL'd software cannot be deployed on AWS without violating SciPL — which is the author's intent if scientific transparency is the goal),
- Carve out third-party proprietary services explicitly (and accept that the carve-out becomes the loophole), or
- Define "release" narrowly enough that "we can show you exactly what we deployed" is sufficient (release the Helm charts and Terraform; don't try to release Kubernetes itself).

This is the hardest drafting problem and there is no clean answer.

## 9. Academic adoption may be lower than the author expects.

Universities increasingly have institutional policies that *require* faculty to release software under OSI-approved licenses, both because of grant requirements (NIH, NSF, EU Horizon, NSERC) and because of internal open-science mandates.

If SciPL is not OSI-approved, an academic adopter may discover their *own* institution will not allow them to release under SciPL — or, more commonly, will allow it but make it the worst-effort option compared to MIT/Apache. Tech-transfer offices in particular will sometimes object.

The author should research the specific institutional policies of the target academic communities (compbio, MIR, computational chemistry, etc.) before assuming SciPL adoption is friction-free.

## 10. Time spent on license drafting is time not spent on the software.

The author is one person. Drafting a credible license to v1.0 takes:

- Weeks of research (already partly done).
- Weeks of design and drafting.
- 30–90 days of iteration with at least one experienced licensing lawyer.
- 30+ days of community feedback if announced publicly.
- Ongoing stewardship for as long as SciPL exists.

That is months of work that is *not* writing scientific software. The honest counterfactual question: would the author rather (a) ship the scientific software under AGPL and accept that some host-and-hide will happen, or (b) delay the scientific software and ship a license that prevents most host-and-hide?

If the answer is (b), proceed. If the answer is (a), use AGPL and write a strongly worded README that asks people not to host-and-hide. Both are defensible.

## 11. The simplest design might be the right one.

(Updated for the simplified SciPL.)

The simplest path to "what the author wants" is now genuinely small:

- **AGPL** off the shelf, plus a README clause saying "if you can't comply with §13, contact me."
- Done. Today.

This loses the strengthened network-reciprocity clause that closes AGPL §13's two known holes. But for many scientific software use cases, AGPL is doing 80% of the work the author wants. The remaining 20% — closing the unmodified-deployment loophole and reaching the surrounding stack — is the entire reason to draft a custom license.

The author should consciously decide whether that 20% is worth months of drafting. The honest answer might be "yes, that's the whole point — AGPL has demonstrably failed at the host-and-hide problem." But the question deserves to be asked.

## 12. Summary — the trades the author is making

The simplified SciPL has a smaller trade-off picture than the original:

| What SciPL gains | What SciPL loses |
|----------------|----------------|
| Closes host-and-hide more thoroughly than AGPL (depending on chosen scope) | OSI approval (still — because of the network clause) |
| Distinguishable identity ("the science license") | Default inclusion in Debian/Fedora |
| Stronger reciprocity than AGPL | GPL/AGPL ecosystem combination |
| Marsyas-style flexibility for commercial cases | Months of drafting work vs. just adopting AGPL |
|  | Some institutional/grant-mandate adoption |

Compare to the *original* SciPL design, the simplified version trades away:

- The funding model via mandatory commercial fees (not a real funding model for a single-author project anyway).
- The free-for-academia framing (replaced by free-for-everyone-who-can-comply, which is more philosophically consistent).
- The dual-licensing infrastructure overhead (CLA, commercial license document, sales process).

…and keeps:

- The anti-host-and-hide motivation.
- The network reciprocity protection.
- The non-OSI status (because of the network clause, not because of commercial discrimination).

This is a much cleaner license design. It still requires the author to choose between AGPL-today and a months-of-drafting custom license. But the choice is now a clean fork, not a tangled multi-decision.

## What this document is not saying

- Not saying SciPL shouldn't exist. The author's motivation is real.
- Not saying the design is incompetent. PolyForm + SSPL + GPLv3 is a sensible composition.
- Not saying scientific software shouldn't push back on host-and-hide. It absolutely should.

It *is* saying: every choice has a cost. The author should make the choice with eyes open, and the docs should describe the costs to every potential adopter.
