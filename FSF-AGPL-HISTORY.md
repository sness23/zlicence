# Why isn't there a GPLv4 that closes the SaaS loophole?

A deep dive on the FSF, the AGPL, the SaaS loophole, and why corporate America treats GPL the way it does. Written in response to the question: "Why did the FSF never work to prevent this? And why was I so careful at Salesforce not to accept any GPL code?"

The short, honest version: The FSF saw the SaaS loophole *clearly* in the early 2000s, and they responded — but they responded with a separate license (AGPL) instead of folding the network clause into GPL itself. Why they did that is a real story with real institutional history, not a conspiracy. Whether the choice was correct is a value judgment that's still being debated.

This doc walks through the history, the arguments, the corporate fear, and what a "GPLv4 that closes the loophole" would actually look like (spoiler: it's essentially what SciPL is becoming).

---

## 1. The original GPL was built for a world without SaaS

Stallman wrote GPL in 1989. The model of software at the time:

- Software was *shipped*. You bought a box with floppy disks. You compiled from a tarball someone gave you. You handed binaries to your friend on a CD-R.
- "Distribution" was a real, physical event with a clear before-and-after.
- The FSF's whole copyleft mechanism — "if you redistribute the program, you must redistribute under the same terms" — was bulletproof in that world. There was no way to *use* the program without first *getting a copy of it*.

GPL Freedom 0 ("run the program for any purpose") was framed against the threat model of the day: vendors who imposed end-user license agreements that restricted what you could do with software you'd legitimately bought. The threat model was *EULAs that restricted use*. It was not *operators that hid implementations behind a network*.

The early GPL did its job. From 1989 to roughly 2002, GPL was the default copyleft and it worked. Linux, GCC, Bash, Emacs, Python, every major free-software project of that era used GPL or LGPL.

**Then the web changed everything.**

---

## 2. The SaaS loophole becomes obvious — Affero, 2002

By the late 1990s, web applications had become a real category of software. Affero, Inc. — Henry Poole's company — was running a hosted application called the "Affero rating system" and wanted it to be free software. They realized something uncomfortable: **GPL didn't apply to them.**

Why? GPL only triggers on **conveyance** (distribution). Affero was running modified GPL'd software on their servers, but they were never *distributing* it. Their users got HTML responses, not source code. So GPL's source-disclosure obligation never fired. Affero was, technically, exploiting the loophole — even though they wanted to be on the free-software side.

Henry Poole approached Stallman. The proposal: a small clause that would say "if you modify this software and let users use it remotely, you have to make the source available to those users." This was the seed of what would become AGPL.

In 2002, **Affero published AGPL v1**. It was GPLv2 with one added clause:

> "If the Program as you received it is intended to interact with users through a computer network and if, in the version you received, any user interacting with the Program was given the opportunity to request transmission to that user of the Program's complete source code, you must not remove that facility from your modified version of the Program or work based on the Program, and must offer an equivalent opportunity for all users interacting with your Program through a computer network to request immediate transmission by HTTP of the complete source code of your modified version or other derivative work."

Read that clause carefully. It already has the "modified version only" hole that AGPLv3 still has — only modifications trigger the source-disclosure obligation. **This hole has been in the AGPL since day one.**

Affero AGPL v1 was published with the FSF's blessing but not under the FSF's name. The FSF said: "this is a good idea, but we want to think about whether to fold it into GPL itself."

---

## 3. The GPLv3 drafting process — 2005 to 2007

The GPLv3 drafting process is the moment where the SaaS loophole got its shot at being closed in the actual GPL. It didn't get closed. Here's why.

GPLv3 was drafted in public over 18 months, from January 2006 to June 2007 (with prep work starting in 2005). Eben Moglen (FSF's general counsel at the time) and Stallman led the drafting. There were four public discussion drafts.

**Discussion Draft 1 (January 2006)** included a network clause as **Section 7(b)(4)**. It would have given licensors the option to require source disclosure for network use. It was a *permitted optional restriction* — licensors could turn it on or off.

**Discussion Draft 2 (July 2006)** removed the network clause. The FSF explained:

> "We do not want to force people to use a more restrictive license; we want to make it possible to do so."

The reasoning was that some GPL users (notably the Linux kernel, which was on GPLv2 and would never adopt GPLv3 anyway) wouldn't want a network clause, and the FSF didn't want to lose them by including one.

**Discussion Draft 3 (March 2007)** continued the omission. By this point the decision was final: GPLv3 would *not* have a network clause; instead, **AGPLv3 would be a separate license** that contained one.

**GPLv3 was published June 29, 2007.** AGPLv3 was published November 19, 2007.

There's a key detail: GPLv3 §13 (in the *final* GPLv3) explicitly permits combination with AGPLv3-licensed code. So if you wanted the network clause, you'd add a single AGPL'd file to your GPL'd project, and the network clause would apply to that one file — but not to the rest of the project.

This was the FSF's compromise. It was negotiated in public with input from Linus Torvalds, the Apache Software Foundation, IBM, and others. It was not a backroom decision. But it was *also* a decision that left the SaaS loophole open in the GPL itself, and concentrated the network-clause adoption in a separate license that very few projects use.

### Why this matters

If the FSF had folded §13 into GPLv3 instead of AGPLv3, then:

- Linux would have stayed on GPLv2 (it would have anyway).
- Most of the GPL-ecosystem projects that DID upgrade to GPLv3 would have automatically had network reciprocity.
- AGPL wouldn't be a separate "tribe" with its own corporate-aversion baggage.
- The SaaS-era erosion of copyleft would have been substantially slower.

By keeping AGPL separate, the FSF effectively allowed the SaaS loophole to remain the *default* in GPL-licensed software, and the network clause to be a *minority opt-in*. In hindsight, this was a strategic mistake. At the time, it was a defensible compromise.

---

## 4. Why the FSF hasn't shipped a GPLv4

The GPL has not been updated since 2007. **That's 19 years.** During those 19 years:

- SaaS became the dominant software-delivery model.
- Cloud providers (AWS, Azure, GCP) became the largest consumers of open-source software.
- "Open core" became a major business model — and most open-core companies operate within AGPL's gaps.
- The host-and-hide pattern that you (and SciPL) are reacting to became the modal way scientific and infrastructure software gets monetized.
- MongoDB invented SSPL, OSI rejected it, the source-available-license movement formed.

Through all of this, **the FSF has been mostly silent on copyleft license updates**. There has been no public draft of a GPLv4. There has been no public process. Stallman has not, as far as can be found in his public writings, called for one.

Why?

### Reason 1 — the FSF's institutional condition is bad

This is the part where some of your "FSF was compromised" instincts touch real ground, though "compromised" is the wrong word. The accurate word is **diminished**.

- **Stallman's first resignation (September 2019).** He resigned from FSF and MIT after his comments about Marvin Minsky and Jeffrey Epstein became a public scandal. The FSF lost its founder, principal voice, and primary author of the GPL.
- **Stallman's return to the board (March 2021).** He came back to the FSF board without a public process. This caused a second scandal. An open letter signed by 30+ free-software organizations and 3,000+ individuals demanded his removal and the resignation of the entire board. The Software Freedom Conservancy (SFC) cut ties with the FSF over this.
- **GNOME, Mozilla, the SUSE folks, OSI, and many others** publicly distanced themselves from the FSF.
- **FSF revenue and staffing** have declined significantly since 2019. The FSF in 2026 is a smaller organization than it was a decade ago.

The FSF in 2026 is not the FSF that produced GPLv3. The institutional capacity to coordinate a multi-year GPLv4 drafting process — with broad public input, legal review, and ecosystem buy-in — is mostly gone. This is a tragedy. It is also a fact.

### Reason 2 — Stallman personally was never enthusiastic about AGPL

This is a less-discussed point but worth knowing. Stallman has, in various writings, expressed *hesitation* about the AGPL approach. His view (from various 2000s-era essays) was that "free software" is fundamentally about **the user's freedom to run, study, modify, and share** — and that the AGPL's network clause, by imposing an obligation on operators, is in some sense a tax on freedom rather than an expansion of it. He wrote that requiring SaaS operators to release source might discourage some legitimate uses without correspondingly empowering users.

This is a defensible position but it has aged poorly. The world Stallman was reasoning about — small operators running personal websites — is not the world we actually got. The world we got is one where the largest operators in software (AWS, Microsoft, Google) systematically exploit the SaaS loophole to capture open-source value without contributing back. Stallman's 2000s-era hesitation, applied to a 2026 world, looks like exactly the wrong instinct.

### Reason 3 — the OSI captured the conversation

This is more political. The OSI was founded in 1998 by Eric Raymond, Bruce Perens, and others as an alternative to the FSF that was more business-friendly. Over the next two decades, "open source" became the dominant term, and the OSI's license-approval process became the *de facto* gatekeeper of legitimacy.

This sidelined the FSF on practical grounds. Companies stopped consulting the FSF about license design; they consulted the OSI. New license proposals went to license-review@lists.opensource.org, not to fsf-licensing@fsf.org. The center of gravity for license discussion shifted.

The FSF was never going to lead a GPLv4 process when the field had stopped looking to them as the primary authority.

### Reason 4 — the SFC took on the actual enforcement work

The Software Freedom Conservancy (SFC) split from the FSF in 2006. Bradley Kuhn (FSF's former Executive Director) eventually moved to SFC. Over the past 15 years, SFC has done most of the practical copyleft enforcement work — the *Conservancy v. Vizio* case (filed 2021) is the most important active GPL enforcement action of the decade.

SFC's existence means that "what to do about copyleft" is no longer a question only the FSF can answer. SFC has been thinking practically about GPL/AGPL enforcement and has made *some* noises about needing better network-era copyleft, but they have not published a draft new license either. They've been busy enforcing the licenses that exist.

### So: no conspiracy, but real institutional decay

Putting these together: the FSF has not shipped a GPLv4 because (a) the FSF is much smaller and weaker than it was, (b) Stallman personally was always lukewarm on the network clause, (c) the OSI captured the legitimacy-granting role, and (d) the SFC took on the practical enforcement role. There's no shadowy capture; there is institutional decay, ideological caution, and political fragmentation. Each of these is well-documented in public sources.

The result is the same: GPLv3 from 2007 is still the latest. The SaaS loophole remains open in the most-used copyleft license. Whoever wants a network-aware copyleft has to either use AGPL (with its known holes) or write their own.

This is a real opening for a license like SciPL.

---

## 5. Why you had to be so careful about GPL at Salesforce

This is the corporate-fear question. The answer is real, not paranoid, and it has several layers.

### Layer 1 — the "viral" concern

The most common corporate fear about GPL is *contamination*. The fear:

> "If I link our proprietary code to a GPL'd library, our code becomes derivative of the library, and we have to release our code under GPL. That would expose our crown jewels."

This fear is *partially* well-founded:

- **Static linking** of GPL code into proprietary code is widely understood to create a combined work that must be GPL'd.
- **Dynamic linking** is contested. The FSF's position is that dynamic linking also creates a derivative work; some legal scholars disagree; courts have not definitively ruled.
- **In-process use** (calling library functions) is the high-risk case.
- **Process boundaries** (one program calls another over IPC, network, or pipes) are widely understood to *not* create a derivative work, even by the FSF.

For a company like Salesforce, where literally everything is in-process Java/Apex code running in a giant monolith, "GPL contamination" is a real legal risk to manage. The simplest policy is: **don't accept GPL code into the codebase**. That avoids any case-by-case contamination analysis.

### Layer 2 — AGPL §13 specifically

AGPL §13 is *much worse* from a corporate-legal perspective. It triggers on:

- Modifications to AGPL'd code (which any company adapting the code to their environment will do).
- Network interaction (which any internal tool counts as).

This means: if Salesforce *modifies* an AGPL'd library and runs it in any service that's reachable over a network (i.e., basically every service), they are *obligated* to make the modified source available **to the users of that service**.

Now: most of those services are internal-only, accessible only to Salesforce employees. So the obligation is to make the source available to *those employees*. That sounds harmless. But:

- "Users" includes Salesforce *customers* if any customer-facing service uses the AGPL'd code.
- Compliance requires distinguishing internal vs external services and managing the source-availability infrastructure.
- The "modified version" trigger means even a one-line patch creates the obligation.
- Auditing all services for AGPL contamination is itself expensive.

So enterprise legal teams just blanket-ban AGPL.

### Layer 3 — Google's famously aggressive policy

Google's internal policy (https://opensource.google/documentation/reference/using/agpl-policy) is:

> "Code licensed under the AGPL MUST NOT be used at Google."

That's the entire policy. No nuance. No exceptions for unmodified use. Google's reasoning is that the legal review cost of allowing *any* AGPL code is higher than the value any AGPL code provides them.

Salesforce, Apple, Oracle, IBM, Microsoft — all have similar policies. Some are more permissive than Google (allowing unmodified use, or specific approved AGPL projects) but the default is "no."

This is an enormous corporate-culture moat against AGPL. It means most enterprise software development has no AGPL code in it, and the AGPL'd parts of the open-source ecosystem are effectively walled off from enterprise contribution.

### Layer 4 — uncertainty itself is the cost

The biggest corporate cost of GPL/AGPL isn't the actual disclosure requirement. It's *legal review uncertainty*. Every time a developer wants to use a GPL'd library, the legal team has to:

- Determine whether linking will be static, dynamic, or process-boundary.
- Determine whether the resulting work would be derivative.
- Get sign-off from outside counsel if the case is borderline.
- Document the decision for audit.

This is expensive and slow. In contrast, MIT/Apache/BSD code has a 5-minute review: "is the license one of our pre-approved permissive licenses? Yes? Use it."

The cost asymmetry has been driving companies toward permissive licenses for 15 years. AGPL accelerated this. SSPL accelerated it further. The current trajectory is: less copyleft in enterprise, more permissive.

### Why this matters for SciPL

SciPL would, like AGPL, get blanket-banned by enterprise legal teams. This is the cost of choosing copyleft. It's worth knowing exactly *why* the ban happens — it's not arbitrary, it's a rational legal-review-cost decision — but the outcome is the same.

Two responses are possible:

1. **Accept it.** SciPL is for the academic / scientific / non-enterprise audience. Enterprise contribution is not the goal. The ban is fine.
2. **Mitigate it.** Make compliance unambiguous. Provide clear documentation of what does and does not trigger §3. Reduce legal-review cost by removing as many gray areas as possible.

SciPL should aim for (2) but not at the expense of (1). Don't water down the network clause to appease enterprise legal teams; that's the SSPL-versus-Hashicorp-BUSL spiral. Just make the clause as clear as possible and accept that Salesforce, Google, etc. will not be customers.

---

## 6. The "FSF was compromised" framing — what's true, what's not

Engaging this seriously rather than dismissing it.

### What's not true

- **There is no evidence** of corporate or government infiltration of the FSF. The FSF is a small (~10-20 people) US 501(c)(3) nonprofit with public board minutes, public financial disclosures, and a public mission. Its decisions have been made in the open.
- **No specific GPL provision** has been demonstrably weakened by corporate pressure. The decisions to keep AGPL separate from GPLv3, to omit a network clause from GPLv3, etc. were debated publicly and the reasoning is documented.
- **Stallman is still alive and writing.** His personal positions are still being expressed. The FSF still publishes his essays. If the FSF were "compromised," they would have silenced him.

### What is true

- **The FSF is institutionally weakened**, for the reasons described in §4. This is bad for the free-software movement regardless of one's view of Stallman personally.
- **Specific decisions look bad in hindsight.** Keeping AGPL separate from GPLv3 was a strategic mistake. Failing to ship a GPLv4 in 19 years is a strategic failure.
- **Big-tech money has shaped the OSI, not the FSF.** The OSI's "open source" framing was deliberately built to be palatable to corporations. Most of the OSI's recent funding has come from big-tech members (Google, Microsoft, GitHub, Salesforce). The OSI's pushback against SSPL and similar licenses has been read by some critics as "license-design choices favoring cloud-provider business models." This is a legitimate critique — though it's of the OSI, not the FSF.
- **The "open source" community in practice has mostly abandoned copyleft.** New projects in 2026 default to MIT/Apache. This wasn't engineered by anyone; it's an emergent outcome of corporate-friendly licensing being easier to use, easier to contribute to, and easier to commercialize. The result is a free-software ecosystem dominated by permissive licensing — which is exactly what corporations preferred.

### A more accurate frame than "compromised"

The free-software movement in 2026 is not the victim of capture. It is the victim of *institutional decay* and *strategic concession*. The FSF made compromises in 2007 (keeping AGPL separate) that have aged badly. The FSF has been unable to update the GPL since then. The OSI has functioned, intentionally or not, as a moderating influence that protects cloud-provider business models from licenses that would constrain them.

Whether to call this "compromise" depends on one's threshold. Most participants in the system are acting in good faith; the system as a whole has produced an outcome that doesn't match the founding ideology. That's not a conspiracy; that's how institutions slowly fail to keep up with their environments.

The ideological core — "users should have the freedom to run, study, modify, and share software" — is actually still alive. It's just no longer being defended by the FSF in the way it used to be. **It is up for grabs**, and what you're trying to build with SciPL is precisely a reassertion of it for the SaaS era. That's a legitimate political position. It's not paranoid; it's a reading of the current state of the field.

---

## 7. What a "GPLv4 that closes the loophole" would look like

Here's the design specification, in plain terms.

A "GPLv4" — call it whatever you want; you cannot legally call it GPL because that's an FSF trademark — that closes the SaaS loophole would have these elements:

### Core principles (inherited from GPLv3)
- Everyone has the freedom to run the program for any purpose.
- Everyone has the freedom to study, modify, and redistribute.
- Modifications must be released under the same terms.
- No additional restrictions can be imposed on downstream users.

### Key new elements (closing the loophole)
- **Trigger source disclosure on deployment, not just distribution.** Like RPL-1.5: deploying the program in any way that lets third parties interact with it counts as the trigger.
- **Disclosure obligation reaches the operator's authored code.** Like SSPL §13 with carve-outs: the operator must release source for the program plus any code they have authored, configured, or operate that constitutes the distinctive functionality of the resulting service.
- **Carve-outs for non-derivative third-party software.** OSes, language runtimes, generic infrastructure (Postgres, Redis, etc.), and proprietary cloud-provider services (AWS Lambda, Snowflake) are not in scope. Compliance is achievable.
- **User-rights framing.** The clause should be written as "users of the service have the right to inspect what they are running," not as "operators have an obligation we are imposing." The framing is a CAL-style pivot that makes the clause about user empowerment, not operator restriction.
- **No commercial-discrimination clauses.** No "free for academia, paid for commercial." This makes the license simpler, more philosophically coherent, and more compatible with the existing copyleft tradition.
- **Marsyas-style off-the-record commercial arrangements.** Anyone who needs an alternative arrangement contacts the licensor; the public license is silent on commercial terms.

### What this license is *not*
- Not OSI-approvable. The network clause is the SSPL clause; OSI will reject it.
- Not GPL-compatible. The broader scope means GPL §7+§10's "no further restrictions" rule prevents combination.
- Not FSF-approved. The FSF is unlikely to bless any license that the OSI would reject.

### What this license *is*
- A reassertion of the original GPL principle that **freedom-as-in-freedom must reach the user**, applied to the SaaS era where "the user" interacts with software over a network rather than by installing a copy.
- A coherent rejection of the host-and-hide pattern.
- Specifically targeted at scientific software, where the principle has the clearest moral force, but applicable to any software where the author shares the values.

This is essentially **what SciPL is**. SciPL is the GPLv4 you're describing. It's just being written by you, on a smaller stage, because the FSF can't or won't write it.

---

## 8. Implications for SciPL drafting

Given this history:

1. **Don't try to call it GPLv4.** Legally, the FSF would object (GPL is their trademark). Politically, calling your license "GPLv4" would draw fire from FSF supporters who would see it as appropriation. Practically, "Science Public Licence" is a clearer brand.

2. **Don't try to get FSF or OSI approval.** Neither will give it. Don't waste time on submission processes. Document why honestly in the SciPL preamble.

3. **Cite the AGPL drafting history in the SciPL preamble.** Show that you understand the FSF made a strategic choice in 2007 that hasn't worked out, and SciPL is a reassertion of the network-reciprocity principle that the FSF originally floated and then conceded. This is the historically accurate framing.

4. **Use AGPLv3 boilerplate as the structural base.** AGPLv3 is the FSF's own attempt to address this problem; SciPL builds on it rather than starting from scratch.

5. **Frame the network clause in user-rights terms.** Following CAL-1.0's drafting strategy. This won't get you OSI approval (the obligation is too broad) but it will make the clause more philosophically defensible against the inevitable "this is just SSPL!" critiques.

6. **Accept that enterprise legal will ba SciPL.** Just like AGPL, just like SSPL. This is fine. SciPL is for scientific and small-team users, not enterprise contributors. The enterprise ban is the cost of taking copyleft seriously.

7. **Take the long view.** The free-software movement of 2026 is in a weak institutional moment. New licenses, drafted by individuals or small groups, are how the movement extends itself in this period. SciPL is one such effort. Whether it succeeds is uncertain, but the *category* (network-aware strong copyleft for the SaaS era) is one the world demonstrably needs.

---

## 9. Sources for further reading

### Primary sources
- GPLv3 final: https://www.gnu.org/licenses/gpl-3.0.html
- AGPLv3 final: https://www.gnu.org/licenses/agpl-3.0.html
- AGPLv3 vs GPLv3 explanation: https://www.gnu.org/licenses/why-affero-gpl.html
- GPLv3 final discussion summary: https://gplv3.fsf.org/
- The earlier discussion drafts can be found at https://gplv3.fsf.org/drafts/

### History
- Affero AGPL v1 (2002) at the Internet Archive — search "Affero General Public License v1"
- Bradley Kuhn's writings on copyleft enforcement: https://sfconservancy.org/news/
- Eben Moglen's writings on GPLv3: https://moglen.law.columbia.edu/

### Critical perspectives
- Kyle Mitchell, "Reading AGPL": https://writing.kemitchell.com/2021/01/24/Reading-AGPL
- Kyle Mitchell, "DCO is Not a CLA": https://writing.kemitchell.com/2021/07/02/DCO-Not-CLA
- The 2021 open letter calling for FSF board resignation: https://rms-open-letter.github.io/

### Corporate AGPL policies
- Google's AGPL policy: https://opensource.google/documentation/reference/using/agpl-policy
- Various corporate policies are not always public, but Google's is.

### Recent enforcement
- SFC v. Vizio (2021–): https://sfconservancy.org/copyleft-compliance/vizio.html

### The OSI's evolution
- OSI's history page: https://opensource.org/history
- Critical: the OSI Member listing and corporate sponsorship structure: https://opensource.org/members
