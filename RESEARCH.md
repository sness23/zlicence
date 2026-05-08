# Research Report — License Landscape for SciPL

This is the comprehensive research input for SciPL design. It covers existing copyleft and network licenses, discriminatory licenses, dual-licensing in practice, legal/enforceability concerns, naming, and an honest critique. Citations and primary sources are linked throughout.

> **Bottom line up front:** Several of SciPL's design goals are mutually exclusive with being an "open source" license under the OSI Open Source Definition or a "free software" license under the FSF Free Software Definition. That is not a fatal flaw — it is a deliberate design choice — but it must be surfaced honestly in the SciPL docs. The license should be marketed as a **source-available, dual-licensed** license, not as "open source."

---

## A. Existing copyleft & network licenses

### GPLv3
- Authoritative text: <https://www.gnu.org/licenses/gpl-3.0.html>
- Core mechanic: copyleft — anyone who *conveys* (distributes) a covered work, modified or not, must do so under the same license, with Corresponding Source available.
- "Convey" trigger: distribution. Internal use and SaaS use do **not** trigger source-disclosure obligations under plain GPLv3 — this is the famous "ASP loophole" that AGPL was designed to close.
- Derivative work: GPLv3 talks about "modified version[s]" and "based on" the Program; the FSF's interpretation is that linking a work into a GPL'd library produces a combined work that must be GPL'd. The legal status of dynamic linking is contested but the FSF treats it as creating a derivative work.
- "Or any later version" mechanic: when an author releases code under "GPLv3 *or any later version*", licensees may at their option apply the terms of any later GPL the FSF later publishes. Delegates ongoing license stewardship to the FSF.
- **Section 7 ("Additional Terms")** — load-bearing for SciPL design: 7(a) warranty disclaimers; 7(b) preserve legal notices; 7(c) misrepresentation of origin; 7(d) limit use of licensor's name; 7(e) decline trademark rights; 7(f) indemnification of licensor by downstream. **Anything beyond 7(a)–(f) is a "further restriction" forbidden by Section 10.** This is the central legal obstacle to bolting "no commercial use without payment" or "release the whole stack" onto GPLv3 and still calling the result GPL-compatible.
  - Sources: <https://copyleft.org/guide/comprehensive-gpl-guidech10.html>, <https://gplv3.fsf.org/additional-terms-dd2.html/>

### AGPLv3
- Authoritative text: <https://www.gnu.org/licenses/agpl-3.0.html>
- Section 13 verbatim:
  > "Notwithstanding any other provision of this License, if you modify the Program, your modified version must prominently offer all users interacting with it remotely through a computer network (if your version supports such interaction) an opportunity to receive the Corresponding Source of your version by providing access to the Corresponding Source from a network server at no charge, through some standard or customary means of facilitating copying of software."
- **Trigger gaps**: only fires if (1) you *modify* the Program AND (2) the modified version supports remote network interaction. Running an *unmodified* AGPL program as a service does **not** trigger §13.
- **Scope**: obligation to release Corresponding Source for *the AGPL'd work itself*, not the surrounding stack.
- **GPL compatibility**: §13 explicitly allows combination with GPLv3-licensed code.
- Critique: Kyle Mitchell, "Reading AGPL", <https://writing.kemitchell.com/2021/01/24/Reading-AGPL>. Minority "AGPL is nonfree" view: <https://sneak.berlin/20250720/the-agpl-is-nonfree/>.

### LGPL — useful contrast
- Authoritative text: <https://www.gnu.org/licenses/lgpl-3.0.html>
- A *weakened* GPL: proprietary programs can link against an LGPL'd library without becoming derivative for license-propagation purposes; you must still ship LGPL library source and permit user relinking.
- Shows the *opposite* design move from SciPL: weaker reach, not stronger.

### SSPL (MongoDB Server Side Public License)
- Authoritative text: <https://www.mongodb.com/legal/licensing/server-side-public-license>, <https://spdx.org/licenses/SSPL-1.0.html>
- §13 (paraphrased from the canonical text):
  > "If you make the functionality of the Program or a modified version available to third parties as a service, you must make the Service Source Code available via network download to everyone at no charge, under the terms of this License."
