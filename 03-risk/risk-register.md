# Risk Register

**Document ID:** RREG-001  
**Version:** 0.6 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI

> **SYNTHETIC — SIMULATED ASSESSMENT DOCUMENT**  
> This register contains fictional risk scenarios and assessment ratings based on simulated evidence. It does not represent an assessment of a real organization.

## 1. Purpose

This register documents risks associated with the proposed use of FreightDoc AI for freight and customs document processing.

Risks are derived from assessment findings and supporting evidence. Each risk describes a plausible event and its potential business consequence.

Risk ratings follow the project-defined methodology in `01-scope/rating-methodology.md`.

This version preserves the original assessment baseline and records the results of the remediation reassessment. Inherent, initial residual, and reassessed residual ratings are maintained separately to support historical comparison and explain changes over time.

A rating reduction does not mean the associated finding is closed or that the system is approved for production.

## 2. Risk register and reassessment results

| Risk ID | Risk statement | Findings | Controls | Remediation | Inherent risk | Initial residual risk | Reassessed residual risk | Reassessment status | Owner |
|---|---|---|---|---|---:|---:|---:|---|---|
| R-001 | Customer or shipment information is retained, accessed, or used beyond authorized purposes, resulting in unauthorized disclosure, loss of confidentiality, contractual disputes, or customer trust impacts. | F-001 | C-001, C-002, C-006 | RA-001, RA-005 | 12 — High (3×4) | 12 — High (3×4) | Unchanged; partially remediated | IT/Security Lead |
| R-002 | Inadequately governed privileged or provider support access is misused or compromised, resulting in unauthorized access to customer information, modification of service configurations, or service disruption. | F-002, F-004 | C-003, C-005 | RA-002, RA-004 | 12 — High (3×4) | 12 — High (3×4) | Unchanged; partially remediated | IT/Security Lead |
| R-003 | Employees accept inaccurate AI-generated document information without identifying errors, resulting in incorrect freight processing, misleading customer communications, or errors in customs-related preparation. | F-003, F-006 | C-004, C-007 | RA-003, RA-006 | 16 — High (4×4) | 16 — High (4×4) | 12 — High (3×4) | Limited likelihood reduction; partially remediated | Business Process Owner |
| R-004 | AI-related security events or malicious document content are not detected or addressed promptly, resulting in unauthorized information disclosure, misuse of AI functionality, or operational disruption. | F-004 | C-003, C-005 | RA-004 | 12 — High (3×4) | 12 — High (3×4) | 12 — High (3×4) | Unchanged; partially remediated | IT/Security Lead |
| R-005 | Weaknesses in Northstar AI Solutions or its subprocessors remain unidentified or insufficiently managed, resulting in customer-data exposure, service disruption, or inadequate third-party risk oversight. | F-005, F-001 | C-001, C-006 | RA-001, RA-005 | 12 — High (3×4) | 12 — High (3×4) | 12 — High (3×4) | Unchanged; partially remediated | IT/Security Lead |
| R-006 | AI model or application changes introduce inaccurate, degraded, or unexpected behavior without adequate testing or notification, resulting in unreliable document processing or increased business and security risk. | F-006, F-003 | C-007 | RA-006 | 12 — High (3×4) | 12 — High (3×4) | 12 — High (3×4) | Unchanged; partially remediated | Business Process Owner |

### Rating comparison

| Rating | Initial assessment | Reassessment |
|---|---:|---:|
| Critical | 0 | 0 |
| High | 6 | 6 |
| Moderate | 0 | 0 |
| Low | 0 | 0 |

All six risks remain High after reassessment. R-003 received a limited likelihood reduction from 4 to 3, but remains within the High risk band.

The reduction reflects the demonstrated performance of the simulated human-review process. It does not establish sustained operational effectiveness or resolve the separate AI validation weaknesses.

## 3. Initial risk rating rationale

The following rationales preserve the original assessment baseline.

### R-001 — Customer data handling and AI model data use

