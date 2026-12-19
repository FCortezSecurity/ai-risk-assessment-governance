# Risk Rating Methodology

**Document ID:** METH-001  
**Version:** 1.0  
**Status:** Frozen baseline for this engagement  
**Effective date:** 2026-12-19  
**Organization:** Rio Grande Freight Solutions (fictional)

> This methodology is a project-defined assessment approach. It is not an industry-wide risk standard or regulatory threshold.

## 1. Purpose and application

This methodology defines how the engagement identifies, evaluates, rates, and communicates risks associated with the in-scope AI-assisted document-processing use case. It establishes consistent criteria for inherent risk, control effectiveness, residual risk, and management decisions.

## 2. Risk scoring

Risk is scored using a 5×5 likelihood-by-impact matrix.

**Risk score = Likelihood × Impact**

Likelihood and impact are each rated from 1 to 5. The resulting score ranges from 1 to 25.

### 2.1 Likelihood

Likelihood estimates the chance that the described risk event occurs within the next 12 months, assuming the system operates within the assessment scope.

| Score | Rating | Definition |
|---:|---|---|
| 1 | Rare | Exceptional circumstances required; not reasonably expected within 12 months. |
| 2 | Unlikely | Could occur, but available evidence suggests it is not expected under normal operating conditions. |
| 3 | Possible | A credible scenario exists and the event could reasonably occur within 12 months. |
| 4 | Likely | Conditions make the event expected to occur at least once within 12 months. |
| 5 | Almost Certain | Event is expected to occur repeatedly or is already occurring. |

### 2.2 Impact

Impact is assessed across operational disruption, customer-data exposure, and financial consequences. The following anchors are fictional project criteria.

| Score | Rating | Illustrative impact |
|---:|---|---|
| 1 | Insignificant | Up to 2 hours of shipment delay; no meaningful customer-data exposure; financial impact below $1,000. |
| 2 | Minor | More than 2 up to 8 hours of shipment delay; fewer than 10 customer records exposed; financial impact of $1,000–$4,999. |
| 3 | Moderate | More than 8 up to 24 hours of shipment delay; 10–100 customer records exposed; financial impact of $5,000–$10,000. |
| 4 | Major | More than 24 up to 72 hours of shipment delay; 101–1,000 customer records exposed; financial impact of $10,001–$50,000. |
| 5 | Severe | More than 72 hours of significant shipment disruption; over 1,000 customer records exposed; financial impact exceeding $50,000, or serious business continuity consequences. |

These are illustrative anchors, not actual customs penalty schedules or predictions.

Each impact dimension must be evaluated independently. The overall impact score is the highest level among the dimensions that are credible for the scenario. A consequence is credible when supported by assessment evidence or an explicitly documented scenario assumption. Speculative worst-case outcomes must not be used to inflate ratings.

### 2.3 Risk bands

| Score | Rating | General treatment expectation |
|---:|---|---|
| 1–4 | Low | Routine monitoring and normal governance oversight |
| 5–9 | Moderate | Documented acceptance and monitoring |
| 10–16 | High | Prioritized treatment and management decision |
| 17–25 | Critical | Deployment restriction pending remediation and reassessment |

The thresholds are project-defined and are not regulatory limits.

## 3. Inherent and residual risk

- **Inherent risk** is the risk before considering the effectiveness of relevant controls.
- **Residual risk** is the risk remaining after considering the design, implementation, evidence, and operating effectiveness of relevant controls.

Control existence alone does not demonstrate effectiveness. The assessor must explain how a control changes the risk scenario and support the judgment with evidence or clearly stated assumptions.

## 4. Control effectiveness scale

| Level | Status | Meaning | Effect on residual likelihood |
|---:|---|---|---|
| 0 | Not implemented | Control does not exist or is not in place. | No likelihood reduction. |
| 1 | Designed but unverified | A policy, procedure, or technical design exists, but implementation has not been demonstrated. | No likelihood reduction until implementation is evidenced. |
| 2 | Implemented with evidence | Control is in place and supporting evidence demonstrates implementation, but sustained operation or effectiveness is not yet established. | May support a limited likelihood reduction when evidence is relevant to the risk. |
| 3 | Operating effectively with evidence | Evidence demonstrates the control operates consistently and addresses the risk. | May support a stronger likelihood reduction when operating effectiveness is sufficiently demonstrated. |

These levels are assessment judgments, not automatic numerical modifiers. The assessor must explain why a control changes likelihood and how much. Multiple controls must not be counted as independent protections when they rely on the same process or evidence.

## 5. Residual impact adjustments

Existing controls may reduce residual likelihood, impact, or both, depending on how they interrupt the risk scenario. Preventive controls may reduce the probability of an event. Detective and corrective controls may reduce consequences after an event occurs. Human review may reduce impact when there is evidence that errors are reliably detected and corrected before causing material business consequences. Any impact reduction must be justified with evidence and documented reasoning.

## 6. Management decision rules

The highest residual risk determines the default deployment decision.

| Highest residual risk | Default decision | Minimum conditions |
|---|---|---|
| Critical | Reject | Deployment is not approved. Reassessment is required after remediation. |
| High | Conditional approval | Every High risk requires a named owner, documented treatment, and deadline. The COO must explicitly accept each High risk. |
| Moderate | Approve with monitoring | The responsible Department Manager documents acceptance within delegated authority; the Business Process Owner documents monitoring. |
| Low | Approve | Routine monitoring and normal governance oversight. |

A Critical residual risk cannot be overridden by lower-rated risks under this engagement's criteria. Any exception to a default decision must be documented, justified, and approved by the designated authority.

## 7. Roles and risk acceptance authority

| Role | Authority and responsibility |
|---|---|
| Chief Operating Officer (COO) | Final deployment approving authority; explicitly accepts High residual risks. |
| IT/Security Lead | Assessment risk owner; coordinates remediation and recommends treatment. Cannot independently approve deployment or accept risks for management. |
| Business Process Owner | Owns the operational process and monitoring plan. |
| Department Manager | May accept Moderate residual risks within delegated operational authority. |

All roles are fictional. The COO is the final approving authority for deployment.

## 8. Traceability and assessment logic

Evidence is assigned `EV-###` identifiers, findings `F-###`, risks `R-###`, controls `C-###`, and remediation actions `RA-###`.

Findings are identified from the evaluation of evidence and control conditions. Each finding is linked to one or more risks describing potential business consequences. Controls are associated with those risks to document existing or missing safeguards, and remediation actions address identified control gaps.

Expected relationship:

`EV → F → R`, with `C` associated with each relevant risk and `RA` linked to the finding, risk, or control gap it addresses.

A finding may contribute to multiple risks, and a risk may be supported by multiple findings. Do not force one-to-one relationships.

## 9. Evidence and assumptions

Evidence must be categorized as reviewed, missing, or assumption. All fictional artifacts must carry the label:

`SYNTHETIC — SIMULATED EVIDENCE`

A simulated artifact demonstrates the intended assessment method; it does not prove that a real control operated. Missing evidence is not automatically proof that a control does not exist. Where a rating relies on an assumption, the assumption and its effect on the rating must be documented.

## 10. Version and change control

This v1.0 baseline is frozen for consistent use during this engagement. Changes require a documented reason, approval by the assessment lead, a new version number, and an explanation of whether previously assessed risks require rescoring.

If a change materially affects scoring, preserve the original results and document the effect of rescoring. Do not silently rewrite earlier judgments.

### Change log

| Version | Status | Description |
|---|---|---|
| 1.0 | Frozen | Initial approved methodology, including risk scales, control effectiveness, decision rules, and governance authority. |
