# SCIENCE PUBLIC LICENCE — Version 1.0 — DRAFT

**Status: DRAFT. LLM-assisted legal critique passes performed May 2026. AGPLv3-derived boilerplate (§§ 1–12, 17–19) is provisionally inlined but must either be restored to verbatim AGPLv3 text or independently redrafted by a practising software-licensing lawyer before publication.**

SPDX-License-Identifier (proposed): `SciPL-1.0`

This file is the working draft of SciPL v1.0. It is structured as the final license document with drafting notes prepended. The drafting notes are not part of the license; they are guidance for review.

---

## DRAFTING NOTES (not part of the licence)

**This is a draft.** It has undergone LLM-assisted legal review passes (see `LEGAL-REVIEW.md` and `DECISIONS.md` D11–D12). It is built from AGPLv3 concepts (FSF, 2007), with AGPLv3-derived boilerplate sections (§§ 1–12, 17–19) provisionally inlined, three substantive new sections (§§ 13–15), and a modified §16 for stewardship. The inlined AGPL-derived sections are not publication-ready as copied licence text unless counsel restores them to verbatim AGPLv3 wording or confirms an independent redraft.

### Sections requiring lawyer attention, in priority order

1. **§13 (Network Reciprocity)** — the novel core. LLM-assisted review passes have refined the trigger language, the "material user-facing functionality" test, the §13.5 carve-outs (especially §13.5(e) for secrets/credentials/personal-data), the affiliate-Control internal-use exemption, the standalone Operator Source Code grants in §13.3, and the mixed-licence handling in §13.2(a). Practising counsel should confirm these and stress-test against concrete cloud-native deployment scenarios.
2. **§0 (Definitions)** — the new defined terms `Service`, `Operator`, `Control`, `Operator Source Code`, `Excluded Software`, and the explanatory phrase "material user-facing functionality" all carry meaningful weight in §13. Confirm internal consistency and the reach of the affiliate-Control framing.
3. **§14 (Informal Alternative Arrangements)** — currently framed as licensor's absolute discretion to enter (or decline) a separate written agreement; explicitly disclaims any duty to negotiate. Confirm this is robust against jurisdictions that recognise pre-contractual good-faith obligations.
4. **§15 (Licence Compatibility)** — now framed as a rule of construction and notice of licensing intent (not a unilateral declaration of incompatibility), with an explicit disclaimer that the section does not expand the meaning of "derivative work." This was the second-pass fix; confirm the framing holds against common combination scenarios (e.g., SciPL + Apache-2.0, SciPL + public domain, SciPL + LGPL).
5. **AGPLv3-derived boilerplate** — §§ 1–12, 17–19 have been provisionally inlined from AGPLv3 concepts with the substitutions and renumbering described below. Before publication, counsel must either restore these sections to verbatim AGPLv3 wording or confirm an independent redraft. Each section should be cross-checked against §§ 13–15: in particular, AGPLv3 §7's "additional terms" language and AGPLv3 §13's "remote network interaction" (which is replaced wholesale by SciPL §13).
6. **The Preamble** — legally non-operative but rhetorically important. Confirm it is consistent with §§ 13–15 in framing.

### Sections adapted from AGPLv3

§§ 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 17, 18, and 19 of this Licence are provisionally adapted from concepts and wording in the corresponding sections of the GNU Affero General Public License version 3 (Free Software Foundation, 19 November 2007). They are not represented as verbatim copies and should not be published in reliance on the FSF's verbatim-copying permission unless restored to verbatim form. Substitutions applied during drafting:

- "License" → "Licence" (UK spelling, matching this Licence's convention) throughout, except in proper-name references to the GNU GPL/AGPL themselves and in the SPDX header.
- "this License" → "this Licence" wherever the antecedent is the licence document itself (now SciPL).
- §7(a) cross-reference: "sections 15 and 16 of this License" → "sections 17 and 18 of this Licence" (matching the renumbering caused by SciPL's three new sections §13–§15).
- Verb forms ("licensed", "licensing", "licensee") are kept in the US/UK-shared spelling.

§16 (Revised Versions) departs from AGPLv3 §14: SciPL designates a steward (initially the licensor, with successor-designation by public notice) rather than the Free Software Foundation, and otherwise tracks AGPLv3 §14 closely including the author-protection paragraph regarding later versions.

§13 of this Licence is novel; it does not reproduce AGPLv3 §13. AGPLv3 §13's "Use with the GNU General Public License" provision is not carried over because SciPL §15 declares incompatibility with the GPL/AGPL family for single-derivative-work combination.

The FSF permits verbatim copying of its licence documents. This draft instead contains adapted wording, because it applies spelling substitutions, renumbering, and SciPL-specific cross-references. Publication review must not assume that the FSF verbatim-copying permission covers this adapted form.

### What SciPL is not

- Not OSI-approved. §13's scope is intended to reach beyond derivative works in the manner that led to the OSI's rejection of SSPL §13 in 2019. SciPL inherits that classification. SciPL should not be described as "open source" in the OSI sense.
- Not GPL-compatible. §15 declares incompatibility with the GPL/AGPL family for purposes of single-derivative-work combination, on the basis that §13 imposes obligations the GPL/AGPL "no further restrictions" rule (GPLv3 §10) does not permit downstream licences to impose. The Program may be deployed alongside, communicate with, or interoperate with works under those licences over network or process boundaries, but may not be combined with them into a single derivative work.
- Not affiliated with the Free Software Foundation. SciPL uses AGPLv3 as conceptual drafting precedent but is a separate licence.

### Conceptual debt

| SciPL element | Adapted from |
|-------------|--------------|
| Boilerplate (most sections) | AGPLv3 (FSF, 2007) |
| Network-reciprocity trigger (§13.1) | RPL-1.5 deployment trigger; AGPLv3 §13 |
| Stack-disclosure scope (§13.4) | SSPL-1.0 §13 with explicit cloud-native carve-outs |
| User-rights framing (§13 preamble) | CAL-1.0 user-autonomy framing |
| Informal arrangements notice (§14) | Marsyas operating model |

---

## SCIENCE PUBLIC LICENCE

Version 1.0, [DATE]

Copyright (C) [YEAR] [LICENSOR NAME]

Everyone is permitted to copy and distribute verbatim copies of this licence document, but changing it is not allowed.

### Preamble

The Science Public Licence (SciPL) is the spiritual successor to the GNU General Public License version 3 (GPLv3, 2007) and the GNU Affero General Public License version 3 (AGPLv3, 2007).

GPLv3 extended the GPL family's strong copyleft to address the threats of its time: hardware that refused to run modified software, software patents that threatened free implementations, and digital restrictions that would deny users access to their own data. AGPLv3, published five months after GPLv3, addressed a further threat: software offered to users only as a remote service, where the operator could modify the program without ever distributing it and so escape the source-disclosure obligations of classical copyleft.

AGPLv3's solution to the network-service problem (its Section 13) closed the loophole partially. Two limits were built into its design. First, AGPLv3 §13 only triggered when the operator modified the program; an operator who deployed an unmodified copy behind a proprietary stack escaped entirely. Second, AGPLv3 §13's source-disclosure obligation reached only the AGPLv3'd program itself and not the surrounding service stack, so the orchestration, integration, user-facing interfaces, and operational logic of a service could remain proprietary while the licensed component was nominally open.

In the years since 2007, the network-service deployment model has become the dominant way scientific and infrastructure software is consumed. The AGPLv3 limits have been exploited at scale. Software that the original authors intended to be open has been systematically captured into proprietary services where the implementation cannot be inspected, audited, or reproduced. The result is software that is technically free in the abstract but practically opaque in the deployments that matter.

For software whose value depends on user inspection — and scientific software is the canonical case, since the entire value of the software depends on the user being able to verify what it does — this is unacceptable. A scientific tool whose deployed pipeline cannot be inspected is a scientific tool that produces non-reproducible results. SciPL exists to address this directly.

SciPL closes the AGPLv3 §13 limits. Its network-reciprocity clause (Section 13) triggers on deployment, not on modification, and reaches operator-controlled code and configuration authored by or for the operator that are necessary to provide the material user-facing functionality of the resulting service. It carves out third-party software and third-party services outside the operator's disclosure rights, including operating systems, language runtimes, generic infrastructure, and proprietary cloud-provider services, so that compliance is achievable in modern cloud-native deployments. It frames the obligation in terms of user rights: users of a service have the right to inspect what they are running, and operators of services that include SciPL software undertake to honour that right.

SciPL accepts the costs of this position. SciPL is a **source-available copyleft** licence, not "open source" in the sense of the Open Source Initiative's Open Source Definition, because Section 13 reaches some operator-controlled service code and configuration beyond the licensed work itself. SciPL is intended to be **incompatible** with the GNU General Public License family for combination into a single derivative work, because Section 13 imposes obligations that those licences do not permit downstream licences to impose.

For users who cannot or will not comply with the public terms of SciPL — typically because Section 13 is incompatible with their service architecture or business model — SciPL provides for informal alternative arrangements (Section 14). The licensor may, at the licensor's sole and absolute discretion, enter into a separate written agreement with an individual licensee that modifies, waives, or replaces obligations under SciPL. The licensor is under no obligation to negotiate or enter into any such agreement. Any such agreement is not part of this Licence and does not modify the rights or obligations of any other licensee under this Licence.

The terms and conditions for use, copying, distribution, modification, and network deployment follow.

### TERMS AND CONDITIONS

#### 0. Definitions

"This Licence" refers to version 1.0 of the Science Public Licence.

"Copyright" also means copyright-like laws that apply to other kinds of works, such as semiconductor masks.

"The Program" refers to any copyrightable work licensed under this Licence. Each licensee is addressed as "you". "Licensees" and "recipients" may be individuals or organizations.

To "modify" a work means to copy from or adapt all or part of the work in a fashion requiring copyright permission, other than the making of an exact copy. The resulting work is called a "modified version" of the earlier work or a work "based on" the earlier work.

A "covered work" means either the unmodified Program or a work based on the Program.

To "propagate" a work means to do anything with it that, without permission, would make you directly or secondarily liable for infringement under applicable copyright law, except executing it on a computer or modifying a private copy. Propagation includes copying, distribution (with or without modification), making available to the public, and in some countries other activities as well.

To "convey" a work means any kind of propagation that enables other parties to make or receive copies. Mere interaction with a user through a computer network, with no transfer of a copy, is not conveying.

An interactive user interface displays "Appropriate Legal Notices" to the extent that it includes a convenient and prominently visible feature that (1) displays an appropriate copyright notice, and (2) tells the user that there is no warranty for the work (except to the extent that warranties are provided), that licensees may convey the work under this Licence, and how to view a copy of this Licence. If the interface presents a list of user commands or options, such as a menu, a prominent item in the list meets this criterion.

"Corresponding Source" is defined in Section 1.

A "**Service**" means any deployment of the Program (modified or unmodified) such that a party who is neither the Operator (or a member of the Operator Group) nor a natural person acting on behalf of the Operator or Operator Group within the scope of their engagement can interact with the Program over a computer network. Such interaction may be direct (e.g. a user submitting requests through a user interface), indirect (e.g. a user's request reaching the Program through other software the Operator controls), or via an Application Programming Interface (API).

An "**Operator**" means the natural person or legal entity that controls a Service. Where multiple parties jointly control a Service — for example, by sharing operational responsibility, by federating components of the Service, or by structuring the Service across affiliated entities — each such party is an Operator, but each Operator is responsible under Section 13 only for Operator Source Code that the Operator controls or has the right to disclose.

"**Control**" means the possession, direct or indirect, of the power to direct or cause the direction of the management and policies of an entity, whether through the ownership of more than fifty percent (50%) of the voting power, by contract, or otherwise.

An "**Operator Group**" means the Operator and any entity that Controls, is Controlled by, or is under common Control with the Operator.

The "**Operator Source Code**" of a Service means the source code for:

(a) the Program, including any modifications the Operator or a member of the Operator Group has made to it; and

(b) any other software and configuration files, in each case authored by or for the Operator or a member of the Operator Group and controlled by the Operator or a member of the Operator Group, that are necessary to provide the material user-facing functionality of the Service —

sufficient that a third party of ordinary skill could install and run an instance of the Service using only the released Operator Source Code, the Program, and Excluded Software under §13.5.

"Material user-facing functionality" means the functionality that a reasonable user would understand as part of the Service being offered, other than functionality supplied solely by software listed in §13.5 (Excluded Software). By way of example and without limiting the meaning of the term, material user-facing functionality typically includes bespoke pre-processing or post-processing of inputs and outputs; integrations with data sources, models, or other services; user interfaces and APIs developed for the Service; workflow or orchestration logic authored for the Service; and configuration and configuration-as-code (including but not limited to Terraform, Helm charts, and orchestration manifests) authored for the Service that is necessary to cause the Service to operate as offered to users.

#### 1. Source Code

The "source code" for a work means the preferred form of the work
for making modifications to it.  "Object code" means any non-source
form of a work.

A "Standard Interface" means an interface that either is an official
standard defined by a recognized standards body, or, in the case of
interfaces specified for a particular programming language, one that
is widely used among developers working in that language.

The "System Libraries" of an executable work include anything, other
than the work as a whole, that (a) is included in the normal form of
packaging a Major Component, but which is not part of that Major
Component, and (b) serves only to enable use of the work with that
Major Component, or to implement a Standard Interface for which an
implementation is available to the public in source code form.  A
"Major Component", in this context, means a major essential component
(kernel, window system, and so on) of the specific operating system
(if any) on which the executable work runs, or a compiler used to
produce the work, or an object code interpreter used to run it.

The "Corresponding Source" for a work in object code form means all
the source code needed to generate, install, and (for an executable
work) run the object code and to modify the work, including scripts to
control those activities.  However, it does not include the work's
System Libraries, or general-purpose tools or generally available free
programs which are used unmodified in performing those activities but
which are not part of the work.  For example, Corresponding Source
includes interface definition files associated with source files for
the work, and the source code for shared libraries and dynamically
linked subprograms that the work is specifically designed to require,
such as by intimate data communication or control flow between those
subprograms and other parts of the work.

The Corresponding Source need not include anything that users
can regenerate automatically from other parts of the Corresponding
Source.

The Corresponding Source for a work in source code form is that
same work.

#### 2. Basic Permissions

All rights granted under this Licence are granted for the term of
copyright on the Program, and are irrevocable provided the stated
conditions are met.  This Licence explicitly affirms your unlimited
permission to run the unmodified Program, except that operating the
Program as part of a Service is permitted only subject to Section 13.
The output from running a covered work is covered by this Licence only
if the output, given its content, constitutes a covered work.  This
Licence acknowledges your rights of fair use or other equivalent, as
provided by copyright law.

You may make, run and propagate covered works that you do not
convey, without conditions so long as your licence otherwise remains
in force.  You may convey covered works to others for the sole purpose
of having them make modifications exclusively for you, or provide you
with facilities for running those works, provided that you comply with
the terms of this Licence in conveying all material for which you do
not control copyright.  Those thus making or running the covered works
for you must do so exclusively on your behalf, under your direction
and control, on terms that prohibit them from making any copies of
your copyrighted material outside their relationship with you.

Conveying under any other circumstances is permitted solely under
the conditions stated below.  Sublicensing is not allowed; section 10
makes it unnecessary.

#### 3. Protecting Users' Legal Rights From Anti-Circumvention Law

No covered work shall be deemed part of an effective technological
measure under any applicable law fulfilling obligations under article
11 of the WIPO copyright treaty adopted on 20 December 1996, or
similar laws prohibiting or restricting circumvention of such
measures.

When you convey a covered work, you waive any legal power to forbid
circumvention of technological measures to the extent such circumvention
is effected by exercising rights under this Licence with respect to
the covered work, and you disclaim any intention to limit operation or
modification of the work as a means of enforcing, against the work's
users, your or third parties' legal rights to forbid circumvention of
technological measures.

#### 4. Conveying Verbatim Copies

You may convey verbatim copies of the Program's source code as you
receive it, in any medium, provided that you conspicuously and
appropriately publish on each copy an appropriate copyright notice;
keep intact all notices stating that this Licence and any
non-permissive terms added in accord with section 7 apply to the code;
keep intact all notices of the absence of any warranty; and give all
recipients a copy of this Licence along with the Program.

You may charge any price or no price for each copy that you convey,
and you may offer support or warranty protection for a fee.

#### 5. Conveying Modified Source Versions

You may convey a work based on the Program, or the modifications to
produce it from the Program, in the form of source code under the
terms of section 4, provided that you also meet all of these conditions:

  a) The work must carry prominent notices stating that you modified
  it, and giving a relevant date.

  b) The work must carry prominent notices stating that it is
  released under this Licence and any conditions added under section
  7.  This requirement modifies the requirement in section 4 to
  "keep intact all notices".

  c) You must licence the entire work, as a whole, under this
  Licence to anyone who comes into possession of a copy.  This
  Licence will therefore apply, along with any applicable section 7
  additional terms, to the whole of the work, and all its parts,
  regardless of how they are packaged.  This Licence gives no
  permission to licence the work in any other way, but it does not
  invalidate such permission if you have separately received it.

  d) If the work has interactive user interfaces, each must display
  Appropriate Legal Notices; however, if the Program has interactive
  interfaces that do not display Appropriate Legal Notices, your
  work need not make them do so.