- **Inherent likelihood: 3 — Possible.** The system processes sensitive business documents, while important data-handling practices remain insufficiently established.
- **Inherent impact: 4 — Major.** A significant disclosure could affect customer confidentiality, business relationships, and freight operations.
- **Initial residual likelihood: 3 — Possible.** Provider statements described intended practices, but implementation and technical enforcement were not sufficiently demonstrated.
- **Initial residual impact: 4 — Major.** No verified safeguard supported a reduction in the credible business consequences.
- **Initial residual rating: 12 — High (3 × 4).**

### R-002 — Privileged and provider support access

- **Inherent likelihood: 3 — Possible.** Privileged access and support-session governance were not sufficiently established, but no actual misuse had been demonstrated.
- **Inherent impact: 4 — Major.** Compromised privileged access could expose sensitive information or affect important service functions.
- **Initial residual likelihood: 3 — Possible.** Described MFA and role-based access controls were positive design elements, but privileged and provider support oversight remained unverified.
- **Initial residual impact: 4 — Major.** No demonstrated safeguard supported reducing the potential consequences.
- **Initial residual rating: 12 — High (3 × 4).**

### R-003 — AI-generated output errors

- **Inherent likelihood: 4 — Likely.** Inaccurate extraction, summaries, or classifications are credible failure modes for document-processing AI.
- **Inherent impact: 4 — Major.** Material errors could affect freight processing, customer communications, and customs-related preparation.
- **Initial residual likelihood: 4 — Likely.** Human review was documented, but its operational effectiveness and the provider's AI validation practices were not demonstrated.
- **Initial residual impact: 4 — Major.** No demonstrated safeguard supported reducing the potential business consequences.
- **Initial residual rating: 16 — High (4 × 4).**

### R-004 — AI-related security events

- **Inherent likelihood: 3 — Possible.** Externally supplied documents and AI processing introduce credible security scenarios, but no successful attack was established.
- **Inherent impact: 4 — Major.** An undetected event could result in information disclosure, service misuse, or significant operational disruption.
- **Initial residual likelihood: 3 — Possible.** Monitoring and incident-response effectiveness were not sufficiently demonstrated.
- **Initial residual impact: 4 — Major.** No demonstrated response capability supported a justified impact reduction.
- **Initial residual rating: 12 — High (3 × 4).**

### R-005 — Third-party and subprocessor risk

- **Inherent likelihood: 3 — Possible.** The service depends on a provider and external subprocessors whose identities, responsibilities, and assurance details were incomplete.
- **Inherent impact: 4 — Major.** A material provider or subprocessor failure could expose customer information or disrupt an important business service.
- **Initial residual likelihood: 3 — Possible.** Available assurance documentation was insufficient to establish effective oversight of the provider and its dependencies.
- **Initial residual impact: 4 — Major.** No demonstrated safeguard supported reducing the potential consequences.
- **Initial residual rating: 12 — High (3 × 4).**

### R-006 — AI validation and change management

- **Inherent likelihood: 3 — Possible.** Changes to AI models or applications could introduce unexpected behavior, but the frequency and likelihood of such changes were not established.
- **Inherent impact: 4 — Major.** A material degradation in output reliability could affect freight processing and other downstream business activities.
- **Initial residual likelihood: 3 — Possible.** AI-specific validation, performance monitoring, and change controls had not been sufficiently demonstrated.
- **Initial residual impact: 4 — Major.** No demonstrated safeguard supported reducing the credible business consequences.
- **Initial residual rating: 12 — High (3 × 4).**

## 4. Reassessment rationale

The following sections explain the reassessed ratings and the evidence supporting any change.

### R-001 — Customer data handling and AI model data use

