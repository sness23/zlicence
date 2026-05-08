# Why not just use AGPL?

The honest comparison. AGPLv3 already exists, is OSI-approved, FSF-published, GPL-compatible, and has 19 years of legal interpretation behind it. If you're going to write SciPL anyway, you should be able to articulate exactly what AGPL doesn't do that you need.

This doc walks through:

1. What AGPL actually gives you.
2. The two known holes in §13 that motivate SciPL.
3. Concrete scenarios that hit each hole.
4. Honest assessment of when AGPL is enough.
5. What SciPL adds, in plain terms.
6. The "AGPL + a README" middle option.

---

## 1. What AGPL gives you

AGPLv3 (2007) is **GPLv3 plus one extra clause: §13**. Everything else — copyleft on distribution, the patent grant, anti-tivoization, the warranty disclaimer, the termination/cure mechanic — is identical to GPLv3.

In plain terms, AGPL gives you:

- **Strong copyleft on distribution.** Distribute AGPL'd code (modified or unmodified) → must distribute under AGPL with Corresponding Source.
- **Network-deployment source-disclosure obligation (the §13 clause).** If you modify AGPL'd software and let users interact with the modified version over a network → you must offer those users the Corresponding Source of your modified version.
- **OSI approval.** It's on the OSI list. Companies whose policies require OSI-approved licenses can use AGPL'd code (subject to their own AGPL-specific policies — which, for many companies, ban it).
- **FSF approval.** Listed as a free-software license. Promoted by the FSF.
- **GPL compatibility.** AGPLv3 §13 explicitly allows combination with GPLv3 code. You can mix AGPL and GPL files in one project.
- **Linux distro inclusion.** Debian, Fedora, etc. ship AGPL'd software in their main repositories.
- **Legal precedent.** Artifex v. Hancom (N.D. Cal. 2017) confirmed AGPL terms are enforceable as contract. 19 years of lawyer familiarity with the language.
- **Zero drafting work.** Adopt off the shelf. Add an `LICENSE` file, an SPDX header, you're done.

That's a lot of value for free.

---

## 2. The two holes in §13

AGPL §13 reads (the operative clause):

> "Notwithstanding any other provision of this License, **if you modify the Program**, your modified version must prominently offer all users interacting with it remotely through a computer network (if your version supports such interaction) an opportunity to receive the Corresponding Source of your version..."

Two structural problems are baked into this language.

### Hole 1 — the modification trigger

The clause only fires "if you modify the Program." A SaaS operator who deploys AGPL'd software *unmodified* — exactly as they got it from upstream — does not trigger §13 at all.

This is not a drafting accident. It was a deliberate choice by the FSF to keep AGPL narrowly scoped. But it has a predictable consequence in the SaaS era: **the modal exploitation pattern is unmodified deployment with a proprietary wrapper.**

### Hole 2 — the scope of "Corresponding Source"

Even when §13 fires (i.e., the operator did modify), the obligation is to release the Corresponding Source of *the AGPL'd Program*. AGPLv3 inherits GPLv3's definition of Corresponding Source: it's the source code of the licensed work itself, plus build scripts and installation information.

It does **not** include:

- The orchestration layer that runs the AGPL'd program.
- The data pipeline that feeds it.
- The API gateway in front of it.
- The authentication / authorization layer.
- The billing system.
- The web UI users actually interact with.
- The "secret sauce" preprocessing or postprocessing.

In other words: even when an operator complies with §13, what they release is the *core open component* — exactly the part that was already open. The proprietary work that wraps the core, which is where most of the actual product value lives, stays proprietary.

---

## 3. Concrete scenarios

Let's walk through what AGPL does and doesn't do in specific cases. This is the part that matters for deciding whether the holes are real problems for *your* projects.

### Scenario A — The unmodified-fork SaaS

A company forks your AGPL'd protein-docking pipeline. They make zero changes to the docking engine itself. They wrap it in a proprietary REST API, a proprietary preprocessing layer that converts user PDB files to the format the engine expects, a proprietary results visualization, and a billing system. They sell access for $5K/month per user.

- **Under AGPL**: the company is in compliance. They never modified the Program; §13 doesn't trigger. They never distributed the binary; conveyance terms don't trigger.
- **Under SciPL N4**: the company owes Operator Source Code — the preprocessing layer, the API, the visualization. The billing system might be excluded if it's separable infrastructure.

**This is the canonical host-and-hide scenario.** AGPL fails to address it.

### Scenario B — The modified-fork SaaS

Same company, but they make small changes to the docking engine (a bug fix, a performance tweak, an integration patch).

- **Under AGPL**: §13 triggers. The company must offer source for the modified docking engine to its users. The proprietary wrappers (preprocessing, API, visualization, billing) are *not* in scope.
- **Under SciPL N4**: same trigger, broader scope. Operator Source Code reaches the wrappers.

**This is the partial-compliance scenario.** AGPL gets you the engine source. The actual product wrapping the engine stays closed.

### Scenario C — The internal industrial deployment

A pharma company deploys your tool on their internal compute cluster. They modified it lightly to integrate with their authentication system. Their researchers use it; nobody outside the company can access it.