- "Service Source Code" is defined to include "management software, user interfaces, application program interfaces, automation software, monitoring software, backup software, storage software and hosting software, all such that a user could run an instance of the service using the Service Source Code you make available."
- **This is exactly what the user wants for SciPL.** It is also why SSPL was rejected as not-open-source.
- **OSI history**: MongoDB submitted SSPL v1 (Oct 2018) and SSPL v2 (Mar 2019); both withdrawn before approval. OSI's January 2021 statement: SSPL is not open source. Bruce Perens objected that §13 attempts to "encumber entirely separate programs which are simply used together with the licensed program," exceeding copyright's proper scope. Bradley Kuhn separately objected to MongoDB's lack of public drafting process. Red Hat and Debian refuse to ship SSPL software.
- **GPL incompatibility**: SSPL §13 is a "further restriction" not permitted by GPLv3 §7, so SSPL code cannot be combined with GPL/AGPL code.
- Sources: <https://en.wikipedia.org/wiki/Server_Side_Public_License>, <https://blog.opensource.org/the-sspl-is-not-an-open-source-license/>

### Commons Clause
- <https://commonsclause.com/>
- A short rider that bolts onto an underlying OSS license (e.g., Apache 2.0) and forbids "Sell"-ing the software (broadly defined).
- Drafted by Heather Meeker. Turns the underlying license into a non-OSS source-available license — applying it to Apache 2.0 effectively re-licenses under a *new* non-OSS license.
- Redis Labs added it in 2018, suffered backlash, and ultimately moved to other models.
- Critical reference: RedMonk "Tragedy of the Commons Clause", <https://redmonk.com/sogrady/2018/09/10/tragedy-of-the-commons-clause/>
- Kyle Mitchell distinguished it from SSPL: <https://writing.kemitchell.com/2019/06/13/SSPL-Not-Commons-Clause.html>

### Elastic License v2 (ELv2)
- <https://www.elastic.co/licensing/elastic-license>
- Three prohibitions: (1) no providing the software as a hosted/managed service, (2) no circumventing license-key functionality, (3) no removing license/copyright notices. Otherwise quite permissive.
- Source-available, not OSI-approved. Anti-AWS-resale framing.

### Business Source License 1.1 (BUSL / BSL)
- <https://mariadb.com/bsl11/>
- Source-available, with a **Change Date** (max 4 years post-publication) when each version automatically converts to a designated **Change License** (must be GPL-compatible — typically Apache 2.0 or MPL 2.0).
- Licensor specifies an "Additional Use Grant" describing permitted production use; canonical pattern is "any non-production use" or "any use except offering as a competitive service."
- SPDX: BUSL-1.1
- Adopters: MariaDB MaxScale (origin), CockroachDB, Sentry (later moved to FSL), HashiCorp (Aug 2023, triggering the OpenTofu fork of Terraform).
- Not OSI-approved (the time-delayed grant is forward-looking; the *current* license is non-open).

