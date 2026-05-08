# Prior-art licenses, ranked by relevance to SciPL

Each entry: what it does, what to copy, what to leave behind.

## Tier 1 — direct templates (after design simplification)

### AGPLv3 — the realistic base
- **Source**: <https://www.gnu.org/licenses/agpl-3.0.html>
- **What it does**: GPL with a network-deployment trigger (§13). OSI-approved, GPL-compatible, ships everywhere.
- **Copy**: most of it. The "Corresponding Source" framework, conveyance mechanics, patent grant, anti-tivoization, warranty disclaimer, termination — these are all standard and battle-tested. SciPL's value-add is in §13.
- **Leave behind**: §13's two known holes (only modifications trigger; only the AGPL'd code is in scope). SciPL replaces this section.
- **Verdict**: **the structural base of SciPL.** Whatever scope the network clause ends up at, the surrounding 90% of the license should be AGPL boilerplate.

### Marsyas — the operating model
- **Source**: <https://github.com/marsyas/marsyas>
- **What it does**: ships under plain GPLv2 with no published commercial license. Commercial inquiries (if any) are handled informally by the maintainer. 25+ years of operation on this minimal-paperwork basis.
- **Copy**: the entire posture. Don't write a commercial license document. Don't publish prices. Don't promise availability. Just ship the public license and a contact email.
- **Leave behind**: GPLv2's lack of any network clause. SciPL adds the network clause that Marsyas doesn't have.
- **Verdict**: **the operational model for SciPL's commercial side.** The license itself is silent on commercial arrangements; everything happens by direct contact with the author.

### Reciprocal Public License 1.5 (RPL)
- **Source**: <https://opensource.org/license/RPL-1.5>
- **What it does**: OSI-approved strong copyleft that triggers source disclosure on **deployment** (not just distribution), but only for code the licensee themselves wrote or modified.
- **Copy**: the deployment-trigger language. It closes AGPL §13 Hole 1 (unmodified deployments) without crossing the OSD line.
- **Leave behind**: the limited scope (licensee-authored only) is exactly what SciPL might want to expand on if going SSPL-broad.
- **Verdict**: **the OSI-approvable form of SciPL's network clause** if Path 2 is chosen. If Path 4 (hybrid) is chosen, RPL provides the trigger mechanic but the scope is broader.

### SSPL §13 — the model for SciPL's network clause if going broad
- **Source**: <https://www.mongodb.com/legal/licensing/server-side-public-license>
- **What it does**: AGPL §13 expanded to require disclosure of the entire service stack.
- **Copy**: the *intent* — exactly what SciPL wants. The list of service-stack components ("management software, user interfaces, APIs, automation, monitoring, backup, storage, hosting") is a useful drafting starting point, but needs explicit carve-outs (see `NETWORK-RECIPROCITY.md` §6 Strategy A).
- **Leave behind**: the framing ("MongoDB needs protection from AWS"). SciPL's framing is "scientific software needs protection from host-and-hide." Also leave behind the failure-to-handle-cloud-native-compliance problem — SciPL needs to handle that explicitly.
- **Verdict**: **the model for SciPL §5 if going SSPL-broad.** Borrow the structure; rewrite the definition to be coherent in 2026 cloud-native deployments.

## Tier 2 — strong influences, with caveats

### GPLv3
- **Source**: <https://www.gnu.org/licenses/gpl-3.0.html>
- **What it does**: the canonical strong copyleft. "Corresponding Source," "convey," patent grants, anti-tivoization.
- **Copy**: the boilerplate (warranty disclaimer, definitions, conveyance mechanics). The tone. (Mostly inherited via AGPLv3, which is GPLv3 + §13.)
- **Leave behind**: §7+§10 forbid the additional restrictions SciPL needs (the broader network clause). SciPL therefore is *not* a GPLv3 derivative. Borrow the mechanics; don't claim the lineage.
- **Verdict**: the drafting tradition SciPL inherits but cannot legally extend.

### Cryptographic Autonomy License (CAL-1.0)
- **Source**: <https://opensource.org/license/cal-1-0>
- **What it does**: OSI-approved strong copyleft + obligation to provide users their own data and cryptographic keys.
- **Relevance to SciPL**: precedent for OSI approving *novel* network-aware copyleft when framed in **user-rights terms**. The OSI bar is not "no novelty" but "no commercial discrimination." CAL stays on the right side of that line by framing the obligation as user empowerment.
- **Copy**: the framing strategy. SciPL's network clause can be framed similarly: "users of the service have the right to inspect what they are running."
- **Leave behind**: CAL's specific cryptographic-key mechanics — they're not relevant to general scientific software.
- **Verdict**: instructive precedent for what survives OSI review (when scope-permitted).

## Tier 3 — useful contrasts