- **Reassessed likelihood: 3 — Possible.**
- **Reassessed impact: 4 — Major.**
- **Reassessed residual rating: 12 — High (3 × 4).**
- **Supporting evidence:** REV-001 documents improved contractual restrictions for retention, deletion, data residency, and AI data use. REV-002 provides simulated technical configuration and staging-test results. REV-008 and REV-009 provide additional provider assurance and subprocessor information.
- **Remaining limitations:** Technical enforcement has not been independently verified in production. Backup deletion and recurring data-use enforcement remain insufficiently demonstrated. Provider assurance includes unresolved exceptions.
- **Decision:** Keep residual risk at 12 — High. The improvements are meaningful, but production implementation and ongoing effectiveness are not established.

### R-002 — Privileged and provider support access

- **Reassessed likelihood: 3 — Possible.**
- **Reassessed impact: 4 — Major.**
- **Reassessed residual rating: 12 — High (3 × 4).**
- **Supporting evidence:** REV-003 documents a privileged-access review, removal of unnecessary access, time-limited support access, and five successful simulated validation tests.
- **Remaining limitations:** Direct production identity exports, independent MFA validation, complete session logs, and recurring access-review evidence remain outstanding.
- **Decision:** Keep residual risk at 12 — High. The new evidence improves confidence in access governance, but does not establish sustained production effectiveness.

### R-003 — AI-generated output errors

- **Reassessed likelihood: 3 — Possible.**
- **Reassessed impact: 4 — Major.**
- **Reassessed residual rating: 12 — High (3 × 4).**
- **Supporting evidence:** REV-004 documents an approved employee AI acceptable-use policy. REV-005 reports that human reviewers identified 19 of 20 planted discrepancies during primary review. The remaining discrepancy was detected during secondary review before downstream use. All 20 discrepancies were therefore identified before downstream use in the simulated test.
- **Basis for likelihood reduction:** REV-005 met the project-defined human-review acceptance thresholds, including the requirement that all incorrect outputs be corrected or rejected before downstream use. This provides evidence that the human-review safeguard can reduce the likelihood of an inaccurate AI output being accepted and used without detection. The reassessment therefore reduces likelihood from 4 — Likely to 3 — Possible.
- **Remaining limitations:** The test involved only 20 synthetic documents and does not establish sustained effectiveness across representative production conditions. One employee remains untrained and unauthorized. REV-010 also failed the project-defined ambiguity-detection and unsupported-statement thresholds. These limitations prevent a greater reduction.
- **Decision:** Reduce residual risk from 16 to 12 — High. This is a limited likelihood adjustment based on the demonstrated simulated review process. It does not close F-003 or F-006, establish production readiness, or resolve the separate AI validation concerns.

### R-004 — AI-related security events

- **Reassessed likelihood: 3 — Possible.**
- **Reassessed impact: 4 — Major.**
- **Reassessed residual rating: 12 — High (3 × 4).**
- **Supporting evidence:** REV-006 documents seven simulated monitoring tests with expected alert outcomes. REV-007 documents an updated incident-response procedure and a tabletop exercise.
- **Remaining limitations:** Production monitoring telemetry, recurring detection tests, response-performance evidence, and completion of four tabletop improvement actions remain outstanding.
- **Decision:** Keep residual risk at 12 — High. The simulated tests demonstrate progress, but production detection and response effectiveness are not established.

### R-005 — Third-party and subprocessor risk

- **Reassessed likelihood: 3 — Possible.**
- **Reassessed impact: 4 — Major.**
- **Reassessed residual rating: 12 — High (3 × 4).**
- **Supporting evidence:** REV-008 provides a simulated independent security assessment summary with identified exceptions. REV-009 provides a named four-party subprocessor inventory, service descriptions, and oversight procedures.
- **Remaining limitations:** Four assurance exceptions remain unresolved or incompletely remediated. The full independent report and direct supporting contracts are unavailable. Recurring subprocessor reassessment evidence is incomplete.
- **Decision:** Keep residual risk at 12 — High. Provider transparency and assurance have improved, but material third-party oversight gaps remain.

### R-006 — AI validation and change management

