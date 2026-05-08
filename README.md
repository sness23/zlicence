# Science Public Licence (SciPL)

A draft license for software where **scientific transparency** is non-negotiable.

> **Status:** Draft text exists, but SciPL is not publication-ready. This directory holds the draft licence, research, design notes, and clarifying questions. Do not use SciPL for real software until practising software-licensing counsel has reviewed and revised it.

## What SciPL is trying to do

1. **Strong source-available copyleft, GPLv3/AGPLv3-style** — modifications must be released under the same terms.
2. **Stronger network reciprocity than AGPL** — if you run SciPL software as a web service, you must release the source for *the entire web service stack you operate*, not just the SciPL'd parts. This closes what the author considers a deeply harmful pattern: hiding implementations of (especially scientific) software behind a server to keep them effectively proprietary. See `NETWORK-RECIPROCITY.md`.
3. **Same public terms for everyone** — the public license treats everyone the same: students, researchers, universities, hobbyists, and companies are all welcome to use SciPL software, *as long as they comply with copyleft and network reciprocity*.
4. **Informal commercial side, like Marsyas** — if a company can't comply with the public license (e.g., needs to ship SciPL software in a closed product, or operate a hosted version without releasing the stack), they contact the author directly to negotiate a commercial license. There is no published commercial-license document; commercial arrangements are case-by-case and informal.

This is a simpler design than the original sketch (which had mandatory paid commercial use). Dropping mandatory paid commercial removes one OSD violation; the network clause keeps the other. SciPL is therefore still source-available, not OSI "open source" — but for a single, more defensible reason: it asks SaaS operators to release their stack.

## What you'll find in this directory

| File | Purpose |
|------|---------|
| `README.md` | This file — orientation. |
| `RATIONALE.md` | Why this license exists. The author's values and the failure modes SciPL is reacting to. |
| `NETWORK-RECIPROCITY.md` | The state of the art in network-reciprocity / anti-host-and-hide licenses. AGPL, SSPL, RPL, CAL — what they do, where they fail, where SciPL would land. **Read this first if you want the substance.** |
| `FSF-AGPL-HISTORY.md` | Why the FSF never shipped a GPLv4 that closed the SaaS loophole. The AGPL drafting history, the institutional decay of the FSF, why corporate America bans GPL/AGPL, and what a "GPLv4" would actually look like (it's basically SciPL). |
| `WHY-NOT-AGPL.md` | The honest comparison: what AGPL gives you, what its two §13 holes are, concrete scenarios where each license catches or misses, and when AGPL is genuinely sufficient. The decision-grade doc. |
| `SciPL-1.0-DRAFT.md` | **The actual licence text**, in draft form. Includes drafting notes, the preamble, the full §13 network-reciprocity clause, all sections, and an appendix of drafting commentary. Must be lawyer-reviewed before publication. |
| `DECISIONS.md` | Chronological log of design decisions: what was decided, when, and why. The single source of truth for SciPL's substantive choices. Read this if a doc anywhere in this directory seems to contradict another doc. |
| `RESEARCH.md` | Comprehensive research report on the existing license landscape (GPL, AGPL, SSPL, PolyForm, Prosperity, BUSL, FSL, Commons Clause, etc.) and how SciPL relates. |
| `PRECEDENTS.md` | Specific prior-art licenses worth studying, with what to copy and what to avoid. |
| `DESIGN.md` | Design decisions and trade-offs — what SciPL must do, what it must not do, what's still open. |
| `CRITIQUE.md` | Honest, hostile critique of the SciPL design from a free-software-lawyer perspective. |
| `NAMING.md` | Naming considerations: "SciPL" / "Science Public Licence" availability, SPDX identifier issues. |
| `QUESTIONS.md` | Clarifying questions the author needs to answer before drafting the license text. |
| `DRAFT-OUTLINE.md` | Skeleton outline for the license document. Not the license itself yet. |

## Honest framing up front

SciPL is **not OSI "open source"** because of the network-reciprocity clause (the SSPL §13-style stack disclosure). The OSI rejected SSPL in 2019 on OSD #6 grounds. SciPL inherits that rejection. SciPL is source-available copyleft software: anyone can use, modify, and redistribute it under the licence terms, and the network clause asks SaaS operators to publish their stack.

The author's view: the OSS movement's "no field-of-endeavor restriction" rule, while a good default, has produced a world where scientific software is systematically captured into proprietary SaaS pipelines that cannot be inspected. SciPL exists because one author wants to release work in a way that cannot support that pattern.

The commercial side is **informal, like Marsyas**: any company that finds the network clause incompatible with their product can contact the author directly and negotiate. There is no published commercial license. There is no mandatory payment. There is just "if you can't comply with the public license, talk to me and we'll figure it out."

## Status

**Draft complete.** `SciPL-1.0-DRAFT.md` exists. Direction settled: N4 (SSPL-broad with cloud-native carve-outs and CAL-style user-rights framing). See `DECISIONS.md` for the resolved-questions log.

**Next step:** lawyer review of `SciPL-1.0-DRAFT.md`, especially §13, §14, §15. Candidates: SFLC, Heather Meeker, Kyle Mitchell.

After lawyer review and revision, the draft becomes SciPL-1.0. Then SPDX identifier submission, then adoption on a first reference project.