- **Under AGPL**: §13 *does* trigger (the version was modified, and pharma researchers are "users interacting with it remotely"). They owe source to *their own employees*. In practice, this is a paperwork obligation: post the patches on an internal SharePoint and call it done.
- **Under SciPL N4**: with the internal-only carve-out, this scenario is exempt. The pharma is using the tool for their own internal work, not making it available to third parties.

**Both licenses handle this case acceptably**, by different paths. AGPL trips on it but with low compliance burden; SciPL exempts it.

### Scenario D — The hosted research platform

A consortium hosts your tool as a public web service for researchers worldwide. They modified it to add their reference dataset. They wrote a custom UI for the service. They built integration with three other public bioinformatics tools.

- **Under AGPL**: §13 triggers. They must release source for the modified docking engine. The custom UI, the dataset integration code, the cross-tool integration code are *not* in scope.
- **Under SciPL N4**: §13 triggers. They must release Operator Source Code, which reaches the UI, the dataset integration, and the cross-tool integration. These are the actual *distinctive functionality* of the service.

**This is the case where AGPL is most clearly insufficient.** The platform's value to users is the integration, not the engine. AGPL gets you the engine; SciPL gets you the integration.

### Scenario E — The benevolent academic operator

A grad student deploys your tool as a public service so other students can experiment with it without installing anything. They modified it to add a simpler input format. They wrote a small UI.

- **Under AGPL**: §13 triggers. They post their fork on GitHub. Done.
- **Under SciPL N4**: §13 triggers. They post their fork *plus* the UI on GitHub. The marginal additional work is small if they were going to share their stuff anyway, and it actively helps the user (now the next person who wants to host this can copy the whole thing).

**Both work.** SciPL imposes slightly more work on the academic operator but produces more value for downstream users.

### Scenario F — The cloud-native deployment

A startup deploys your tool on AWS Lambda. They wrote no modifications to the tool itself. They have IAM roles, API Gateway configuration, and a small Lambda wrapper that invokes the tool. They store results in S3.

- **Under AGPL**: §13 doesn't trigger (no modification). Done. Nothing released.
- **Under SciPL N4**: §13 triggers (deployment-based trigger). Operator Source Code includes the Lambda wrapper, the API Gateway config, the IAM roles, the S3 schema. AWS Lambda itself is excluded by the carve-out (proprietary cloud service not under operator control).

**SciPL forces disclosure of operator-authored cloud config**, which is increasingly where the actual "secret sauce" of cloud-native services lives. AGPL doesn't reach it.

---

## 4. When AGPL is enough

For many projects, AGPL is the right answer. The honest list:

- **You don't expect host-and-hide deployments.** Your users are mostly individual researchers, small academic teams, and curious experimenters. Hosted commercial deployments aren't a meaningful threat for your project.
- **The value of your tool is the tool itself, not the integration around it.** A library, a numerical solver, a parser — places where the AGPL'd code *is* the thing of interest. AGPL §13 covers the relevant scope.
- **You want institutional adoption.** Your users are at universities and grant agencies that prefer (or require) OSI-approved licenses. AGPL clears that bar; SciPL won't.
- **You don't want to write a license.** Adopting AGPL today is zero work. Drafting SciPL is 10-20 hours plus 1-3 lawyer-review iterations plus lifetime stewardship.
- **You're philosophically aligned with the GPL/AGPL tradition** but don't have specific complaints about §13's holes.

For these cases, just use AGPL.

---

## 5. When AGPL is not enough — and SciPL adds value

The case for going beyond AGPL, in plain terms:

- **Your tool is an engine that other people will wrap.** Computational chemistry pipelines, genomic variant callers, ML inference services, simulation engines. The actual user-facing value will be built around your tool by operators who will not modify your tool itself. AGPL's modification trigger doesn't catch them.
- **The science is in the configuration and integration.** What gets cited in papers is "we ran the X-ServiceCo pipeline using your protocol." The pipeline is the science; your tool is one component. AGPL gets you the component released; SciPL gets you the pipeline released.
- **You expect cloud-native deployments.** Lambda, ECS, GKE, Azure Functions. The operator-authored config in these deployments *is* the "secret sauce" — Helm charts, Terraform, IaC scripts. AGPL doesn't reach any of it.
- **You see this as a values statement.** You want to be the spiritual successor to GPLv3 and AGPLv3. SciPL extends the network-reciprocity principle the FSF originally established but never fully developed. That's not a small thing; the GPL was itself an attempt to extend the BSD/MIT permissive tradition with a stronger reciprocity principle. SciPL is the analogous step beyond AGPL.

If those reasons fit your project, SciPL adds value over AGPL.

If they don't, just use AGPL.

---

## 6. The middle option — AGPL + a README

Worth naming explicitly: a third option that some projects choose.

**Adopt AGPL as the formal license.** Then in the project README, write something like:

> "This project is licensed under AGPLv3. The license requires source disclosure when you deploy a modified version as a network service.
>
> **The spirit of the license is broader than the letter.** If you deploy this software as a network service — modified or not — we ask that you also release the source for the surrounding stack: orchestration, integration, UIs, configuration. The AGPL §13 clause does not legally require this, but the values that motivate AGPL do.
>
> Specifically: please don't be the company that takes our open-source scientific tool, wraps it in a proprietary SaaS, and never gives anything back. That pattern is destructive to scientific reproducibility. We built this for the science community, not for resale.
>
> If you are doing something we would consider host-and-hide and you can't or won't comply with the spirit of the license, please contact us before deploying."

This gets you:

- AGPL's legal teeth where they apply.
- A clear moral statement of the broader values.
- An invitation to dialogue with operators who fall in the gap.
- Zero drafting work; immediate adoption.

What it doesn't get you:

- Legal coverage for the cases AGPL §13 doesn't reach. The README is moral suasion, not contract law.
- The "this license enforces our values" satisfaction.
- A precedent that other projects can adopt.

For many projects, this is the right level of effort. For yours — if the values are strong and you want a license that *legally* matches them — SciPL is the answer.

---

## 7. The framing for SciPL: spiritual successor

The right way to frame SciPL in its own preamble:

> SciPL is the spiritual successor to GPLv3 and Affero AGPLv3.
>
> GPLv3 (2007) extended the GPL family's strong copyleft to address the threats of its time: hardware lockdowns (Tivoization), software patents, DRM. It did not address the rise of SaaS, because that was understood to be a separate problem requiring a separate license.
>
> AGPLv3 (2007) was that separate license. Its §13 closed the loophole partially — but not fully. It only triggered on modification, and its disclosure obligation only reached the AGPL'd code itself, not the surrounding service stack. In the 19 years since AGPLv3, no further GPL-family license has addressed these gaps. The FSF, for institutional reasons documented in the SciPL design notes, has not been in a position to ship a successor.
>
> SciPL closes the gaps that AGPLv3 left open. It triggers on deployment, not just modification. It reaches the operator-authored service stack, not just the licensed Program. It does this with explicit carve-outs for non-derivative third-party software so that compliance is achievable in cloud-native deployments. It frames the obligation in user-rights terms: users of a service have the right to inspect what they are running.
>
> SciPL is not OSI-approved and is not GPL-compatible. These are the costs of taking the network-reciprocity principle seriously in 2026. SciPL accepts them deliberately.

This is the historically accurate framing. It positions SciPL not as a competitor to AGPL but as the next step in a tradition the FSF started but did not complete. That framing is harder to dismiss as a vanity license.

---

## 8. The decision matrix

| If your project is... | Use... |
|----------------------|--------|
| A library or tool that mostly gets used in-process or on the command line | AGPLv3 (or GPLv3 if you don't care about SaaS at all) |
| An engine that will be wrapped in proprietary SaaS pipelines | SciPL |
| Scientific software where reproducibility depends on inspecting the deployed pipeline | SciPL |
| A cloud-native service where the operator-authored config IS the value | SciPL |
| Something where institutional adoption (grant agencies, distros) is critical | AGPLv3 |
| Something you want to ship today with zero license drafting | AGPLv3 |
| Something where you want the values legally encoded, not just stated | SciPL |
| A first-time license adopter or a non-controversial topic | AGPLv3 |

Most projects, honestly, are AGPL projects. SciPL is for the specific case where AGPL's gaps actually hurt.

---

## 9. What SciPL needs that AGPL doesn't have

In drafting terms, SciPL is "AGPLv3 with three changes":

1. **Replace AGPL §13** with a deployment-trigger network-reciprocity clause that reaches operator-authored code constituting the distinctive functionality of the service. With cloud-native carve-outs.

2. **Add a definitions section** that introduces `Service`, `Operator`, `Operator Source Code`. AGPLv3 doesn't have these terms.

3. **Add a compatibility statement** acknowledging that SciPL is *not* GPL-compatible (because the broader §13 scope is a "further restriction" GPLv3 §10 forbids). AGPLv3 *is* GPL-compatible; SciPL is not. This is the cost of going beyond AGPL.

Plus a few smaller things:
- An informal-arrangements notice (the Marsyas-style commercial side).
- A preamble that frames SciPL as the spiritual successor to GPLv3 and AGPLv3, citing the AGPL drafting history honestly.
- A future-versions clause designating the licensor as steward.

That's it. Everything else is verbatim AGPLv3 boilerplate.

The actual license text would be perhaps 8-12 pages, of which 6-9 pages would be lifted directly from AGPLv3.

---

## 10. Recommendation

If after reading all of this you're still asking "do I really need SciPL or is AGPL enough?", here's the test:

> **Imagine that within a year of releasing your software, a company forks it, runs it unmodified behind a proprietary stack, and sells access. They cite your work on their landing page but never publish a line of their own code. They make $X million per year doing this and contribute nothing back.**
>
> Does that scenario fundamentally violate what you want for your work?

- **If yes**: SciPL. AGPL won't catch them.
- **If "annoying but acceptable"**: AGPL. Cheaper, simpler, better-supported.

Your stated values point clearly to "yes." But the test is yours to take honestly. AGPL is a respectable, full-featured copyleft license, and there is no shame in adopting it.