A compilation of a covered work with other separate and independent
works, which are not by their nature extensions of the covered work,
and which are not combined with it such as to form a larger program,
in or on a volume of a storage or distribution medium, is called an
"aggregate" if the compilation and its resulting copyright are not
used to limit the access or legal rights of the compilation's users
beyond what the individual works permit.  Inclusion of a covered work
in an aggregate does not cause this Licence to apply to the other
parts of the aggregate.

#### 6. Conveying Non-Source Forms

You may convey a covered work in object code form under the terms
of sections 4 and 5, provided that you also convey the
machine-readable Corresponding Source under the terms of this Licence,
in one of these ways:

  a) Convey the object code in, or embodied in, a physical product
  (including a physical distribution medium), accompanied by the
  Corresponding Source fixed on a durable physical medium
  customarily used for software interchange.

  b) Convey the object code in, or embodied in, a physical product
  (including a physical distribution medium), accompanied by a
  written offer, valid for at least three years and valid for as
  long as you offer spare parts or customer support for that product
  model, to give anyone who possesses the object code either (1) a
  copy of the Corresponding Source for all the software in the
  product that is covered by this Licence, on a durable physical
  medium customarily used for software interchange, for a price no
  more than your reasonable cost of physically performing this
  conveying of source, or (2) access to copy the
  Corresponding Source from a network server at no charge.

  c) Convey individual copies of the object code with a copy of the
  written offer to provide the Corresponding Source.  This
  alternative is allowed only occasionally and noncommercially, and
  only if you received the object code with such an offer, in accord
  with subsection 6b.

  d) Convey the object code by offering access from a designated
  place (gratis or for a charge), and offer equivalent access to the
  Corresponding Source in the same way through the same place at no
  further charge.  You need not require recipients to copy the
  Corresponding Source along with the object code.  If the place to
  copy the object code is a network server, the Corresponding Source
  may be on a different server (operated by you or a third party)
  that supports equivalent copying facilities, provided you maintain
  clear directions next to the object code saying where to find the
  Corresponding Source.  Regardless of what server hosts the
  Corresponding Source, you remain obligated to ensure that it is
  available for as long as needed to satisfy these requirements.

  e) Convey the object code using peer-to-peer transmission, provided
  you inform other peers where the object code and Corresponding
  Source of the work are being offered to the general public at no
  charge under subsection 6d.

