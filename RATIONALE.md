# Rationale — why SciPL exists

This document captures the author's motivation for SciPL, in their own framing. Other docs in this directory critique these positions; this one states them directly.

## The core complaint: host-and-hide

A growing pattern in scientific and general software:

1. Take open-source code (often built with grant funding or volunteer labor).
2. Wrap it behind a web service or API.
3. Charge for access. Never publish the surrounding implementation.
4. Cite the open dependency in marketing while keeping the operational layer — the part that actually does the science — proprietary.

The AGPL was supposed to address this. It does not, in practice:

- AGPL §13 only triggers on **modifications** to the AGPL'd program. An unmodified deployment behind a proprietary stack escapes the obligation entirely.
- AGPL §13 only requires source for **the AGPL'd work itself**. The orchestration, the data pipeline, the model-serving glue, the API gateway, the auth layer, the workflow engine — none of it has to be released. That is *exactly* where the science actually lives in modern systems.

The result is that AGPL'd scientific tools end up doing the same job as MIT'd ones: they get absorbed into closed pipelines, the closed pipelines never get audited, and the science those pipelines produce is unreproducible.

## Why scientific software is special (in the author's view)

Scientific software is a public-knowledge artifact. When a paper says "we used method M to obtain result R," and M is implemented by software that nobody outside the lab can read, the paper is not falsifiable — it is a press release with citations. Worse, when M is run as a hosted service whose internals change quietly between paper submissions, the chain of replication breaks invisibly.

This is not a hypothetical. It is the modal pattern in:

- Computational drug discovery pipelines.
- Genomic variant-calling SaaS.
- ML-driven materials prediction services.
- "Reproducibility" platforms whose own reproducibility is opaque.
- Cloud-hosted statistical / bioinformatics services.

The author's position: **a license that lets scientific software be hidden behind a server is not adequate for scientific software.** AGPL is not adequate. MIT and Apache are not adequate. SciPL exists because the author wants to release work in a way that *cannot* support host-and-hide, no matter how clever the operational layer is.

## Why an informal commercial side, like Marsyas

The author's instinct, after thinking it through, is that **mandatory paid commercial use is overkill for a single-author scientific project.** It introduces:

- Months of additional license drafting work.
- Edge-case definitions ("what is a for-profit user?") that will be debated for years.
- The OSD #5/#6 violation that prevents OSI approval.
- Compliance overhead for honest commercial users (every for-profit must purchase even if they're willing to publish).
- Enforcement burden the author can't actually carry.

The Marsyas model is simpler and proven: ship under a strong copyleft license, and if a company genuinely can't comply (because their product is closed-source, or because the network clause is incompatible with their architecture), they email and negotiate. Marsyas has run on this informal arrangement for 25+ years.

In SciPL's case, the public license is what does most of the work. Anyone — including for-profit companies — can use SciPL software *as long as they comply with copyleft and network reciprocity*. If they can comply, great; the science stays open. If they can't, they contact the author and work something out. No published commercial license, no price list, no obligation in the license itself to pay.

The author keeps the option to say no, to charge, or to give a free license to a sympathetic case. The license itself stays clean.

## Why free for everyone (including companies, by default)

The original draft of SciPL had "free for academia, paid for commercial." The author has dropped this. Reasons:

**The network clause does the actual work.** SciPL's whole point is anti-host-and-hide. If a company is willing to comply with the network clause — i.e., they release the source for what they deploy — they're contributing exactly what the author wanted them to contribute. Charging them on top of that would be greedy. Letting them comply for free is philosophically consistent.

**Drafting a defensible "academic vs. commercial" line is hard.** PolyForm Noncommercial does this carefully and even *it* has edge cases that take years of FAQs to settle. For a single-author project, the friction isn't worth it.

**Equity still works.** A student or a small Global South lab still uses the software for free, exactly as before. They never had to negotiate anything. Nothing has gotten worse for them.

**Industry funnel still works informally.** Students learn SciPL'd software, go to industry, hit the network clause, contact the author for an informal license if compliance is impossible. The funnel exists; it's just not contractually mandated.

## Why "based on GPLv3"

The GPL family is the most thoroughly tested copyleft drafting tradition in software law. The author wants to inherit:

- The "convey" / "Corresponding Source" framework.
- The §7 additional-terms vocabulary (even though SciPL will exceed it — see the critique).
- The "or any later version" stewardship pattern (with a steward yet to be named — see `QUESTIONS.md`).
- The general tone and structure that lawyers, courts, and engineers already recognize.

The honest caveat — which the docs flag repeatedly — is that adding SSPL-style stack reciprocity *plus* commercial discrimination makes SciPL **incompatible** with GPL itself. SciPL is "GPL-flavored" but legally a separate license. We will say this clearly in the SciPL preamble.

## What success looks like

If SciPL works, then five years from now:

- The author's scientific software is published under SciPL, and visible deployments of it (academic, public, or commercial-with-an-informal-license) all have publicly inspectable stacks.
- Other small academic projects have adopted SciPL or remixed its network clause.
- A grad student in Lagos runs any SciPL'd tool freely; a pharma in Boston either complies with the network clause (good outcome) or contacts the author for an informal arrangement (also good outcome).
- The license has been reviewed by at least one working software-licensing lawyer.
- "SciPL" is recognized as a serious attempt to address the host-and-hide problem for scientific software, distinct from SSPL's competitive-moat framing.

If SciPL does not work, then five years from now the author's projects have been quietly relicensed to AGPL and the lesson learned is that AGPL's known holes are good-enough in practice — or that the OSI community's framework is too strong to swim against. That is a legitimate possible outcome and the docs should not pretend otherwise.