### Functional Source License (FSL) — Sentry
- **Source**: <https://fsl.software/>
- **What it does**: source-available with a 2-year fixed transition to Apache-2.0 or MIT. "Any use that does not compete with the licensor."
- **Relevance to SciPL**: FSL's "Fair Source" framing has community traction. If SciPL adopts a sunset clause (e.g., "after 5 years, the version becomes Apache-2.0"), it could call itself "Fair Source" too. Worth considering as a community-trust mechanism analogous to KDE's Free Qt Foundation.
- **Verdict**: optional add-on. Open question for the author (see `QUESTIONS.md`).

### Business Source License 1.1 (BUSL)
- **Source**: <https://mariadb.com/bsl11/>
- **What it does**: source-available with a configurable Change Date (max 4 years) and Change License (must be GPL-compatible).
- **Relevance to SciPL**: another sunset-clause precedent. Used by HashiCorp, MariaDB, CockroachDB. More flexible than FSL but heavier on configuration.
- **Verdict**: a possible structural model if SciPL wants a sunset.

### Cryptographic Autonomy License (CAL-1.0)
- **Source**: <https://opensource.org/license/cal-1-0>
- **What it does**: OSI-approved strong copyleft + obligation to provide users their own data and cryptographic keys.
- **Relevance to SciPL**: precedent for OSI approving novel network-aware copyleft *when framed in user-rights terms*. Demonstrates that the OSI bar is not "no novelty" but "no commercial discrimination." Bruce Perens resigned over CAL but it was still approved.
- **Verdict**: instructive precedent for what *can* survive OSI review.

### Commons Clause
- **Source**: <https://commonsclause.com/>
- **What it does**: a "no Sell" rider bolted onto an OSS license.
- **Relevance to SciPL**: cautionary tale. The Redis Labs adoption in 2018 generated severe backlash; Redis later abandoned it. Heather Meeker drafted it; even she has acknowledged the community reception.
- **Verdict**: shows how *not* to land a commercial-restriction license. SciPL must be drafted as a coherent license, not a rider, and must be marketed honestly as source-available rather than as "open source with a small caveat."

### Elastic License v2 (ELv2)
- **Source**: <https://www.elastic.co/licensing/elastic-license>
- **What it does**: three prohibitions (no SaaS resale, no key-circumvention, no notice removal); otherwise permissive source-available.
- **Relevance to SciPL**: another cautionary tale and another precedent. ELv2 is narrower tha SciPL wants (no copyleft, no academic exemption explicitly). Useful as a contrast that shows SciPL is doing more, not less.
- **Verdict**: not a direct template.

## Tier 4 — historical and adjacent

### Sleepycat Public License (Berkeley DB, 1996)
- The original "copyleft + commercial buyout" model. Mostly historical interest.

### MySQL FOSS License Exception
- Worth studying for how a single-copyright-holder dual-license commercial offering is structured.
- <https://www.mysql.com/about/legal/licensing/foss-exception/>

### KDE Free Qt Foundation contract
- A community-trust mechanism: contractual sunset to BSD if Qt Company stops developing the open version. Worth replicating as a separate document for SciPL projects.
- <https://kde.org/community/whatiskde/kdefreeqtfoundation/>

### Marsyas (the author's reference, now promoted to Tier 1)
- See Tier 1 above. Promoted because the SciPL design now leans heavily on the Marsyas operating model.

### CC BY-NC 4.0 (and CC's 2009 "Defining Noncommercial" study)
- <https://creativecommons.org/licenses/by-nc/4.0/legalcode>
- <https://mirrors.creativecommons.org/defining-noncommercial/Defining_Noncommercial_fullreport.pdf>
- Shows that "noncommercial" definitions in the wild produce massive disagreement among reusers. Read before drafting SciPL's commercial/noncommercial line.

### JSON License
- <https://www.json.org/license.html>
- The "shall be used for Good, not Evil" cautionary tale. Even *jokey* novel restrictions impose two decades of corporate legal pain on downstream users. SciPL's restriction is more substantive but the lesson generalizes: every novel clause is a friction tax on every downstream legal review.

## What this implies for SciPL drafting (after the simplification)

SciPL is now the union of three precedents:

```
SciPL = AGPLv3                 (boilerplate, conveyance, copyleft, patent grant, tone)
    + SSPL §13 or RPL trigger  (network-reciprocity scope, depending on chosen path)
    + Marsyas operating model   (informal commercial side, no published commercial license)
```

with the further options of:

- **Sunset clause** (BUSL/FSL-style) for a long-term openness signal,
- **CLA** (Apache ICLA-style) — *optional*, only if outside contributions become a significant portion of the codebase,
- **OSI-narrow option**: RPL-style scoping for the network clause (Path 2 in `QUESTIONS.md`) instead of SSPL-style (Path 4).

The author's expressed values (scientific transparency, anti-host-and-hide) still point toward the SSPL-broad version. But the simplification has removed *most* of the cost: no commercial license document to draft, no academic exemption to debate, no CLA infrastructure to maintain. What's left is just the network clause. The cost of going broad is still OSI-rejection and the SSPL-style reception, but the upfront drafting work is much smaller. See `QUESTIONS.md`.