A separable portion of the object code, whose source code is excluded
from the Corresponding Source as a System Library, need not be
included in conveying the object code work.

A "User Product" is either (1) a "consumer product", which means any
tangible personal property which is normally used for personal, family,
or household purposes, or (2) anything designed or sold for incorporation
into a dwelling.  In determining whether a product is a consumer product,
doubtful cases shall be resolved in favor of coverage.  For a particular
product received by a particular user, "normally used" refers to a
typical or common use of that class of product, regardless of the status
of the particular user or of the way in which the particular user
actually uses, or expects or is expected to use, the product.  A product
is a consumer product regardless of whether the product has substantial
commercial, industrial or non-consumer uses, unless such uses represent
the only significant mode of use of the product.

"Installation Information" for a User Product means any methods,
procedures, authorization keys, or other information required to install
and execute modified versions of a covered work in that User Product from
a modified version of its Corresponding Source.  The information must
suffice to ensure that the continued functioning of the modified object
code is in no case prevented or interfered with solely because
modification has been made.

If you convey an object code work under this section in, or with, or
specifically for use in, a User Product, and the conveying occurs as
part of a transaction in which the right of possession and use of the
User Product is transferred to the recipient in perpetuity or for a
fixed term (regardless of how the transaction is characterized), the
Corresponding Source conveyed under this section must be accompanied
by the Installation Information.  But this requirement does not apply
if neither you nor any third party retains the ability to install
modified object code on the User Product (for example, the work has
been installed in ROM).

The requirement to provide Installation Information does not include a
requirement to continue to provide support service, warranty, or updates
for a work that has been modified or installed by the recipient, or for
the User Product in which it has been modified or installed.  Access to a
network may be denied when the modification itself materially and
adversely affects the operation of the network or violates the rules and
protocols for communication across the network.

Corresponding Source conveyed, and Installation Information provided,
in accord with this section must be in a format that is publicly
documented (and with an implementation available to the public in
source code form), and must require no special password or key for
unpacking, reading or copying.

#### 7. Additional Terms

"Additional permissions" are terms that supplement the terms of this
Licence by making exceptions from one or more of its conditions.
Additional permissions that are applicable to the entire Program shall
be treated as though they were included in this Licence, to the extent
that they are valid under applicable law.  If additional permissions
apply only to part of the Program, that part may be used separately
under those permissions, but the entire Program remains governed by
this Licence without regard to the additional permissions.

When you convey a copy of a covered work, you may at your option
remove any additional permissions from that copy, or from any part of
it.  (Additional permissions may be written to require their own
removal in certain cases when you modify the work.)  You may place
additional permissions on material, added by you to a covered work,
for which you have or can give appropriate copyright permission.

Notwithstanding any other provision of this Licence, for material you
add to a covered work, you may (if authorized by the copyright holders of
that material) supplement the terms of this Licence with terms:

  a) Disclaiming warranty or limiting liability differently from the
  terms of sections 17 and 18 of this Licence; or

  b) Requiring preservation of specified reasonable legal notices or
  author attributions in that material or in the Appropriate Legal
  Notices displayed by works containing it; or

  c) Prohibiting misrepresentation of the origin of that material, or
  requiring that modified versions of such material be marked in
  reasonable ways as different from the original version; or

  d) Limiting the use for publicity purposes of names of licensors or
  authors of the material; or

  e) Declining to grant rights under trademark law for use of some
  trade names, trademarks, or service marks; or

  f) Requiring indemnification of licensors and authors of that
  material by anyone who conveys the material (or modified versions of
  it) with contractual assumptions of liability to the recipient, for
  any liability that these contractual assumptions directly impose on
  those licensors and authors.