- **Reassessed likelihood: 3 — Possible.**
- **Reassessed impact: 4 — Major.**
- **Reassessed residual rating: 12 — High (3 × 4).**
- **Supporting evidence:** REV-010 documents measurable AI output testing and identified failures. REV-011 documents a structured change-management process, approvals, and a separate regression test with passing results against its defined thresholds.
- **Remaining limitations:** REV-010 failed ambiguity-detection and unsupported-statement criteria. REV-011 used a different, limited test population and does not independently demonstrate that the earlier failures have been comprehensively resolved. Independent reproduction and sustained post-change monitoring remain outstanding.
- **Decision:** Keep residual risk at 12 — High. Change governance has improved, but reliable AI behavior across representative conditions has not been sufficiently established.

## 5. Risk ownership

Risk owners are assigned according to accountability for the affected process or risk area.

- **IT/Security Lead:** Coordinates information-security, provider oversight, access management, and security remediation activities.
- **Business Process Owner:** Owns operational risk associated with AI-assisted document processing, employee oversight, and process reliability.
- **COO:** Retains final deployment approval authority and explicitly accepts High residual risks when permitted under the engagement charter.

Risk ownership does not independently grant deployment approval or risk-acceptance authority.

## 6. Rating methodology reminders

- Likelihood represents the chance of the risk event occurring within the next 12 months.
- Impact uses the highest credible impact dimension.
- Inherent risk represents exposure before considering relevant safeguards.
- Residual risk represents exposure after considering the design, implementation, and demonstrated effectiveness of safeguards.
- Missing evidence does not automatically prove a control is absent.
- A control described in a policy or provider statement does not automatically justify a risk reduction.
- Reassessment does not require a rating reduction simply because remediation activities have occurred.
- A rating reduction must be supported by evidence relevant to the specific risk event and the control's demonstrated effect on likelihood or impact.
- Any future rating change must have a documented rationale and supporting evidence.

## 7. Risk treatment and deployment implications

All six risks remain High after reassessment.

Under the project-defined decision rules:

- High risks require a documented treatment plan, accountable owner, and remediation deadline.
- The COO must explicitly accept each High residual risk if deployment is pursued under the proposed decision framework.
- The proposed deployment decision must consider the highest residual risk and the status of required remediation.
- Remediation completion does not automatically justify a lower risk rating.
- Residual risk must be reassessed after supporting evidence has been reviewed.
- No High residual risk is considered accepted merely because remediation evidence has been submitted or reviewed.

Management's documented response remains mitigation for all six findings. No High residual risk has been accepted at this stage.

The current reassessment does not recommend production deployment approval.

The six remediation actions are documented in `05-decision/remediation-plan.md`.

## 8. Traceability and reassessment

The assessment uses the following traceability structure:

**Evidence → Findings → Risks → Controls → Remediation Actions**

Initial evidence artifacts EV-001 through EV-010 establish the original assessment baseline.

Remediation evidence artifacts REV-001 through REV-011 document subsequent remediation activities and reassessment support.

The original ratings remain preserved in this register. Reassessed ratings are recorded separately and must be supported by documented evidence and rationale.

Future rating changes must identify:

- The affected risk and rating dimension.
- The new evidence supporting the change.
- The control effectiveness demonstrated by that evidence.
- The reason the previous rating is no longer appropriate.
- Any remaining limitations or dependencies.
- The appropriate risk owner and approval authority.

## 9. Document status

**Status:** Draft — Six risks reassessed. All six residual ratings remain High. R-003 received a limited likelihood reduction based on simulated human-review test results. All six associated findings remain open and partially remediated.

**Reassessment outcome:** One limited residual risk reduction is supported by the available simulated evidence. No risk is considered fully remediated or formally accepted.

**Deployment recommendation:** Do not approve production deployment at this stage. Remaining High risks, open findings, and limitations in production and sustained-effectiveness evidence require further treatment and review.

**Related decision record:** `06-reassessment/reassessment-decision-addendum.md` documents the reassessment position and recommendation. Final management approval remains pending.