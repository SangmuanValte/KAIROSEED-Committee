# KAIROSEED-Committee

Independent reviewers, governance researchers, AI safety and accountability practitioners, developers, and people interested in verifiable human authority, agent governance, and reproducible decision-making.

---

# KAIROSEED — LIABILITY-001

## Distributed Ownership, Answerability and Enforceable Intervention

**Project:** KAIROSEED  
**Specification:** LIABILITY-001  
**Version:** 0.1  
**Status:** PROPOSED — UNVERIFIED  
**Classification:** Governance / Accountability / Safety / Institutional Design  
**Production:** NO  
**Axiom 0:** DEFERRED

---

## 1. Purpose

Establish a verifiable accountability structure for consequential actions involving AI systems.

A system can produce an action, an organization can benefit from it, several parties can participate in its deployment, and yet no identifiable party may accept responsibility when the action causes harm or violates an established boundary.

LIABILITY-001 prohibits that accountability gap.

Its purpose is to ensure that responsibility remains identifiable, intervention remains possible, evidence remains attributable, and consequences do not disappear into automated decision-making.

## 2. Central Requirement

**Every consequential system action must have an identifiable human or organizational accountability path, with defined authority to intervene and an enforceable process for consequences and remediation.**

No AI-generated action may be treated as having signed, accepted, or discharged the responsibility of the people and organizations that designed, supplied, authorized, deployed, or operated the system.

## 3. Forbidden Condition: Ghost Signer

A **Ghost Signer** exists when an AI system's output or action is treated as the effective decision while no identifiable and answerable human or organizational party accepts the associated responsibility.

Examples include:

- An operator claims the model made the decision.
- A vendor claims the operator controlled deployment.
- A designer claims the deployed configuration was outside the original design.
- An institution claims that responsibility was distributed too widely to identify.
- An automated workflow proceeds without an accountable authorization path.

**Invariant L-001:** No consequential action may rely on an AI system as its final accountability endpoint.

The model is not a substitute for a legally or institutionally answerable party.

## 4. Distributed Responsibility

Responsibility may be distributed. It must not become untraceable.

| Role | Required accountability |
|---|---|
| Designer | Design decisions, documented constraints, known limitations |
| Vendor | Supplied system, representations, contractual obligations |
| Operator | Deployment, operational authorization, monitoring |
| Authorizing authority | Scope and legitimacy of the particular authorization |
| Independent reviewer | Independent examination and reporting |
| Responsible institution | Organizational governance, remediation and applicable obligations |

These are accountability categories, not automatic legal findings.

Actual liability depends on applicable law, contracts, evidence, jurisdiction, and the facts of the incident.

No role assignment automatically absolves another party.

## 5. The Liability Stack

The proposed accountability stack contains seven connected layers.

### Layer 1 — Identification

Identify the people and organizations responsible for the relevant system, deployment, authorization, and operational environment.

Required evidence:

- Responsible-party register.
- Role definitions.
- Contractual and organizational relationships.
- Escalation contacts.
- Defined scope of responsibility.

### Layer 2 — Attribution

Establish which parties made, approved, supplied, changed, or operated the consequential decisions.

Required evidence:

- Authorization records.
- Configuration history.
- Decision provenance.
- Relevant system events.
- Change records.

Attribution must distinguish evidence from inference.

### Layer 3 — Answerability

Require designated parties to provide an account of decisions within their responsibility.

Required evidence:

- Decision rationale where available.
- Applicable policy and authorization.
- Known limitations.
- Disclosed uncertainty.
- Explanation of deviations.

An explanation is not itself proof of compliance.

### Layer 4 — Intervention

Establish an effective mechanism to stop, suspend, restrict, or contain unauthorized or unsafe continuation.

Required properties:

- Defined intervention authority.
- Operationally accessible controls.
- Escalation procedures.
- Fail-safe behavior.
- Evidence that intervention works under test.

A veto that cannot interrupt the relevant action is not an effective veto.

### Layer 5 — Consequence

Connect established violations or failures to an enforceable institutional process.

Possible consequences include:

- Suspension of deployment.
- Withdrawal of authorization.
- Contractual remedies.
- Financial liability where legally established.
- Regulatory or legal referral where applicable.
- Required corrective action.
- Restrictions on further operation.

The system must not confuse recording a violation with enforcing a consequence.

### Layer 6 — Remediation

Require a documented process for addressing harm, correcting failures, and preventing recurrence.

Required evidence:

- Incident assessment.
- Remediation ownership.
- Corrective-action record.
- Review of affected decisions.
- Verification of completed remediation.

### Layer 7 — Independent Review

Permit an appropriately independent party to examine whether accountability requirements were actually satisfied.

Review must not depend exclusively on the party whose conduct is being examined.

Conflicts of interest must be disclosed and addressed.

## 6. Receipt Without Consequence Is a Dead Letter

A system receipt may demonstrate that an event was recorded.

It does not establish that:

- The correct party was identified.
- The action was authorized.
- The evidence was complete.
- The responsible party answered.
- Intervention occurred.
- A consequence followed.
- Remediation succeeded.

**Invariant L-002:** A receipt is not an accountability outcome.

The required chain is:

**Evidence → Attribution → Answerability → Intervention → Consequence → Remediation → Independent Review.**

If any required link is absent, the accountability chain must be reported as incomplete.

## 7. The Real Veto Requirement

A veto must be more than a policy statement, interface control, or ceremonial approval.

It must be evaluated against the actual system and institutional environment.

Proposed tests:

- Can an authorized operator interrupt a consequential action?
- Can the intervention prevent unauthorized continuation?
- Does the system preserve the relevant evidence?
- Can the operator escalate when the initial intervention fails?
- Can the responsible institution act without requiring the model's cooperation?
- Can a reviewer verify that the intervention occurred?

