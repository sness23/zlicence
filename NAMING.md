# Naming and SPDX Identifier — Resolved

## Settled

| Element | Value |
|---------|-------|
| Full name | **Science Public Licence** |
| Colloquial / community shorthand | **SciPL** (pronounced "sigh-pull") |
| SPDX short identifier | **SciPL-1.0** |
| Spelling | UK ("Licence", not "License") throughout |

## Why SciPL and not SPL

The full name "Science Public Licence" is available everywhere — no existing OSI, SPDX, or GitHub-listed license uses it.

The natural short form would be **SPL**, but two problems:

1. **SPL-1.0 is already taken on SPDX** as the **Sun Public License v1.0** (OSI-approved 2005, MPL-derived, used by NetBeans pre-5.5). See <https://spdx.org/licenses/SPL-1.0.html>. We cannot register the SPDX identifier `SPL-1.0`.

2. **"SPL" as an acronym is heavily overloaded.** Sun Public License, Standard PHP Library, RoboCup Standard Platform League, Software Product Line, Solana Program Library, Seattle Public Library, Sound Pressure Level (acoustics). See <https://en.wikipedia.org/wiki/SPL>. Endless disambiguation.

So both the SPDX identifier and the colloquial short form become **SciPL** — short for Science Public Licence, unambiguous, no SPDX collision, "sigh-pull" reads naturally as a spoken form.

If `SciPL-1.0` is rejected by SPDX submission review for any reason, the fallback is `SciencePL-1.0`.

## SPDX submission process

To get SciPL onto the SPDX list:

1. Finalize licence text (`SciPL-1.0-DRAFT.md` → `SciPL-1.0` after lawyer review).
2. Prepare an SPDX template (XML markup distinguishing variable elements like the licensor name from fixed text). See <https://spdx.github.io/spdx-spec/v2.3/license-list-and-included-license-text/>.
3. Submit at <https://tools.spdx.org/app/submit_new_license/>.
4. SPDX accepts non-OSI licenses (BUSL-1.1, SSPL-1.0, ELv2, CAL, PolyForm variants are all on the list). SciPL is eligible.
5. Approval cycle: typically a few weeks to a few months.

## Project naming and headers once SciPL is published

Projects releasing under SciPL should use:

```
SPDX-License-Identifier: SciPL-1.0
```

in source file headers, and:

```
license = "SciPL-1.0"
```

in package metadata (Cargo.toml, pyproject.toml, etc.). REUSE compliance (<https://reuse.software/spec-3.3/>) is recommended.

The README of a SciPL'd project should say something like:

```
This software is licensed under the Science Public Licence v1.0
(SPDX: SciPL-1.0). It is a source-available licence with strong
copyleft and a network-reciprocity clause: if you operate this
software as a service for third parties, the licence requires you
to publish source for the operator-authored portions of the service.

If you cannot comply with the public licence (for example, your
service architecture is incompatible with §13), contact the
licensor to discuss alternative arrangements.
```

## Trademark

"Science Public Licence" and "SciPL" are not registered trademarks. Defensive trademark on either is a nice-to-have, not a blocker for v1.0. Worth revisiting once the licence is published.

A dedicated domain (sciencepubliclicence.org or similar) is also a nice-to-have. Check availability before relying on it.
