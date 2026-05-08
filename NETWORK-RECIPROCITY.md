# Network Reciprocity — The State of the Art

This is the explainer for the part of SciPL you actually care about: the clause that says "if you run this software as a service, you have to release your code too." It walks through what AGPL does, why it's not enough, what SSPL tried to do, why SSPL got rejected, and what the alternatives look like.

---

## 1. The host-and-hide problem in concrete terms

Imagine you write a piece of scientific software — say, a protein-ligand docking pipeline. You release it under MIT or Apache 2.0. Within a year:

1. A company forks it.
2. They wrap it in a proprietary REST API.
3. They add a billing layer, a web UI, an authentication system, a workflow engine, and some "secret sauce" preprocessing.
4. They sell access to it as `dock-as-a-service.com`, $5K/month per user.
5. They never publish anything. Your name is on the dependency list of their public marketing page, but the actual *thing the customer interacts with* is a black box.

You've achieved nothing. The science isn't reproducible (the secret-sauce preprocessing might silently change between papers). Your users don't know what they're actually running. And the company is profiting from your work without any obligation to give back.

This is the **host-and-hide pattern**, and it's the modal way scientific software gets monetized in 2026. Permissive licenses (MIT, Apache, BSD) make it trivially legal. Most scientific software is permissively licensed.

So: you switch to GPL. Now distributing your software requires distributing the source. Problem solved?

No. GPL only triggers on **distribution**, and a SaaS operator never distributes the software — they just *run* it. You don't get a copy of `dock-as-a-service.com`'s server binaries; you get HTTP responses. There's no distribution event, so GPL's source-disclosure obligation never fires. This is called **the SaaS loophole** or **the ASP loophole** (ASP = Application Service Provider, the 1990s term for SaaS).

The whole point of network-reciprocity licenses is to close this loophole.

---

## 2. AGPL — the first attempt

The Affero General Public License (AGPL), most recently AGPLv3 (2007), is the FSF's answer. It is GPLv3 plus one extra clause: **§13**.

### AGPL §13 verbatim

> "Notwithstanding any other provision of this License, if you modify the Program, your modified version must prominently offer all users interacting with it remotely through a computer network (if your version supports such interaction) an opportunity to receive the Corresponding Source of your version by providing access to the Corresponding Source from a network server at no charge, through some standard or customary means of facilitating copying of software."

In plain English:

> "If you modify this software and let users use the modified version over a network, you have to give those users a way to download the source of your modified version, free, on a public server."

This sounds like it should solve the problem. In practice, it has **two gaping holes** that everyone in the field knows about.

### Hole 1 — Only triggers if you *modify* the program

Read §13 carefully. It says "if you modify the Program." Running an *unmodified* AGPL program as a service does **not** trigger §13.

So: a company can take your AGPL'd docking software, deploy it unmodified, and wrap it in their own proprietary orchestration / API / billing layer. The unmodified docking program is doing the science; the proprietary wrapper is doing the gatekeeping. Nothing about §13 is triggered, because no modifications were made to the AGPL'd Program itself.

This is the more important of the two gaps. Most cloud-hosted versions of open-source software are deployed unmodified — modifications happen in *adjacent* code, not in the upstream tree.

### Hole 2 — Scope is only the AGPL'd work itself

Even when §13 *does* trigger, the obligation is only to release the Corresponding Source for **the AGPL'd Program**. Not the orchestration layer. Not the data pipeline. Not the model-serving glue. Not the API gateway. Not the authentication system. Not the proprietary preprocessing.

The Corresponding Source of "an AGPL docking engine with a tiny bug fix" is "an AGPL docking engine with a tiny bug fix." The surrounding 90% of the actual service is untouched.

This is the gap that matters for scientific reproducibility. The science isn't in the docking engine — that part is open. The science is in the *configuration*, the *preprocessing*, the *data integration*, the *post-hoc filters*. AGPL §13 doesn't reach any of that.

### Other known AGPL §13 gaps

Kyle Mitchell's "Reading AGPL" essay (https://writing.kemitchell.com/2021/01/24/Reading-AGPL) walks through more:

- "Modifier" vs "operator" separation — the entity that modifies is required to *offer* the source, but if you separate corporate entities (the modifier company doesn't deploy; the deployer company doesn't modify), the obligations break down.
- "Interacting with users remotely" is undefined and probably doesn't cover backend microservices behind an API gateway.
- "The Program supports such interaction" carve-out — if the modified version doesn't *itself* support network interaction (e.g., the modification just adds a CLI flag), §13 doesn't fire even if the program is part of a larger network service.

### Verdict on AGPL

AGPL is the strongest network-reciprocity license that the FOSS mainstream considers safe. It's OSI-approved. It's GPL-compatible. Major distros ship it. But it does *not* close the host-and-hide loophole — it just makes it slightly more expensive to exploit.

If your concern is "I don't want my code ever supporting host-and-hide," AGPL is necessary but not sufficient.

---

## 3. SSPL — the most aggressive attempt

The **Server Side Public License (SSPL)** was MongoDB's response in 2018. It's AGPL with a bigger §13. The core idea: if you're going to run the software as a service, you have to release the *entire service*.

### SSPL §13 — what it actually says

The SSPL replaces AGPL's §13 with this (paraphrased; full text at https://www.mongodb.com/legal/licensing/server-side-public-license):

> "If you make the functionality of the Program or a modified version available to third parties as a service, you must make the **Service Source Code** available via network download to everyone at no charge, under the terms of this License."

And then it defines **Service Source Code**:

> "the Corresponding Source for the Program or the modified version, and the Corresponding Source for **all programs that you use to make the Program or modified version available as a service**, including, without limitation, **management software, user interfaces, application program interfaces, automation software, monitoring software, backup software, storage software and hosting software**, all such that a user could run an instance of the service using the Service Source Code you make available."

This is the clause that does what you want. It plugs both AGPL holes:

- **Hole 1 fixed**: triggers on "making available as a service," whether modified or not.
- **Hole 2 fixed**: the obligation reaches the entire stack you operate, not just the SSPL'd code.

If a company SSPL'd the dock-as-a-service example: they'd have to release the docking engine *and* the orchestration *and* the API *and* the billing *and* the monitoring *and* the auth *and* the proprietary preprocessing. The whole thing. Sufficient that someone else could run their own copy of the service from the released source.

This is, in spirit, the strongest possible network reciprocity. It's also why SSPL got rejected.

### Why SSPL was rejected by the OSI

MongoDB submitted SSPL v1 to the OSI in October 2018 and SSPL v2 in March 2019. Both were withdrawn before approval. In January 2021 (after Elastic switched to a similar non-OSI license), the OSI publicly stated that SSPL is **not** an open source license.

The objections clustered around three points:

**(a) Discrimination against the field of running services (OSD #6).** Bruce Perens (OSI co-founder): SSPL §13 "encumbers entirely separate programs which are simply used together with the licensed program." A SaaS operator is being asked to release software that is not derivative of MongoDB. That, OSI argued, is discrimination against the *field* of operating SaaS — a forbidden field-of-endeavor restriction.

**(b) Exceeding the proper scope of copyright.** Copyright gives you control over derivative works. SSPL's "all programs you use to make this available as a service" reaches programs that are *not* derivative — they are merely co-deployed. Some commentators argued that SSPL's reach beyond derivative works isn't even legally enforceable (you can't condition a copyright license on disclosure of work the copyright doesn't cover).

**(c) Process objections.** Bradley Kuhn pointed out that MongoDB hadn't engaged in any public drafting process before pushing SSPL into OSI review. Heather Meeker had drafted it in private for MongoDB.

### How SSPL has fared in practice

- **Distros**: Debian and Fedora refuse to ship SSPL software. So MongoDB stopped being in their official repos. Same fate awaits any SSPL-style license.
- **Cloud providers**: AWS forked MongoDB pre-SSPL into DocumentDB and continues offering it. The fork is permissive (Apache-2.0). SSPL didn't actually stop the cloud-provider competition it was designed to stop.
- **Adoption**: very few projects beyond MongoDB use SSPL. Elastic considered it (2021) but ended up creating ELv2 (a different non-OSI license) instead. Redis flirted with it (2024) and then partly walked back.
- **Reception**: SSPL is widely viewed as a license that companies adopt when they want anti-competitive protection while still being seen as "open." That framing has poisoned its reputation in the FOSS community, regardless of whether individual companies' motives are sympathetic.

### Verdict on SSPL

SSPL **does** what the author of SciPL wants. It is **also** dead-letter in most of the FOSS ecosystem. If SciPL adopts SSPL §13 verbatim, expect:

- OSI rejection if submitted (already true regardless).
- Default exclusion from major Linux distros.
- Corporate legal review treating SciPL'd dependencies as radioactive.
- A reputation problem inherited from MongoDB regardless of SciPL's different intent.

SciPL's framing — "scientific transparency, not anti-AWS competition" — is sympathetic and may soften some of the reception, but it won't eliminate it. The technical clause is the same.

---

## 4. RPL — the OSI-approved alternative

The **Reciprocal Public License (RPL)**, currently RPL-1.5 (2007), is **OSI-approved** and does something interesting that's worth understanding.

### RPL's network mechanism

RPL replaces "distribution" as the trigger with **"deployment"**. If you deploy the RPL'd software anywhere — internal or external, modified or unmodified — you have a source-disclosure obligation.

This sounds stronger than AGPL, and in one sense it is: it triggers on unmodified deployment (Hole 1 closed). It also triggers on internal-only deployment, not just service-to-third-parties.

But RPL is **narrower than SSPL** in scope. The obligation is to release the source for **the RPL'd Program plus your modifications and direct extensions**. It does *not* reach the surrounding stack you happen to deploy alongside the RPL'd program.

In other words: RPL closes Hole 1 (unmodified deployments) but leaves Hole 2 (surrounding stack) open. It's halfway between AGPL and SSPL.

And — critically — it survived OSI review. The OSI accepted "deployment trigger" as a stronger-than-AGPL but still-open-source mechanism, *because* RPL stays scoped to derivative works (the RPL'd program plus what you wrote against it).

### What RPL teaches us

RPL is the proof that the OSI *can* approve novel network-aware copyleft, **as long as you stay within the scope of derivative works**. The line OSI draws is at "you must release software that wasn't derived from the licensed work." Stay on the derivative side of that line, and they'll approve you. Cross it (as SSPL does), and they won't.

For SciPL: if SciPL adopts an RPL-style deployment trigger but keeps the obligation scoped to "the Program plus what you author against it," SciPL could plausibly be OSI-approved. If SciPL adopts SSPL-style scope ("the entire service stack"), it cannot.

This is the Path 2 vs Path 1 fork from earlier in the docs. RPL is the Path 2 anchor.

---

## 5. CAL — the other OSI-approved network license

The **Cryptographic Autonomy License (CAL-1.0)** was OSI-approved in February 2020 after a contentious 12-month review. (Bruce Perens resigned from the OSI board in protest, citing concerns about CAL's complexity and reach.)

### What CAL does

CAL is a strong-copyleft network license aimed at distributed-application use cases (cryptocurrencies, decentralized apps). It has:

- AGPL-style network reciprocity for the licensed program.
- A novel additional obligation: you must give users access to **their own data** and **the cryptographic keys/seeds** they need to use the data independently of you.

The "user-autonomy" framing is what got it OSI-approved despite Perens's objections. The OSI accepted that empowering users — rather than restricting operators — is on the right side of the OSD line, even when the empowering is novel and reaches beyond classical copyright.

### What CAL teaches us

CAL is the precedent for OSI approving a *novel* network-aware copyleft when it's framed in **user-rights terms**, not **commercial-restriction terms**. SSPL's framing is operator-restriction; CAL's framing is user-empowerment. Same level of mechanical complexity, opposite reception.

For SciPL: if there's a way to frame the network reciprocity as "users of the service have the right to inspect what they're using" rather than "operators of the service must release their stack," that framing might survive review better. Whether the *obligation* is identical doesn't matter as much as the *framing* — but you have to mean it, not just rebrand it.

This is also a reminder that the OSI's bar isn't "no novelty." The bar is "no commercial discrimination." CAL is novel and got approved because it stayed on the right side of that line.

---

## 6. The "Service Source Code" definition problem

This is the single hardest technical problem in drafting a stronger-than-AGPL network clause. SSPL hand-waves it; RPL sidesteps it. SciPL has to confront it.

The question: when you say "the entire service stack," what counts? Concretely:

| Layer | Is the operator obligated to release? |
|-------|---------------------------------------|
| The SciPL'd program itself | Yes, obviously. |
| Modifications to the SciPL'd program | Yes (by all licenses). |
| Direct extensions / wrappers around the SciPL'd program | Yes under RPL+, debatable under AGPL. |
| Application code that calls the SciPL'd program | SSPL says yes; RPL says only if you authored it as a wrapper. |
| Authentication, authorization, billing | SSPL says yes; AGPL/RPL no. |
| Helm charts, Terraform, deployment configs | SSPL says yes; AGPL/RPL no. |
| The Linux kernel | SSPL technically says yes; nobody actually thinks SSPL §13 reaches the kernel; you could not comply. |
| Language runtimes (CPython, JVM, V8) | Same as kernel. Probably exempted by "general-purpose" carve-outs. |
| Generic third-party services (Postgres, Redis, Kafka) | Same. |
| Proprietary cloud-provider services (AWS Lambda, Snowflake, BigQuery) | The operator *cannot* release these — they're not the operator's. SSPL is incoherent here. |

SSPL's drafting just says "all programs that you use to make the Program available as a service." That works as a slogan and breaks as an enforceable rule. Compliance is impossible in any cloud-native deployment because the operator can't release proprietary cloud services.

Three drafting strategies for SciPL:

### Strategy A — Functional, with carve-outs

Define "Service Source Code" as everything functionally needed to run an instance of the service, **except**:

- Operating system kernels and first-party utilities.
- Programming language runtimes and standard libraries.
- General-purpose third-party software used as-is, unmodified, and obtained under another license.
- Proprietary cloud-provider services not under the operator's control.

This is the SSPL approach with the obvious absurdities patched. Still broad. Compliance requires releasing application code, deployment configs, custom databases, custom orchestration, etc. — but not the kernel and not AWS Lambda.

### Strategy B — Layered

Define explicit "above the line" and "below the line" categories:

- **Above the line (must release)**: code you wrote, code you modified, deployment configs you authored, orchestration you authored, application logic, business logic, "secret sauce" preprocessing.
- **Below the line (don't have to release)**: third-party software used unmodified, infrastructure provided by others, generic platform services.

More predictable, but the line itself becomes the loophole — operators will try to reclassify their custom code as "infrastructure" to escape disclosure.

### Strategy C — Reciprocal (RPL-style)

Don't try to reach the whole stack. Just require disclosure of:

- The licensed Program.
- All modifications you made.
- All code you authored that links to or directly extends the Program.

This is RPL's approach. Narrower. Cleaner to comply with. Doesn't actually close host-and-hide — a clever operator writes their secret sauce as a *separate* program that talks to the licensed Program over IPC, and they're done.

### What this means for SciPL

If SciPL wants the SSPL outcome (close host-and-hide), it needs Strategy A or B. The drafting work is significant — the carve-outs need real lawyer attention to be coherent. Without that, you ship something that everyone agrees is incoherent, and de-facto enforcement converges on Strategy C anyway.

If SciPL accepts Strategy C, it's basically RPL with a different preamble. Could be OSI-approvable. Doesn't actually do what the author originally said they wanted.

---

## 7. Cloud-native compliance issues — concrete examples

Beyond the drafting question, there are practical compliance issues that any SSPL-style clause faces in 2026:

**Example 1 — AWS Lambda deployment.** Operator runs SciPL'd software in a Lambda function. They have:

- Their function code.
- Lambda's runtime environment (proprietary, AWS-only).
- The IAM roles, API Gateway, Lambda triggers (configurable but AWS-proprietary).
- The S3 buckets / DynamoDB tables holding state.

What does the operator have to release? Their function code, yes. Their CloudFormation / Terraform, presumably. AWS Lambda's runtime — they can't release it; it's not theirs. So is the operator non-compliant? Under a strict SSPL reading, possibly. Under a sensible carve-out, no.

**Example 2 — Kubernetes deployment with a service mesh.** Operator runs SciPL'd software in a Kubernetes pod, behind Istio, behind an Envoy proxy, behind an Application Load Balancer. Containers are built from a public base image with the operator's application code added. What's "Service Source Code"?

- Operator's application code: yes.
- Operator's Helm charts and Kustomize overlays: yes.
- The base image's contents: maybe — it's third-party, but the operator chose it.
- Kubernetes itself: no, third-party.
- Istio config: yes (operator-authored).
- Istio source: no (third-party).

Even the *clear* answers are ambiguous. The boundary between "operator-authored" and "operator-configured-third-party" is blurry.

**Example 3 — Proprietary databases as a dependency.** Operator deploys SciPL'd software talking to Snowflake. The schema, SQL, and integration code are operator-authored. Snowflake itself is proprietary and entirely outside the operator's control.

A strict SSPL reading would say "the schema and SQL must be released" (operator-authored) and "Snowflake doesn't have to be" (not the operator's). A naive reading might claim Snowflake has to be released. The naive reading is incoherent.

**The point:** any SSPL-style clause needs to be drafted with these scenarios in mind. SSPL §13 wasn't, which is a major reason for its bad reputation.

---

## 8. State of the art — summary table

| License | OSI? | Trigger | Scope of obligation | Notes |
|---------|------|---------|---------------------|-------|
| GPLv3 | Yes | Distribution only | The licensed work + derivatives | The original strong copyleft. Has the SaaS loophole. |
| LGPLv3 | Yes | Distribution only | The licensed library only | Weakened GPL — proprietary apps can link. |
| AGPLv3 | Yes | Network interaction (modified only) | The licensed work only | Closes some SaaS loophole; has the two known holes. |
| RPL-1.5 | Yes | Deployment (any) | The licensed work + your modifications + direct extensions | Closes Hole 1, leaves Hole 2 open. |
| CAL-1.0 | Yes | Network interaction + user data access | The licensed work + user-data/key access | Frames in user-rights terms; OSI-approved on that basis. |
| SSPL-1.0 | **No** | Service availability | The entire service stack | The "release everything" license. Rejected by OSI. |
| ELv2 | No | N/A — outright SaaS prohibition | N/A | "You may not offer this as a service." Source-available, not copyleft. |
| BUSL-1.1 | No | Configurable Additional Use Grant | Whatever the licensor specifies | Sunsets to a permissive license after 2-4 years. |
| FSL | No | "Use that does not compete with licensor" | Same | Sunsets to MIT/Apache-2.0 after 2 years. |
| Commons Clause | No (rider) | "Sell" the software | N/A — outright restriction | Bolts onto an OSS license; turns it non-OSS. |

The state of the art has roughly four clusters:

1. **Classical copyleft (GPL/LGPL)**: Distribution-trigger only. Doesn't try to address SaaS.
2. **Network copyleft within OSI norms (AGPL/RPL/CAL)**: Various network triggers, all scoped to derivative works. OSI-approved. Has the holes.
3. **Source-available with no-compete (BUSL/FSL/ELv2)**: Skip copyleft entirely; just prohibit competitive SaaS. Non-OSI by design.
4. **Source-available with stack disclosure (SSPL)**: Try to extend copyleft past derivative works. Non-OSI by design. Few adopters beyond MongoDB.

There is no current OSI-approved license that closes both AGPL holes. There is no current license at all that closes both AGPL holes *and* enjoys widespread acceptance.

---

## 9. Where SciPL would land

Given everything above, the realistic options for SciPL's network clause are:

### Option N1 — Adopt AGPL §13 verbatim
Equivalent to using AGPL itself. The two known holes remain. Not really a new license at this point.

### Option N2 — RPL-style deployment trigger, scoped to licensee-authored code
Closes Hole 1. Leaves Hole 2 open. OSI-approvable in principle (RPL-1.5 is approved). Cleaner to comply with. **The author's "I want to close host-and-hide" goal is only partly achieved** — operators can still wrap unmodified SciPL software in a proprietary stack and just decline to author anything against the licensed Program directly.

### Option N3 — SSPL-style stack disclosure
Genuinely closes host-and-hide (Strategy A or B from §6). Not OSI-approvable (it's the SSPL clause). Inherits SSPL reception. Drafting is hard — needs lawyer review to handle cloud-native compliance coherently.

### Option N4 — Hybrid (recommended)

Adopt RPL-style deployment trigger, *plus* a clarified version of SSPL's stack-disclosure clause with explicit carve-outs for OS/runtime/third-party-infrastructure/proprietary-cloud-services. Frame the obligation in **scientific-transparency** terms ("users of the service have the right to inspect what they're using"), echoing CAL's framing strategy.

Concretely, SciPL §X would read something like (placeholder draft):

> "If you deploy the Program (modified or unmodified) such that any third party can interact with it over a network, you must make available, under this License, the **Operator Source Code**: the source code for the Program, your modifications, and any code you have authored, configured, or operate that constitutes the distinctive functionality of the resulting service, sufficient that a third party could run an instance of the service from the released source.
>
> Operator Source Code does not include: operating systems, programming language runtimes and standard libraries, general-purpose third-party software used unmodified under another license, and proprietary services provided by third parties that are not under your control.
>
> This obligation reflects the principle that users of scientific software have the right to inspect what they are running."

This is **not** OSI-approvable (the carve-outs aren't enough; the obligation still reaches non-derivative works). But:

- It's coherent (compliance is possible).
- The carve-outs make it less hostile than SSPL.
- The framing makes it more sympathetic than SSPL.
- The Marsyas-style informal commercial side means companies who can't comply have a clear "email me" off-ramp.

This is what I'd recommend writing if you're going to write SciPL. It's Path 2-refined from the earlier plan, leaning toward Path 1 framing.

### Verdict for the author

The honest summary:

- **If you want the maximum protection** ("nobody hides scientific software behind a server, ever") → Option N4. Accept non-OSI status. Write the license. 2-4 months drafting.
- **If you want OSI status** → Option N2. Accept the residual host-and-hide risk for unmodified deployments wrapped in proprietary stacks. 2-4 months drafting.
- **If you want to ship today and accept AGPL's holes as good-enough** → Option N1, which means just using AGPL. Zero drafting.
- **If you want middle-ground with no drafting** → AGPL today; revisit in a year if you see real host-and-hide damage.

The author's stated values point to N4. The pragmatic question is whether it's worth the months of drafting work for a single-author scientific project — or whether AGPL today + an angry README is enough.

---

## 10. Further reading

- AGPLv3 text: https://www.gnu.org/licenses/agpl-3.0.html
- SSPL text: https://www.mongodb.com/legal/licensing/server-side-public-license
- RPL-1.5 text: https://opensource.org/license/RPL-1.5
- CAL-1.0 text: https://opensource.org/license/cal-1-0
- Kyle Mitchell, "Reading AGPL": https://writing.kemitchell.com/2021/01/24/Reading-AGPL
- Kyle Mitchell, "SSPL Was Not Commons Clause": https://writing.kemitchell.com/2019/06/13/SSPL-Not-Commons-Clause.html
- Bruce Perens on SSPL (license-review, Mar 2019): https://lists.opensource.org/pipermail/license-review_lists.opensource.org/2019-March/003989.html
- OSI on SSPL not being open source: https://blog.opensource.org/the-sspl-is-not-an-open-source-license/
- LWN on Bruce Perens leaving OSI over CAL: https://lwn.net/Articles/810185/
