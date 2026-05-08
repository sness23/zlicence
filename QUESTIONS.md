# Open Questions

After dropping mandatory paid commercial use and adopting the Marsyas-style informal commercial side, most of the original questions are settled. What's left:

---

## Tier A — the one big live question

### Q1. How strong is the network reciprocity clause? (See `NETWORK-RECIPROCITY.md` §9.)

This is the question that matters. Four options:

- **Option N1 — Just use AGPL.** Zero drafting work. OSI-approved. Inherits the two AGPL §13 holes (no trigger for unmodified deployments; obligation only reaches the AGPL'd code). Ship today.

- **Option N2 — Custom license, RPL-style narrow.** Deployment trigger (closes Hole 1), but obligation scoped to "the Program plus what you authored against it" (Hole 2 stays open). Possibly OSI-approvable. ~2 months drafting.

- **Option N3 — Custom license, SSPL-style broad.** Triggers on any service deployment, requires releasing the entire stack. Closes both holes. Not OSI-approvable. Inherits SSPL reception. ~2-4 months drafting with careful definition work.

- **Option N4 — Custom license, hybrid.** SSPL-style scope with explicit carve-outs for OS/runtime/third-party-infrastructure/proprietary-cloud-services, framed in user-rights terms. Recommended in `NETWORK-RECIPROCITY.md` §9. ~3 months drafting. Lawyer review essential.

**Default if you say nothing**: N4 if you're committed to actually doing this; N1 if you'd rather ship today and stop thinking about licensing.

**Your call?**

---

## Tier B — easy decisions

### Q2. UK or US spelling?

You said "Licence" — UK. Confirmed unless you say otherwise.

### Q3. SPDX identifier?

`SPL-1.0` is taken (Sun Public License). Candidates:

- `SciPL-1.0` — short, unambiguous, "sigh-pull" reads naturally. **Recommended.**
- `SciencePL-1.0` — fallback if `SciPL` is rejected by SPDX submission review.
- Other?

### Q4. CLA or DCO?

Default in the simplified design: **DCO** (`Signed-off-by:` in commits). Switch to Apache ICLA-style CLA only if the project gets enough outside contributions that you might want to sublicense the whole codebase later. For a solo academic project, DCO is enough.

### Q5. Anti-tivoization clause (GPLv3 §6 Installation Information)?

Costs little, aligns with your transparency values. **Recommend including.**

### Q6. Patent grant?

GPLv3-style explicit patent grant. **Recommend yes.**

### Q7. Governing law clause?

Most copyleft licenses don't specify (PolyForm and Prosperity also don't). Recommend leaving unspecified for v1.0; revisit if a real dispute reveals a gap.

---

## Tier C — open but deferrable

### Q8. Sunset clause?

If yes (e.g., "each version becomes Apache-2.0 after 15 years"): long-term openness signal, the "Fair Source" branding becomes available, drafting bugs self-cure.

If no: simpler license; no automatic-openness path.

Recommend including a long sunset (10-15 years). It's a small clause and a strong signal.

### Q9. License steward and "or any later version" mechanic?

Just you personally for v1.0; revisit when the license has community traction. The "or later" mechanic is only meaningful within the SciPL family — it doesn't chain into GPL. Confirm understood.

### Q10. Public identification as the SciPL author?

Inevitable consequences: mailing list debates, Hacker News fights, periodic confused-user emails. If you'd rather not be the public face, consider publishing under a project-name pseudonym (FSL-style) with you as a maintainer.

### Q11. First project to ship under SciPL?

Pick one. Use it as the pilot. Iterate on the license based on real adoption friction. Don't ship SciPL freestanding without any project actually using it (vanity-license risk).

`docking-ai1` or another scientific tool you maintain is a natural candidate.

### Q12. Pro-bono lawyer review?

Strongly recommend before publishing v1.0:
- Software Freedom Law Center (https://softwarefreedom.org)
- Heather Meeker (https://heathermeeker.com)
- Kyle Mitchell (https://kemitchell.com)

A bad lawyer-reviewed SciPL is much better than a good lawyer-unreviewed SciPL.

---

## What's been resolved (no longer in questions)

For reference, the original Q3-Q4-Q7-Q8 (academic vs commercial line, academic deployment exemption, commercial license terms, CLA model) are all now moot or resolved by the simplified design:

- No academic exemption needed — license treats everyone the same.
- All operators (academic, commercial) trigger §5 the same way (by serving third parties).
- No commercial license terms — Marsyas-style informal arrangement.
- DCO is enough; CLA is optional.

---

## Recommended order

1. **Answer Q1 (network clause scope)** — this is the only blocking decision.
2. If Q1 = "just use AGPL," stop here. Adopt AGPL on your projects, write the README guidance about contacting you for non-AGPL arrangements, ship.
3. If Q1 = N2, N3, or N4: write `SciPL-1.0-DRAFT.md` based on chosen scope, then iterate.
4. The Tier B and Tier C questions can be settled during drafting.