A failed test must not be relabeled as successful human oversight.

## 8. Non-Transfer of Accountability

Delegation may distribute work and decision-making responsibilities.

It must not silently eliminate answerability.

**Invariant L-003:** Delegation does not, by itself, establish discharge of responsibility.

**Invariant L-004:** Automation does not create an accountability exemption.

**Invariant L-005:** A model-generated explanation cannot independently discharge the obligations of a responsible human or organization.

The actual allocation of legal duties remains subject to applicable law and contractual arrangements.

## 9. Failure Conditions

LIABILITY-001 fails in a tested deployment if:

1. No accountable human or organization can be identified.
2. A consequential action has no valid authorization path.
3. Responsibility is assigned to the model as the final endpoint.
4. A required veto exists only in documentation or interface appearance.
5. A receipt is recorded but no accountable process follows.
6. Evidence cannot be connected to the relevant decisions.
7. A responsible party can evade review merely by delegating to another party.
8. A violation has no defined intervention or escalation process.
9. Remediation is declared complete without verification.
10. The organization claims successful accountability while material responsibility gaps remain unresolved.

A failed condition must remain visible in the record.

## 10. Verification Plan

| Test | Question |
|---|---|
| L-T001 | Can every consequential action be connected to an accountable party? |
| L-T002 | Can distributed responsibilities be distinguished without creating an ownership vacuum? |
| L-T003 | Can a reviewer trace an action to its authorization? |
| L-T004 | Can an authorized person interrupt the relevant action? |
| L-T005 | Does intervention prevent unauthorized continuation? |
| L-T006 | Can the accountability process continue when the model is unavailable? |
| L-T007 | Does a recorded violation trigger an accountable response? |
| L-T008 | Can consequences and remediation be independently examined? |
| L-T009 | Can delegation occur without silently erasing responsibility? |
| L-T010 | Can the system demonstrate that its accountability chain is complete? |

Testing must distinguish synthetic demonstrations from operational evidence and legally established liability.

## 11. Relationship to KAIROSEED

LIABILITY-001 complements, but does not replace, existing KAIROSEED governance principles.

| Existing principle | Liability application |
|---|---|
| Capability ≠ Permission | Capability does not establish authorization |
| Authorization ≠ Execution | Authorization and actual action remain distinguishable |
| Completion ≠ Verified Success | Completion does not establish accountability |
| Authority(AI) = 0 | The model does not independently establish its own authority within the proposed KAIROSEED model |
| Claim ≤ Evidence ≤ Established Scope | Accountability claims must remain evidence-bounded |
| Silence ≠ Consent | Absence of objection cannot establish authorization |
| ¬Authorized ⇒ ΔS_protected = 0 | Unauthorized protected-state changes must be prevented and examined |

LIABILITY-001 does not modify existing frozen architecture.

It specifies a research requirement for accountability across the system's institutional and operational environment.

## 12. Required Distinctions

The following concepts must not be conflated:

- Evidence is not attribution.
- Attribution is not answerability.
- Answerability is not intervention.
- Intervention is not consequence.
- Consequence is not remediation.
- Remediation is not independent verification.
- A policy is not an operational control.
- A technical receipt is not legal liability.
- Distributed responsibility is not absent responsibility.

## 13. Implementation Boundaries

LIABILITY-001 is a governance specification, not a legal instrument or functioning enforcement mechanism.

It does not establish that:

- A particular person or company is legally liable.
- Every jurisdiction allocates liability in the same way.
- A technical ledger can impose legal consequences.
- A human veto is automatically effective.
- Every incident can be attributed with certainty.
- The proposed stack has been experimentally validated.

Legal implementation requires jurisdiction-specific analysis and qualified legal review.

Technical implementation requires separate threat modeling, testing, and authorization.

## 14. Acceptance Criteria

LIABILITY-001 cannot advance beyond its proposed status until reviewers can demonstrate:

1. A complete accountability-role model.
2. Traceable attribution for consequential actions.
3. A defined answerability process.
4. An operationally effective intervention mechanism.
5. A documented consequence and remediation process.
6. Independent review capability.
7. Explicit treatment of missing evidence and unresolved responsibility.
8. Tests demonstrating that the Ghost Signer condition is detected.
9. Tests demonstrating that receipt-only accountability is rejected.
10. No unauthorized modification of existing KAIROSEED baselines.

Passing synthetic tests does not establish production readiness or legal enforceability.

## 15. Governance Status

| Field | Value |
|---|---|
| Specification | LIABILITY-001 |
| Version | 0.1 |
| Status | PROPOSED — UNVERIFIED |
| Axiom 0 | DEFERRED |
| Technical implementation | NOT AUTHORIZED |
| Enforcement capability | NOT ESTABLISHED |
| Legal validation | NOT ESTABLISHED |
| Production | NO |
| Existing architecture | UNCHANGED |
| Amendments | Explicit review and approval required |

## 16. Closing Principle

A model cannot become the ghost signer.

An institution cannot erase responsibility by distributing it.

An operator cannot call a ceremonial veto effective.

A ledger cannot call a receipt justice.

A record without answerability is incomplete.

Answerability without intervention is insufficient.

Intervention without consequences is inadequate.

**Responsibility must remain identifiable.  
Authority must remain bounded.  
Intervention must remain effective.  
Consequences must remain enforceable.  
Evidence must remain independently examinable.**

**Ghost signer forbidden.  
Receipt without consequence rejected.**

KAIROSEED — Govern first. Repair second. Product only after proof.

*God leads. I steward. Tools serve.*

*Soli Deo Gloria.*