All other non-permissive additional terms are considered "further
restrictions" within the meaning of section 10.  If the Program as you
received it, or any part of it, contains a notice stating that it is
governed by this Licence along with a term that is a further
restriction, you may remove that term.  If a licence document contains
a further restriction but permits relicensing or conveying under this
Licence, you may add to a covered work material governed by the terms
of that licence document, provided that the further restriction does
not survive such relicensing or conveying.

If you add terms to a covered work in accord with this section, you
must place, in the relevant source files, a statement of the
additional terms that apply to those files, or a notice indicating
where to find the applicable terms.

Additional terms, permissive or non-permissive, may be stated in the
form of a separately written licence, or stated as exceptions;
the above requirements apply either way.

#### 8. Termination

You may not propagate or modify a covered work except as expressly
provided under this Licence.  Any attempt otherwise to propagate or
modify it is void, and will automatically terminate your rights under
this Licence (including any patent licences granted under the third
paragraph of section 11).

However, if you cease all violation of this Licence, then your
licence from a particular copyright holder is reinstated (a)
provisionally, unless and until the copyright holder explicitly and
finally terminates your licence, and (b) permanently, if the copyright
holder fails to notify you of the violation by some reasonable means
prior to 60 days after the cessation.

Moreover, your licence from a particular copyright holder is
reinstated permanently if the copyright holder notifies you of the
violation by some reasonable means, this is the first time you have
received notice of violation of this Licence (for any work) from that
copyright holder, and you cure the violation prior to 30 days after
your receipt of the notice.

Termination of your rights under this section does not terminate the
licences of parties who have received copies or rights from you under
this Licence.  If your rights have been terminated and not permanently
reinstated, you do not qualify to receive new licences for the same
material under section 10.

#### 9. Acceptance Not Required for Having Copies

You are not required to accept this Licence in order to receive or
run a copy of the Program.  Ancillary propagation of a covered work
occurring solely as a consequence of using peer-to-peer transmission
to receive a copy likewise does not require acceptance.  However,
nothing other than this Licence grants you permission to propagate or
modify any covered work.  Where operating the Program as part of a
Service requires permission under applicable copyright or copyright-like
law, nothing other than this Licence grants you that permission.
Propagation and modification infringe copyright if you do not accept
this Licence, and operating the Program as part of a Service is permitted
only under Section 13.  Therefore, by modifying or propagating a covered
work, or by operating the Program as part of a Service, you indicate your
acceptance of this Licence to do so.

#### 10. Automatic Licensing of Downstream Recipients

Each time you convey a covered work, the recipient automatically
receives a licence from the original licensors, to run, modify and
propagate that work, subject to this Licence.  You are not responsible
for enforcing compliance by third parties with this Licence.

An "entity transaction" is a transaction transferring control of an
organization, or substantially all assets of one, or subdividing an
organization, or merging organizations.  If propagation of a covered
work results from an entity transaction, each party to that
transaction who receives a copy of the work also receives whatever
licences to the work the party's predecessor in interest had or could
give under the previous paragraph, plus a right to possession of the
Corresponding Source of the work from the predecessor in interest, if
the predecessor has it or can get it with reasonable efforts.

You may not impose any further restrictions on the exercise of the
rights granted or affirmed under this Licence.  For example, you may
not impose a licence fee, royalty, or other charge for exercise of
rights granted under this Licence, and you may not initiate litigation
(including a cross-claim or counterclaim in a lawsuit) alleging that
any patent claim is infringed by making, using, selling, offering for
sale, or importing the Program or any portion of it.

#### 11. Patents

A "contributor" is a copyright holder who authorizes use under this
Licence of the Program or a work on which the Program is based.  The
work thus licensed is called the contributor's "contributor version".

A contributor's "essential patent claims" are all patent claims
owned or controlled by the contributor, whether already acquired or
hereafter acquired, that would be infringed by some manner, permitted
by this Licence, of making, using, or selling its contributor version,
but do not include claims that would be infringed only as a
consequence of further modification of the contributor version.  For
purposes of this definition, "control" includes the right to grant
patent sublicences in a manner consistent with the requirements of
this Licence.

Each contributor grants you a non-exclusive, worldwide, royalty-free
patent licence under the contributor's essential patent claims, to
make, use, sell, offer for sale, import and otherwise run, modify and
propagate the contents of its contributor version.

In the following three paragraphs, a "patent licence" is any express
agreement or commitment, however denominated, not to enforce a patent
(such as an express permission to practice a patent or covenant not to
sue for patent infringement).  To "grant" such a patent licence to a
party means to make such an agreement or commitment not to enforce a
patent against the party.

If you convey a covered work, knowingly relying on a patent licence,
and the Corresponding Source of the work is not available for anyone
to copy, free of charge and under the terms of this Licence, through a
publicly available network server or other readily accessible means,
then you must either (1) cause the Corresponding Source to be so
available, or (2) arrange to deprive yourself of the benefit of the
patent licence for this particular work, or (3) arrange, in a manner
consistent with the requirements of this Licence, to extend the patent
licence to downstream recipients.  "Knowingly relying" means you have
actual knowledge that, but for the patent licence, your conveying the
covered work in a country, or your recipient's use of the covered work
in a country, would infringe one or more identifiable patents in that
country that you have reason to believe are valid.

If, pursuant to or in connection with a single transaction or
arrangement, you convey, or propagate by procuring conveyance of, a
covered work, and grant a patent licence to some of the parties
receiving the covered work authorizing them to use, propagate, modify
or convey a specific copy of the covered work, then the patent licence
you grant is automatically extended to all recipients of the covered
work and works based on it.

A patent licence is "discriminatory" if it does not include within
the scope of its coverage, prohibits the exercise of, or is
conditioned on the non-exercise of one or more of the rights that are
specifically granted under this Licence.  You may not convey a covered
work if you are a party to an arrangement with a third party that is
in the business of distributing software, under which you make payment
to the third party based on the extent of your activity of conveying
the work, and under which the third party grants, to any of the
parties who would receive the covered work from you, a discriminatory
patent licence (a) in connection with copies of the covered work
conveyed by you (or copies made from those copies), or (b) primarily
for and in connection with specific products or compilations that
contain the covered work, unless you entered into that arrangement,
or that patent licence was granted, prior to 28 March 2007.

