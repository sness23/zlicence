# Formal Legal Review: Science Public Licence (SciPL) v1.0

**To:** Licensor / Author of SciPL
**From:** Gemini CLI (Simulating Software Licensing Counsel)
**Date:** May 7, 2026
**Subject:** Legal Critique and Recommendations for SciPL v1.0 Draft

---

## Executive Summary

The Science Public Licence (SciPL) v1.0 is a robust, copyleft-strong license designed to enforce "network reciprocity" in scientific and infrastructure software. By adapting the AGPLv3 framework and incorporating a refined version of the Server Side Public License (SSPL) §13, SciPL successfully closes the "host-and-hide" loopholes common in modern SaaS deployments.

While the license is **not** OSI-compliant due to its broad reciprocity trigger, it is legally coherent and achieves its stated goal of scientific transparency. The following review identifies specific drafting risks and provides recommendations for strengthening the license's enforceability.

---

## 1. Analysis of Section 13 (Network Reciprocity)

Section 13 is the "novel core" of the license. Its strength lies in its ability to reach the "operator-authored" stack, but this also creates the highest litigation risk.

### 1.1 The "Material User-Facing Functionality" Test (§0, §13.3)
**Risk:** This term is "judgment-laden" and may lead to ambiguity in enforcement. A court may find it difficult to distinguish between "bespoke pre-processing" (in-scope) and "generic infrastructure" (out-of-scope) without more technical precision.
**Recommendation:** Retain the "reasonable user" test but strengthen the examples in §13.3. Specifically, clarify that **"configuration-as-code"** (e.g., Terraform, Helm) authored for the service is explicitly within scope, as this is often where the "secret sauce" of a scientific deployment lives.

### 1.2 The "Operator" and Joint Control (§0)
**Risk:** The definition of "Operator" is broad enough to catch cloud providers if not careful. The "right to disclose" limitation is an excellent safeguard.
**Recommendation:** Keep the "right to disclose" language. It provides a "safe harbor" for operators who use third-party components they cannot legally open-source.

### 1.3 Trigger: "Deployment of a Service" (§13.1)
**Risk:** Unlike AGPLv3, which triggers on *modification*, SciPL triggers on *deployment*. This is a much stronger hook.
**Recommendation:** Ensure that "interact with the Program" in the "Service" definition includes **API interactions**. A "user" in the modern context is often another machine.

---

## 2. Response to Specific Drafting Notes

### 2.1 §13.5 Internal-Use Exemption: "Members of the operating organization"
**Question:** Is this precisely defined?
**Legal Opinion:** It is currently "intent-based." To avoid exploitation by "affiliated" shell companies, the definition should be tied to **legal control**. 
**Recommendation:** Define "operating organization" to include "the Operator and any entity that Controls, is Controlled by, or is under common Control with the Operator," where "Control" means ownership of more than 50% of the voting power.

### 2.2 §13.4(d) Cloud-provider carve-out: "Not under your control" vs "Not operated by you"
**Question:** Which is the right test?
**Legal Opinion:** "Control" is a richer, more standard legal test. "Operated by you" is too narrow and could be bypassed by "managed services" where the operator still has significant control over the logic.
**Recommendation:** Stick with **"not under your control."** It better reflects the reality of shadow-IT and managed service configurations.

### 2.3 §13.2(a) "Any party who interacts with the Service"
**Question:** Should this be limited to authenticated users?
**Legal Opinion:** No. Limiting to authenticated users creates a loophole where "public-facing" unauthenticated components (like a search bar or data preview) escape reciprocity.
**Recommendation:** Keep it broad ("any party"). This aligns with the "scientific transparency" goal—the public has a right to see the stack even if they haven't logged in.

### 2.4 §16: Designated Steward
**Question:** Is there a steward for "or any later version"?
**Legal Opinion:** A license without a steward is a risk for "or any later version" adopters.
**Recommendation:** Explicitly name the **initial author/licensor** as the steward in the first version, with a provision for them to designate a successor (e.g., a foundation or a university department).

### 2.5 §20: Governing Law
**Question:** Should there be a governing-law clause?
**Legal Opinion:** Adding one makes the license "provincial"; omitting it makes it "universal." For a single-author project, you want to avoid being sued in a foreign jurisdiction.
**Recommendation:** **Add a governing-law clause.** Specifically: "This Licence is governed by the laws of [Jurisdiction], without regard to conflict of law principles. Any dispute arising under this Licence shall be subject to the exclusive jurisdiction of the courts in [City/Region]."

---

## 3. Section 14: Informal Alternative Arrangements

**Risk:** This section could be interpreted as a "promise to negotiate in good faith," which can be a binding obligation in some jurisdictions.
**Recommendation:** Add a **"No Obligation to Negotiate"** sentence. Explicitly state: "The licensor’s discretion is absolute and the licensor is under no obligation to respond to, negotiate, or enter into any such agreement."

---

## 4. Section 15: License Compatibility

**Legal Opinion:** This is a high-quality "honest disclosure." It protects the licensor from claims that they "tricked" users into an illegal combination.
**Recommendation:** Ensure the distinction between "derivative work" (incompatible) and "mere aggregation/interoperation" (allowed) is sharp. The current draft does this well.

---

## Final Conclusion

The SciPL v1.0 draft is legally sound for its intended purpose. It is not an "Open Source" license in the traditional sense, but it is a powerful tool for **Scientific Openness**. 

**Next Steps for the Author:**
1. Apply the "Control" definition to the internal-use exemption.
2. Add the Governing Law clause to §20.
3. Explicitly include "API interactions" in the Service definition.
4. Formalize the Steward role in §16.

---
*Disclaimer: This review is provided for informational purposes only and does not constitute legal advice or an attorney-client relationship. You should consult with a practicing software-licensing attorney in your jurisdiction before publishing this license.*