### Functional Source License (FSL) — Sentry
- <https://fsl.software/>
- Like BUSL but with a fixed 2-year transition to either Apache-2.0 or MIT (licensor's choice at publication time, not at conversion). Permits "any use that does not compete with the licensor."
- Sentry coined "Fair Source" for this category; co-promoted with Keygen, Liquibase.
- Rationale: short fuse + clear permissive endpoint = strong long-term openness signal while keeping near-term competitive protection.
- <https://blog.sentry.io/introducing-the-functional-source-license-freedom-without-free-riding/>

### PolyForm licenses
- <https://polyformproject.org/>
- A suite of plain-language source-available licenses drafted by a working group including Heather Meeker and Kyle Mitchell:
  - **PolyForm Strict** — read-only personal noncommercial.
  - **PolyForm Noncommercial** — any noncommercial purpose, with explicit qualifying organizations.
  - **PolyForm Small Business** — free for entities <100 people and <$1M revenue.
  - **PolyForm Free Trial** — 32-day evaluation.
  - **PolyForm Shield / Perimeter** — anti-competition.
  - **PolyForm Internal Use** — free for internal-only deployments.
- None OSI-approved (by design).
- **PolyForm Noncommercial 1.0.0 is the single best drafted reference for SciPL's "free for X" half.**

### Cryptographic Autonomy License (CAL-1.0)
- <https://opensource.org/license/cal-1-0>
- OSI-approved Feb 2020 after a contentious 12-month review. Bruce Perens resigned from OSI in protest (<https://lwn.net/Articles/810185/>).
- Strong copyleft + obligation to provide users with their own data and cryptographic keys/seeds.
- Useful precedent: shows OSI *can* approve novel network-aware copyleft if framed in user-rights terms, not commercial-restriction terms.

### Reciprocal Public License (RPL-1.5)
- <https://opensource.org/license/RPL-1.5> — OSI-approved.
- Closes the SaaS loophole differently from AGPL: source-disclosure is triggered by **deployment** itself (internal or external), not by "interaction over a network."
- **Scope**: requires the modifier to release *their own modifications and authored components*, not the entire surrounding stack.
- Worth studying as a precedent for SciPL: a strong-copyleft network license that survived OSI review by scoping the obligation to licensee-authored code.

---

## B. Discriminatory licenses (commercial vs noncommercial)

### OSD non-discrimination rules (the core obstacle)
- **OSD #5 — No Discrimination Against Persons or Groups**: "The license must not discriminate against any person or group of persons."
- **OSD #6 — No Discrimination Against Fields of Endeavor**: "The license must not restrict anyone from making use of the program in a specific field of endeavor. For example, it may not restrict the program from being used in a business, or from being used for genetic research."
- <https://opensource.org/osd>
- Pamela Chestek (OSI License Committee chair): *"any license that says 'non-commercial use only' [will] never [be] approved by the Open Source Initiative because that discriminates against commercial users."*

### FSF Free Software Definition (Freedom 0)
- <https://www.gnu.org/philosophy/free-sw.en.html>
- "The freedom to run the program as you wish, **for any purpose**."
- Explicitly: *"'Free software' does not mean 'noncommercial.' On the contrary, a free program must be available for commercial use, commercial development, and commercial distribution."*
- SciPL fails this too. **SciPL is therefore neither *open source* (OSI) nor *free software* (FSF).**

### JSON License — the "for Good, not Evil" cautionary tale
- Crockford, 2002. Caused two decades of corporate legal pain.
- IBM had to obtain a written exception ("I give permission to IBM, its customers, partners, and minions, to use JSLint for evil.") in 2011.
- Apache (2016) and Google's Android team (2010) removed JSON-licensed code rather than ship it.
- Even *seemingly benign* novel restrictions trigger massive legal-review costs at every downstream user. SciPL's "for-profit use requires payment" is far more substantive than the JSON Evil clause.
- Heather Meeker: <https://heathermeeker.com/2019/11/09/good-and-not-evil-the-advent-of-ethos-licensing/>

### Creative Commons NonCommercial (CC BY-NC, etc.)
- <https://creativecommons.org/licenses/by-nc/4.0/legalcode>
- Definition: "not primarily intended for or directed towards commercial advantage or monetary compensation."
- Not a "Free Cultural Works" license under CC's own classification. Not Open Definition–compliant.
- Canonical empirical study on what reusers actually mean by "noncommercial": *Defining Noncommercial* (CC, 2009), <https://mirrors.creativecommons.org/defining-noncommercial/Defining_Noncommercial_fullreport.pdf>. Findings: massive disagreement, especially around ad-supported personal sites, fundraisers, and small-business uses.
- CC discourages NC for software and has never published a software-targeted license.

### PolyForm Noncommercial 1.0.0 — best drafted reference
- <https://polyformproject.org/licenses/noncommercial/1.0.0/>
- Verbatim definitions:
  > "Any noncommercial purpose is a permitted purpose."
  > "Personal use for research, experiment, and testing for the benefit of public knowledge, personal study, private entertainment, hobby projects, amateur pursuits, or religious observance, without any anticipated commercial application, is use for a permitted purpose."
  > "Use by any charitable organization, educational institution, public research organization, public safety or health organization, environmental protection organization, or government institution is use for a permitted purpose regardless of the source of funding or obligations resulting from the funding."
- Notable design choices:
  - Charitable/educational/research orgs are exempted *regardless of funding source* — a pharma-funded university lab is OK.
  - Turns on *intent* ("without any anticipated commercial application") for individual personal use.
- A 2.0.0-pre.1 was published Nov 2025 by Kyle Mitchell: <https://writing.kemitchell.com/2025/11/04/PolyForm-Noncommercial-2.0.0-pre.1>

### Prosperity Public License 3.0.0 (Kyle Mitchell)
- <https://prosperitylicense.com/versions/3.0.0>
- Adapts CC-NC language to software. Free for noncommercial use; **30-day automatic free trial** for commercial use, after which a commercial license is expected. Honor system.
- Definition of "noncommercial" is lifted nearly verbatim from PolyForm Noncommercial.
- **Most relevant precedent for SciPL.** SciPL is essentially "Prosperity, but with stronger network-reciprocity, oriented toward science, and without the 30-day free trial."

### "Free for academia, paid for commercial" in scientific software
This pattern is endemic in scientific software but almost never expressed via an OSI-approved license. Examples:
- **Schrödinger / Maestro** (computational chemistry): proprietary with academic discount.
- **Gaussian** (computational chemistry): notoriously license-restrictive even for academics.
- **GROMACS**: LGPL since 2.1 (full GPL prior) — *contrast example* — fully free.
- **ChemAxon**, **OpenEye Scientific Software**: proprietary with explicit "Academic Licenses" pages.
- **MATLAB**, **Mathematica**: proprietary with academic pricing.
- The norm is *proprietary EULA + free or discounted academic version*, not a public license. SciPL would be unusual in encoding "free for academia" as a public-license term rather than a separate academic program.

### University tech-transfer norms
- Most US/Canadian research universities (Stanford OTL, MIT TLO, McGill OTT, U. Victoria ILO) operate as: software owned by the institution under faculty contracts; internal academic use free; external commercial use requires a TTO-negotiated license; open-source release requires TTO sign-off.
- The TTO model *is* the dual-licensing model, executed bilaterally.

---

## C. Dual-licensing in practice

### Marsyas (the user's reference example)
- Repos: <https://github.com/marsyas/marsyas> (canonical), <https://marsyas.cs.uvic.ca/>
- License of public source: **GPL 2.0** (per the GitHub README).
- **Affiliation correction**: Marsyas was started by **George Tzanetakis** during his PhD at **Princeton** (1998), with the canonical project home now at **University of Victoria** (`marsyas.cs.uvic.ca`). The user mentioned McGill — this appears to be a misattribution. Tzanetakis is at UVic. (McGill's CIRMMT centre is well known in MIR, which likely caused the confusion.)
- Dual license: secondary references describe Marsyas as GPL-licensed with "commercial licenses available that facilitate development of closed-source applications." Commercial inquiries appear to be routed to Tzanetakis directly. The current GitHub README does not advertise the commercial license, so the dual-license arrangement is informal / by-request only.
- **Takeaway**: Marsyas is a real-world academic GPL+commercial dual license, but not a polished, productized operation like MySQL or Qt. If you cite Marsyas as a precedent, know that the commercial side is essentially "email George."

### MySQL — canonical dual-license success story
- GPLv2 + commercial. MySQL AB → Sun → Oracle.
- **Mechanics**: contributors signed an agreement that originally *assigned copyright*, later granted broad license back to MySQL AB. Single-owner copyright structure makes dual-licensing legally clean.
- **Why it works commercially**: anyone *embedding* MySQL in proprietary software (e.g., OEM shipping with a closed product) cannot do so under GPL without GPL-ifying their product, so they pay. If you just *use* MySQL behind your web app, GPL is fine — no triggering distribution.
- <https://www.mysql.com/about/legal/licensing/oem/>

### Qt
- Trolltech's QPL+commercial → GPL+commercial (after KDE pressure, the famous KDE Free Qt Foundation negotiation) → LGPL+GPL+commercial under Nokia, then The Qt Company.
- The **KDE Free Qt Foundation** is a contractual obligation: if Qt's commercial steward stops developing the open version, Qt must convert to BSD. A community-trust mechanism worth studying.
- <https://kde.org/community/whatiskde/kdefreeqtfoundation/>

### MongoDB pre-SSPL
- AGPLv3 + commercial. Sole copyright holder via CLA. Commercial license existed largely because enterprise legal departments refuse to deploy AGPL software (mostly mythical viral concerns). The SSPL switch was driven by AWS DocumentDB and Azure Cosmos DB offering MongoDB-compatible managed services without contributing back.

### Ghostscript / Artifex
- AGPLv3 + commercial. Sole copyright owner. Sells closed-source distribution rights to OEMs (printer manufacturers, PDF software companies). Structurally identical to MySQL's model with a stronger open license.
- **Famous lawsuit**: *Artifex v. Hancom* (N.D. Cal. 2017) — confirmed that GPL/AGPL terms are enforceable as contract, not just as conditions on copyright. Important precedent for SciPL: yes, public licenses *are* contracts (in the US).
- <https://artifex.com/licensing>

### Sleepycat / Berkeley DB
- Sleepycat Public License 1996 (copyleft requiring redistribution of Berkeley DB source if redistributing software linking to it). Acquired by Oracle 2006. → AGPL 2013. → discontinued open source 2020.
- Probably the first commercially successful "copyleft + commercial-buyout" model.

### Why dual-licensing requires CLAs / copyright concentration
- A copyright license can only be granted by the copyright holder.
- If outside contributors retain copyright in their contributions and contribute under (e.g.) GPLv3, the project is jointly owned, and *no single party can grant a commercial license outside GPL*.
- Two solutions:
  1. **Copyright assignment** (FSF model, old MySQL model): cleanest legally, highest social friction.
  2. **Broad CLA** (Apache CLA, Google CLA, modern MySQL CLA): contributor retains copyright but grants the project entity a perpetual, irrevocable, sublicensable license broad enough to permit relicensing under any terms.

### DCO vs CLA tradeoffs
- **DCO (Developer Certificate of Origin)**: contributor signs off on git commits with `Signed-off-by:`, attesting they have the right to contribute under the project license. Used by Linux kernel, GitLab (since 2017), Chef.
- **DCO does NOT enable dual-licensing.** It grants the project no extra rights beyond the inbound license. So the project cannot relicense or sub-license commercially.
- **For SciPL**: if dual-licensing is core, the project **must** use a CLA, not a DCO.
- <https://writing.kemitchell.com/2021/07/02/DCO-Not-CLA>

### Common commercial-side pricing models
- **Per-seat** (developer tools): Qt, JetBrains.
- **Per-server / per-CPU** (databases, infra): MySQL Enterprise, Oracle.
- **Per-revenue / royalty**: rarer in dual-licensing.
- **Flat enterprise / site license**: high-touch sales (Ghostscript, MongoDB Enterprise).
- **OEM redistribution** (one-time fee + per-unit): MySQL, Berkeley DB.
- **Subscription with support bundled**: Red Hat, MongoDB Atlas.

For SciPL given the "free for academia" framing: (a) per-developer-seat for small commercial users, (b) per-server or revenue-tiered for SaaS, (c) custom enterprise.

---

## D. Legal / enforceability concerns

### "Pay for a commercial license" — a license term, or a non-grant?
The most important framing question for SciPL.

Two structurally different approaches:

1. **Conditional grant** (recommended): "Permission is granted for noncommercial use only. Commercial use is not licensed under this document." The license simply *does not authorize* commercial use; commercial users are unlicensed and infringing if they proceed. This is how PolyForm Noncommercial and Prosperity work. The "must pay" is *outside* the license — it is the offer the licensor makes to people who need a commercial license.
2. **Affirmative obligation to pay**: "If you use this software commercially, you must pay $X." A true license-term, enforceable as a contract, but raises offer-and-acceptance, consideration, and consumer-protection issues.

**Strong recommendation: option (1).** Mirrors all existing source-available noncommercial licenses; far easier to draft and enforce; avoids the "is this a unilaterally imposed contract?" doctrinal mess.

### Defining "company" / "for-profit" / "commercial use" — known pitfalls
- Internal vs external commercial use: a non-profit running SciPL software internally for non-revenue tasks vs a for-profit running it internally to support a revenue product.
- Cost recovery vs profit: a university lab charging other labs for compute time.
- Indirect commercial benefit: a researcher writes a paper using SciPL'd software; their employer (pharma) reads the paper.
- Spinouts: university lab uses SciPL → spins out a startup → license obligations change overnight.
- Government use: government labs, contractors, public-private partnerships.
- **Recommendation**: copy PolyForm Noncommercial's language wholesale; it's been peer-reviewed by working lawyers.

### Defining "student" / "researcher" / "university"
- **Institution vs individual** matters enormously.
- A grad student doing a paid summer internship at Genentech: covered by the academic exemption? Almost certainly *not* if defined by activity, *yes* if defined by status. PolyForm Noncommercial: the controlling factor is the *organization for whose benefit the use is performed* — Genentech is for-profit, so no.
- A university tech-transfer office spinning out a startup: TTO is part of the university (covered), but the startup is for-profit (not covered) the moment it incorporates.
- A researcher at a national lab: "government institution" — covered under PolyForm.
- A pharma scientist auditing SciPL'd software as a peer reviewer: employer for-profit, activity is review for a journal. Genuinely ambiguous.
- **Recommendation**: define by *organization* (and *primary purpose of activity*), not by *individual identity*.

### Defining "web service" / "web server software" — the SSPL trap
SSPL's "Service Source Code" list — "management software, user interfaces, application program interfaces, automation software, monitoring software, backup software, storage software and hosting software" — has been criticized as either (a) so broad it sweeps in the kernel, the cloud provider's billing system, and the laptop the developer used to push the deploy, or (b) so vague no one can reliably comply.

**This is the central drafting problem the user's "release ALL your web server software" goal will face.** Some options:
- **Functional**: "all software the user would need to operate an instance of the service" (SSPL's approach — broad).
- **Layered**: exempt OSes, language runtimes, generic infra (databases, web servers); define what's "above the line."
- **Reciprocal**: only require disclosure of code the licensee themselves authored or modified (RPL's approach — narrower than user wants).

If the user genuinely wants the SSPL scope, expect SSPL's reception. If they want stronger than AGPL but more narrowly scoped, RPL's "deployment trigger applied to licensee-authored code" is the better model.

### License compatibility — the GPLv3 §7 problem
- GPLv3 §7 + §10 forbid downstream "further restrictions." A "release the whole stack" obligation is a restriction GPLv3-only code cannot be combined with.
- SciPL would be **GPL-incompatible and AGPL-incompatible** for the same reason SSPL is.
- **SciPL code cannot be combined with code from the broader copyleft ecosystem**, in either direction. SciPL imports cannot pull in GPL libraries; GPL projects cannot pull in SciPL code. **A huge practical cost.**
- Therefore: SciPL is not literally a GPLv3 derivative. SciPL would be its own license, *inspired by* GPLv3 / sharing GPLv3 boilerplate, but legally a separate license.

### "Or any later version" mechanic for SciPL
- If SciPL adopts this mechanic, *someone* (the author, a designated foundation, the author's research group) becomes the steward whose later versions are accepted by "or later" licensees. A real ongoing obligation.
- Alternatively SciPL can be a fixed-version license with no "or later" clause; simpler but locks in any drafting bugs.

### Jurisdictional issues
- **US**: copyright + contract; license enforceable both as condition on copyright (injunction) and as contract (damages). Key precedents: *Jacobsen v. Katzer* (Fed. Cir. 2008), *Artifex v. Hancom* (N.D. Cal. 2017).
- **EU**: similar but with droit moral, database-rights complications, and stricter consumer-protection rules in some jurisdictions.
- **Germany**: *Welte v. Sitecom* (LG Frankfurt 2004) and subsequent gpl-violations.org cases established GPL enforceability.
- **Recommendation**: pick a governing-law clause; don't try to write a jurisdiction-agnostic license.

### Self-publishing without a lawyer
- Yes, possible. Most modern source-available licenses (PolyForm, Prosperity, FSL, BUSL) were written by working lawyers; *adoption* requires no lawyer.
- Risks of drafting from scratch: drafting bugs, jurisdictional blind spots, the "yet another vanity license" reception.
- **Strong recommendation**: don't draft SciPL from scratch. Either (a) start from PolyForm Noncommercial + RPL deployment trigger, or (b) commission a pro-bono review from SFLC, Heather Meeker, or Kyle Mitchell.

---

## E. Naming & community

### "Science Public Licence" availability
- **OSI license list** (<https://opensource.org/licenses>): no match.
- **SPDX license list** (<https://spdx.org/licenses/>): no match.
- **GitHub license picker / choosealicense.com**: no match.
- The user appears to have a clear naming opportunity for "Science Public Licence" itself.

### "SciPL" SPDX identifier conflict
- **`SPL-1.0` is already taken** on SPDX: it is the **Sun Public License v1.0** (OSI-approved 2005, MPL-derived, used by NetBeans before 5.5). <https://spdx.org/licenses/SPL-1.0.html>
- Even with the "Science Public Licence" name, the SPDX short identifier `SciPL` (and `SciPL-1.0`) is unavailable.
- Options: `SciPL-1.0`, `SciPL`, `SciencePL-1.0`, `SPubL-1.0`.
- The acronym "SPL" is heavily overloaded (Sun Public License, Standard PHP Library, RoboCup Standard Platform League, Software Product Line, Solana Program Library, Sound Pressure Level — <https://en.wikipedia.org/wiki/SPL>). One reason we use "SciPL" rather than "SPL" as the colloquial form.

### OSI approval process and SciPL's eligibility
- Submit to license-review@lists.opensource.org. 60-day decision window. Submitter must affirm OSD compliance (especially OSD 3, 5, 6, 9), explain what gap the license fills, show evidence of legal review.
- <https://opensource.org/licenses/review-process>
- **SciPL's eligibility under OSD as currently designed**: zero. The "commercial use requires payment" provision is a textbook OSD #5/#6 violation. There is no plausible argument under which SciPL-as-described would be OSI-approved. Only path: drop the commercial-discrimination feature entirely — at which point SciPL becomes something else.
- **Practical implication**: market SciPL as **source-available, dual-licensed**, *not* "open source." Misusing "open source" for SciPL would be substantively wrong and actively harmful to the author's standing in the FOSS community.

### SPDX identifier registration
- Submit at <https://tools.spdx.org/app/submit_new_license/>.
- Need: license title, short identifier, full text, SPDX template (XML with markup), test text files.
- SPDX accepts both OSI-approved and non-OSI licenses (BUSL-1.1, SSPL-1.0, ELv2, CAL, PolyForm variants are all listed). SciPL *can* and *should* get an SPDX id even without OSI approval.

### REUSE specification for license metadata
- <https://reuse.software/spec-3.3/>
- FSFE project. Per-file `SPDX-License-Identifier:` headers + a `LICENSES/` directory + `REUSE.toml` for cross-cutting attribution.
- SciPL'd projects should adopt REUSE compliance from day one.

---

## F. Honest critique — what a free-software lawyer would say

Synthesizing what we know about how Eben Moglen, Heather Meeker, Kyle Mitchell, and Luis Villa think about these problems:

### Strongest arguments AGAINST SciPL as designed

1. **It is not "open source" or "free software" — period.** "Commercial use requires payment" violates OSD #5, OSD #6, and FSF Freedom 0. Calling SciPL "based on GPLv3" while including this rule is, charitably, marketing; uncharitably, it's exactly the "openwashing" the OSS community has been trying to stamp out for two decades. The docs need to be honest about this from the front page.

2. **GPLv3 §7+§10 forbid the additional restrictions SciPL wants to add.** SciPL is not a *GPLv3 derivative* in any operative sense — it must be a new, standalone license that *reuses GPLv3 boilerplate*. The user must either (a) drop the "based on GPLv3" framing and write a new license, or (b) drop the additional restrictions and write a real GPL derivative. Cannot have both.

3. **The "stronger than AGPL" stack-disclosure clause is the SSPL clause, and SSPL was rejected for good reasons.** Genuinely hard to draft, almost impossible to comply with in containerized cloud environments, and reaches code the licensee didn't author or modify (which Bruce Perens and others view as exceeding copyright's proper scope). Expect SSPL's reception.

4. **Dual-licensing requires a single copyright owner or a broad CLA.** Governance-heavy and politically contested. Outside contributors will (correctly) notice they are doing free labor that the licensor monetizes. The user needs a clear story for why contributors should sign a CLA.

5. **"Free for students/researchers/universities/non-profits" is harder to draft than it sounds.** PolyForm Noncommercial has done the hard work — *use it.* Don't reinvent. Expect edge cases (pharma intern, spinout, consulting paid by industry to a university lab) for years.

6. **Enforcement is expensive.** Public licenses are typically enforced by the copyright holder. If SciPL's commercial market is small, the licensor may not have resources to police it; aggressive enforcement (Artifex v. Hancom) generates community goodwill loss.

7. **Heather Meeker's "ethos licensing" critique** applies directly: ethical/political/identity-based discrimination clauses (and "commercial use requires payment" is structurally identical for license-classification purposes) tend to be ineffective, generate huge compliance burden downstream, and have a temporal mismatch problem.

8. **Kyle Mitchell's critique of AGPL** applies: AGPL §13 already has known gaps (unmodified-program loophole, modifier vs operator separation, network-architecture ambiguity). Anything trying to be "stronger than AGPL" inherits these and adds new ones.

9. **Luis Villa would likely point out** that the user's design conflates two distinct goals — *forcing reciprocity* (open-source-y, possible under copyleft) and *capturing commercial value* (proprietary, requires a separate commercial relationship). Existing successful dual-licensing precisely separates these.

10. **Eben Moglen's framing** would be: any license not OSI/FSF-compliant is not a "public license" at all — it's a proprietary license with source disclosure. Not necessarily wrong as a business decision, but call it what it is.

### What is genuinely defensible about the SciPL design

- **Dual-licensing is a real, working business model.** MySQL, Qt, Ghostscript, MongoDB, Sleepycat, Marsyas all proved this.
- **Source-available "noncommercial-or-pay" is a respectable, growing category** (PolyForm, Prosperity, FSL, BUSL).
- **Wanting stronger network reciprocity than AGPL is a legitimate position.** RPL-1.5 (OSI-approved) shows there are ways to do this without crossing the OSD line — at the cost of giving up "release the whole stack."
- **Free for academic/research/non-profit use is a venerable academic-software tradition**, and PolyForm Noncommercial has provided a clean template.

### Recommended honest framing for SciPL docs

> SciPL is a **source-available, dual-licensed** software license. It is **not** an OSI-approved open source license and **not** an FSF free software license, by design — it conditions commercial use on a separate paid commercial license. SciPL is in the same family as PolyForm Noncommercial, Prosperity Public License, and the Functional Source License, with a stronger network-reciprocity clause inspired by AGPLv3 and SSPL. SciPL is not GPL-compatible: SciPL code cannot be combined with GPL or AGPL code, and vice versa. We made these choices deliberately.

### Concrete drafting recommendation

1. **Don't draft from scratch.** Start from PolyForm Noncommercial 1.0.0 as the base for the noncommercial/commercial split.
2. **Add a network-reciprocity clause.** SSPL §13 if you accept the cost; RPL-1.5-style deployment trigger if you want narrower.
3. **Don't claim GPL lineage.** Acknowledge the conceptual debt to GPLv3/AGPLv3 in a "Background" preamble; make clear this is a separate license.
4. **Use SPDX identifier `SciPL-1.0`** (or similar) since `SciPL-1.0` is taken.
5. **Adopt an Apache ICLA-style CLA** for contributors so commercial dual-licensing is legally clean.
6. **Get a pro-bono drafting review** from SFLC, Heather Meeker, or Kyle Mitchell before publishing v1.

---

## Sources

- AGPLv3: <https://www.gnu.org/licenses/agpl-3.0.html>
- GPLv3: <https://www.gnu.org/licenses/gpl-3.0.html>
- LGPL linking exception: <https://en.wikipedia.org/wiki/GPL_linking_exception>
- SSPL: <https://www.mongodb.com/legal/licensing/server-side-public-license>, <https://spdx.org/licenses/SSPL-1.0.html>
- SSPL history: <https://en.wikipedia.org/wiki/Server_Side_Public_License>
- OSI license review: <https://opensource.org/licenses/review-process>
- OSI Open Source Definition: <https://opensource.org/osd>
- FSF Free Software Definition: <https://www.gnu.org/philosophy/free-sw.en.html>
- Commons Clause: <https://commonsclause.com/>
- RedMonk on Commons Clause: <https://redmonk.com/sogrady/2018/09/10/tragedy-of-the-commons-clause/>
- Mitchell: SSPL ≠ Commons Clause: <https://writing.kemitchell.com/2019/06/13/SSPL-Not-Commons-Clause.html>
- Mitchell: Reading AGPL: <https://writing.kemitchell.com/2021/01/24/Reading-AGPL>
- Mitchell: DCO ≠ CLA: <https://writing.kemitchell.com/2021/07/02/DCO-Not-CLA>
- Mitchell: PolyForm Project: <https://writing.kemitchell.com/2019/05/30/Polyform>
- Meeker: Ethos Licensing: <https://heathermeeker.com/2019/11/09/good-and-not-evil-the-advent-of-ethos-licensing/>
- Meeker: CAL approval: <https://heathermeeker.com/2020/02/15/cryptographic-autonomy-license-approved-by-osi/>
- Elastic License v2: <https://www.elastic.co/licensing/elastic-license>
- BUSL 1.1: <https://mariadb.com/bsl11/>, <https://www.hashicorp.com/en/bsl>
- Functional Source License: <https://fsl.software/>, <https://blog.sentry.io/introducing-the-functional-source-license-freedom-without-free-riding/>
- PolyForm: <https://polyformproject.org/>, <https://github.com/polyformproject/polyform-licenses>
- PolyForm Noncommercial 1.0.0: <https://polyformproject.org/licenses/noncommercial/1.0.0/>
- Prosperity Public License 3.0.0: <https://prosperitylicense.com/versions/3.0.0>
- Reciprocal Public License 1.5: <https://opensource.org/license/RPL-1.5>
- Cryptographic Autonomy License: <https://opensource.org/license/cal-1-0>
- CC BY-NC 4.0: <https://creativecommons.org/licenses/by-nc/4.0/legalcode>
- Defining Noncommercial study (CC, 2009): <https://mirrors.creativecommons.org/defining-noncommercial/Defining_Noncommercial_fullreport.pdf>
- MySQL OEM commercial: <https://www.mysql.com/about/legal/licensing/oem/>
- Ghostscript / Artifex: <https://artifex.com/licensing>
- KDE Free Qt Foundation: <https://kde.org/community/whatiskde/kdefreeqtfoundation/>
- Marsyas: <https://github.com/marsyas/marsyas>, <https://marsyas.cs.uvic.ca/>
- Sun Public License (SPDX SPL-1.0): <https://spdx.org/licenses/SPL-1.0.html>
- SPDX list: <https://spdx.org/licenses/>
- SPDX submit new license: <https://tools.spdx.org/app/submit_new_license/>
- REUSE spec 3.3: <https://reuse.software/spec-3.3/>
- Bruce Perens on SSPL (Mar 2019 license-review): <https://lists.opensource.org/pipermail/license-review_lists.opensource.org/2019-March/003989.html>