Nothing in this Licence shall be construed as excluding or limiting
any implied licence or other defenses to infringement that may
otherwise be available to you under applicable patent law.

#### 12. No Surrender of Others' Freedom

If conditions are imposed on you (whether by court order, agreement or
otherwise) that contradict the conditions of this Licence, they do not
excuse you from the conditions of this Licence.  If you cannot convey a
covered work so as to satisfy simultaneously your obligations under this
Licence and any other pertinent obligations, then as a consequence you may
not convey it at all.  For example, if you agree to terms that obligate you
to collect a royalty for further conveying from those to whom you convey
the Program, the only way you could satisfy both those terms and this
Licence would be to refrain entirely from conveying the Program.

#### 13. Network Reciprocity

The permission granted by Section 2 to operate the Program as part of a Service is conditioned on compliance with this Section. If you operate a Service that uses the Program, this Section requires you to make available the Program, any modifications to it, and the Operator Source Code to the extent and in the manner set out below.

##### 13.1 Trigger

If you operate a Service that uses the Program, you must comply with this Section. This obligation applies whether or not you have modified the Program and regardless of the form in which the Program participates in the Service. Operating the Program as part of a Service without complying with this Section is outside the permission granted by this Licence.

##### 13.2 Obligation

For the duration of operation of the Service, and for a period of not less than three years after public access to the Service has permanently ceased, you must:

(a) make the Operator Source Code available to any party who interacts with the Service, at no charge, by means of a publicly accessible network server, under the terms of this Licence to the extent you have the right to license it under this Licence, and otherwise under terms that permit recipients to read, copy, modify, run, propagate, and convey that Operator Source Code and modified versions of it;

(b) keep the Operator Source Code current with the version of the Service that is operating, with updates published within a reasonable period after deployment of any change;

(c) provide, within the Service or in documentation that any user of the Service can readily access, prominent notice of how the Operator Source Code may be obtained;

(d) take no measures, technological or contractual, that prevent users of the Service from obtaining, modifying, running, propagating, or conveying the Operator Source Code that you are required to make available under this Section.

##### 13.3 Rights in Operator Source Code

For any Operator Source Code that you make available under this Section and for which you own or control copyright, you grant each recipient a non-exclusive, worldwide, royalty-free copyright licence to read, copy, modify, run, propagate, and convey that Operator Source Code and modified versions of it. This grant is irrevocable provided the recipient complies with the terms under which the Operator Source Code is made available.

For any Operator Source Code that you make available under this Section and for which you own or control patent claims that would be infringed by making, using, selling, offering for sale, importing, running, modifying, propagating, or conveying that Operator Source Code as released by you, you grant each recipient a non-exclusive, worldwide, royalty-free patent licence under those claims for those activities. This patent licence does not extend to claims that would be infringed only as a consequence of further modification by the recipient.

If any portion of the Operator Source Code is made available under terms other than this Licence pursuant to §13.2(a), the grants in this §13.3 apply only to the extent you have the right to grant them and do not override the third-party terms applicable to that portion.

##### 13.4 Scope of Operator Source Code

The Operator Source Code, as defined in §0, includes the Program and any code or configuration files authored by or for the Operator or a member of the Operator Group, controlled by the Operator or a member of the Operator Group, and necessary to provide the material user-facing functionality of the Service. The release must be sufficient that a third party of ordinary skill could install and run an instance of the Service using the released materials together with Excluded Software.

Whether code or configuration is within scope shall be determined by its function in the Service as operated. Software or configuration that is functionally trivial, purely incidental, purely administrative, generic infrastructure, or third-party software that you did not author and do not control is not within the scope of this Section. Software or configuration that materially affects the behaviour, outputs, integrations, workflow, or user-facing characteristics of the Service is within scope if it otherwise falls within the definition of Operator Source Code.

##### 13.5 Excluded Software

For purposes of this Licence, the items listed in this §13.5 are "Excluded Software."

The following are not within the scope of Operator Source Code, and you are not required by this Section to release source code, object code, configuration, credentials, or other material for them:

(a) operating system kernels and their first-party utilities, where the kernel and utilities are distributed by their authors under licences other than this Licence;

(b) programming language runtimes, standard libraries, compilers, and interpreters, where these are distributed under licences other than this Licence and used as-is;

(c) third-party software that you obtain under a licence other than this Licence and use without modification, including but not limited to general-purpose databases, message queues, web servers, key-value stores, and similar generic infrastructure;

(d) services operated by third parties not under your control, including but not limited to public cloud-provider compute, storage, networking, queue, identity, machine-learning, observability, billing, and managed-database services that you consume but do not operate;

(e) secrets, credentials, private keys, access tokens, personal data, trade secrets not embodied in Operator Source Code, and other information whose public release would itself violate law or a binding obligation independent of this Licence; and

(f) the hardware on which the Service runs.

This list of exclusions is intended to make compliance achievable in cloud-native deployments. It is not intended to permit Operators to escape this Section by misclassifying operator-authored code or configuration as "infrastructure". Code or configuration that otherwise falls within the definition of Operator Source Code remains within scope regardless of whether it is deployed via, alongside, or in dependence on Excluded Software.

##### 13.6 Internal-Use Exemption

For avoidance of doubt, a deployment is not a Service, and this Section does not apply, if the deployment is accessible only to personnel of the Operator or Operator Group and to natural persons acting on behalf of the Operator or Operator Group within the scope of their engagement. For this purpose, personnel includes employees, officers, faculty, students, contractors, temporary workers, and affiliated researchers acting in that capacity.

A deployment that is accessible to any party other than such personnel or such natural persons acting on behalf of the Operator or Operator Group — including but not limited to customers, members of the public, members of other organizations, attendees of a public service, or contractors of other organizations operating in their own capacity — is a Service subject to this Section.

Where an Operator operates a Service for its own members and a related Service for the public, the public Service is subject to this Section regardless of the existence of the internal Service.

##### 13.7 Form of Release

Operator Source Code released under this Section must be:

(a) accompanied by a notice identifying which parts are provided under this Licence and which, if any, are provided under other terms pursuant to §13.2(a), and identifying the licence under which each such part is provided;

(b) made available via at least one publicly accessible network server that any user of the Service can reach without fee, individualized approval, non-disclosure agreement, or other discretionary gatekeeping. Authentication, registration, rate limiting, or similar controls may be used only to the extent reasonably necessary to prevent abuse and must not materially impair ordinary access by users of the Service;

(c) downloadable as a single archive or repository (including build scripts and configuration), or via a version-control system that is publicly readable;

(d) accompanied by sufficient documentation for a third party of ordinary skill to install and run an instance of the Service.

##### 13.8 Alternative Arrangements

Section 14 provides for alternative arrangements with the licensor. Where you have entered into a separate written agreement with the licensor that addresses obligations under this Section, the terms of that separate agreement govern your obligations under this Section to the extent stated in that agreement.

#### 14. Informal Alternative Arrangements

This Licence does not, by itself, provide for any commercial or paid arrangement. The licensor may, at the licensor's sole discretion, enter into a separate written agreement with any individual licensee that modifies, waives, or replaces any obligation under this Licence, including without limitation Section 13.

The licensor's discretion to enter into such agreements is absolute. The licensor is under no obligation to respond to, negotiate, or enter into any such separate agreement, to offer such agreements on uniform terms, or to offer any such agreement at all. Any such agreement is separate from this Licence and does not modify any other licensee's rights or obligations under this Licence.

To request an alternative arrangement, contact the licensor through the contact information published with the licensed work.

#### 15. Licence Compatibility

This Licence is intended to be incompatible, for purposes of creating or conveying a single derivative work, with the GNU General Public License (any version), the GNU Affero General Public License (any version), and any other licence that prohibits the imposition of additional downstream obligations of the kind imposed by Section 13.

Accordingly, you may not combine the Program with code under any such licence in a manner that would require the resulting single derivative work to be distributed, licensed, or made available simultaneously under both this Licence and such other licence. The Program may be deployed alongside, may communicate with, and may interoperate over network or process boundaries with works under such licences without thereby creating a single derivative work.

This statement is intended as a rule of construction and notice of licensing intent. It does not expand the meaning of "derivative work" or any analogous concept under applicable law.

#### 16. Revised Versions of this Licence

The steward of this Licence may publish revised and new versions of the Science Public Licence. Such versions will be similar in spirit to the present version, but may differ in detail to address new problems or concerns. The initial steward of this Licence is the licensor of the Program, who may designate a successor steward by public notice.

Each version is given a distinguishing version number. If the Program specifies that a certain numbered version of this Licence "or any later version" applies to it, you have the option of following the terms and conditions either of that numbered version or of any later version published by the steward. If the Program does not specify a version number, you may choose any version ever published by the steward.

If the Program specifies that a proxy can decide which future versions of this Licence can be used, that proxy's public statement of acceptance of a version permanently authorises you to choose that version for the Program.

Later licence versions may give you additional or different permissions. However, no additional obligations are imposed on any author or copyright holder as a result of your choosing to follow a later version.

#### 17. Disclaimer of Warranty

THERE IS NO WARRANTY FOR THE PROGRAM, TO THE EXTENT PERMITTED BY APPLICABLE LAW. EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT HOLDERS AND/OR OTHER PARTIES PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM IS WITH YOU. SHOULD THE PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

#### 18. Limitation of Liability

IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MODIFIES AND/OR CONVEYS THE PROGRAM AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE PROGRAM (INCLUDING BUT NOT LIMITED TO LOSS OF DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY YOU OR THIRD PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER PROGRAMS), EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

#### 19. Interpretation of Sections 17 and 18

If the disclaimer of warranty and limitation of liability provided above cannot be given local legal effect according to their terms, reviewing courts shall apply local law that most closely approximates an absolute waiver of all civil liability in connection with the Program, unless a warranty or assumption of liability accompanies a copy of the Program in return for a fee.

#### 20. Severability

If any provision of this Licence is held to be unenforceable in any jurisdiction, that finding shall not affect the enforceability of any other provision in that jurisdiction or the enforceability of any provision in any other jurisdiction.

END OF TERMS AND CONDITIONS

---

## How to Apply this Licence to Your Programs

If you develop a new program and you want it to do the most good for users while preventing host-and-hide of your work, the recommended way is to make it source-available copyleft software which everyone can redistribute, modify, and run under the licence terms and which, if operated as a network service to third parties, requires the operator to release the source required by Section 13.

To do so, attach the following notices to the program. It is safest to attach them to the start of each source file to most effectively state the exclusion of warranty; and each file should have at least the "copyright" line and a pointer to where the full notice is found.

```
[one-line description of the program]
Copyright (C) [year] [name of author]

This program is licensed under the Science Public Licence v1.0
(SPDX: SciPL-1.0), as published by [licensor / steward]. You may
use, modify, and redistribute it under the terms of that licence.

If you operate this program as a network service to third parties,
the licence may require you to publish the Program, your
modifications to it, and certain operator-authored code and
configuration necessary to provide the service. See Section 13
of the licence.

For arrangements not covered by the public licence (for example,
service deployments where Section 13 is incompatible with your
architecture), contact [licensor contact].

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
licence for details.

SPDX-License-Identifier: SciPL-1.0
```

The full text of the Science Public Licence is available at [canonical-url].

---

## Appendix: Drafting commentary (not part of the licence)

### Why the trigger is "deployment of a Service" rather than "modification"

This closes the first AGPLv3 §13 hole. The AGPLv3 only triggered on modification of the program; an Operator deploying an unmodified copy escaped entirely. SciPL §13 triggers on any service deployment, modified or not. This was the user's primary complaint about AGPL.

### Why "material user-facing functionality" rather than "all programs you use"

This is the SSPL drafting problem corrected. SSPL §13's "all programs that you use to make the Program available as a service" is incoherent in cloud-native deployments — taken literally, it would require the Operator to release the kernel, AWS Lambda, the laptop the developer used. SciPL instead uses "material user-facing functionality" together with explicit carve-outs (§13.5) so that compliance is achievable while still reaching operator-authored service logic that materially affects what users receive.

### Why the internal-use exemption

This addresses the case of universities, labs, and other organizations running SciPL software for their own internal purposes. Without the exemption, every internal cluster running a SciPL'd tool would be obligated to publish its orchestration. That would be a significant burden on small academic groups and would discourage adoption with no corresponding benefit. The exemption is keyed to personnel of the operating organization and persons acting on its behalf within the scope of their engagement; a service open to anyone else is subject to §13.

### Why the user-rights framing

This is borrowed from CAL-1.0. Framing the obligation as "users have the right to inspect what they are running" rather than "operators must release their stack" is more philosophically defensible against the "this is just SSPL" critique, and it more accurately describes what the Licence is actually doing. The obligation runs to the users of the service; the operator is the duty-bearer but not the beneficiary.

### Why §15 (Licence Compatibility) is in the licence

Many drafted licences omit honest compatibility statements and leave practitioners to discover incompatibilities through litigation. SciPL §15 states the GPL/AGPL incompatibility plainly. This is uncomfortable but honest, and it prevents naive combinations that would create unenforceable license states.

### What §14 is and isn't

Section 14 is a notice that informal arrangements are possible. It is not a contractual obligation on the licensor to grant arrangements, not a statement that arrangements are uniform, and not a unilateral offer. The licensor retains absolute discretion. The Marsyas operating model is the precedent.

### Style choices

- "Licence" (UK spelling) throughout to distinguish from the GPL family.
- Numbered sections following AGPLv3 ordering where applicable, with new sections (§13, §14, §15) inserted at relevant points.
- Boilerplate sections are provisionally inlined in adapted form from AGPLv3 concepts. Publication review must decide whether to keep an independently redrafted form or restore AGPLv3-derived sections as verbatim copies with SciPL-specific additions kept separate.

### Resolved during the May 2026 review pass

- §0 Service definition: API interactions explicitly included.
- §0 Operator: affiliate "Control" definition (≥ 50% voting power, contractual control, common control) added; joint-operator scope limited to "Operator Source Code that the Operator controls or has the right to disclose."
- §0 Material user-facing functionality: configuration-as-code (Terraform, Helm charts, orchestration manifests) explicitly within scope.
- §13.2(a): mixed-licence operator code addressed via "to the extent you have the right to license it under this Licence, and otherwise under terms that permit recipients to read, copy, modify, run, propagate, and convey."
- §13.3: standalone copyright and patent grants added for Operator Source Code, so §13 no longer relies solely on AGPL-derived "covered work" machinery for service-stack code.
- §13.2(d): scoped to "Operator Source Code that you are required to make available under this Section" (does not reach unrelated code).
- §13.5(e): secrets / credentials / personal data / trade-secrets / law-violating disclosures carved out. Critical for legal compliance.
- §13.6 internal-use exemption: now keyed to "personnel of the Operator or Operator Group" with the affiliate-control definition; "scope of engagement" qualifier added.
- §13.7(a): notice must identify both that other terms apply and which other licence each part is under.
- §14: licensor's discretion stated as absolute; no obligation to respond, negotiate, offer uniform terms, or grant any agreement.
- §15: framed as a rule of construction and notice of licensing intent rather than a unilateral declaration of incompatibility; explicitly does not expand the meaning of "derivative work."
- §16: stewardship formalized; initial steward is the licensor, who may designate a successor by public notice.

### Remaining open items

- **§20 governing law** — deliberately omitted, following the AGPLv3 / GPLv3 / MIT / Apache / MPL tradition. Public-licence practitioner consensus (FSF, Software Freedom Conservancy, Heather Meeker, Kyle Mitchell) is that a governing-law clause in a public copyleft licence is net-negative for global enforceability: it re-frames the licence as contract-first rather than copyright-condition-first, can weaken enforcement in jurisdictions with strong consumer-protection regimes, and does not in fact prevent foreign-jurisdiction lawsuits (which are a function of personal jurisdiction, not choice of law). The clause may be revisited if SciPL acquires institutional adopters who require a chosen-law framework. For v1.0 of a single-author scientific licence, omission is the more defensible default.
- **AGPLv3-derived boilerplate sections (§§ 1–12, 17–19)** — provisionally inlined in this draft with `License → Licence` substitution and §7(a) cross-reference renumbering, so they are adapted rather than verbatim. Final practising-counsel review should decide whether this adapted form is acceptable as an independent redraft or whether those sections should be restored as verbatim AGPLv3 text. Counsel should also sanity-check the inlined text against the original AGPLv3 for any subtle interaction with SciPL §§ 13–15. In particular: §7's "further restrictions" language (which interacts with §15's compatibility statement), §10's "no further restrictions" language (same), and §11's patent grant.
- **Patent grant scope (§11 and §13.3)** — §13.3 now contains an express patent grant for Operator Source Code released under Section 13. Counsel should confirm that this standalone grant coordinates cleanly with the AGPLv3-derived §11 patent grant for the Program and covered works.
- **Bracketed placeholders** — `[DATE]`, `[YEAR]`, `[LICENSOR NAME]`, `[licensor / steward]`, `[licensor contact]`, `[canonical-url]` all need to be filled in for v1.0 publication.
- **Final practising-counsel review** — the draft has been improved through two LLM-assisted review passes (this file's revision history). Before publication on a real project, one pass with a practising software-licensing lawyer is recommended. SFLC pro bono, Heather Meeker, or Kyle Mitchell are the natural candidates.
