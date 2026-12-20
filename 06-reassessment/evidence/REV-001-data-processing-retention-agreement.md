# Updated Data Processing and Retention Agreement

**Evidence ID:** REV-001  
**Version:** 1.0 — Simulated Executed Addendum  
**Related Remediation:** RA-001 — Customer Data Handling and AI Data-Use Restrictions  
**Related Finding:** F-001 — Customer Data Handling and AI Data-Use Restrictions  
**Related Risk:** R-001 — Customer Information Exposure and Unauthorized Data Use  
**Provider:** Northstar AI Solutions (fictional)  
**Customer:** Rio Grande Freight Solutions (fictional)  
**Effective Date:** November 16, 2026

> **SYNTHETIC — SIMULATED REMEDIATION EVIDENCE**  
> This fictional agreement is created solely for a portfolio assessment. It does not represent a real contract, legal review, or executed agreement.

## 1. Purpose and scope

This addendum establishes data processing, retention, deletion, access, and protection requirements for customer information submitted to FreightDoc AI.

It supplements the provider's original data processing and retention statement (EV-002), which did not adequately define several important data handling requirements.

The requirements apply to commercial invoices, bills of lading, packing lists, extracted fields, AI-generated summaries, processing records, and other customer information handled through the FreightDoc AI service.

## 2. Permitted processing

Northstar AI Solutions may process customer information only to:

- Provide the contracted FreightDoc AI document-processing service.
- Generate requested document extractions, summaries, and classifications.
- Maintain service availability, security, and operational reliability.
- Investigate and resolve authorized customer support requests.

Customer information must not be used for unrelated commercial purposes.

## 3. Retention requirements

| Data category | Maximum retention | Requirement |
|---|---:|---|
| Uploaded source documents | 30 days | Automatically deleted after the retention period unless a documented exception applies. |
| AI-generated outputs | 30 days | Retained only to support the requested service. |
| Processing and security logs | 90 days | Must exclude document contents unless specifically required for a documented security purpose. |
| Backup copies | 60 days after primary deletion | Must expire through the documented backup lifecycle. |
| Support case attachments | 30 days after case closure | Must be restricted to authorized support personnel. |

Retention periods must be documented and applied consistently.

Any exception requires a documented business justification, approval, and defined expiration date.

## 4. Deletion requirements

Northstar AI Solutions must:

- Support customer-requested deletion of documents and associated outputs.
- Complete approved deletion requests within 10 business days.
- Remove applicable information from active production storage.
- Allow backup copies to expire through the defined backup retention process.
- Provide written confirmation of completed deletion requests.

Deletion confirmation must identify the request, completion date, and data categories covered.

The provider must disclose any information that cannot be deleted immediately and explain the reason and expected expiration.

## 5. Data residency and processing locations

Northstar AI Solutions must disclose the countries and regions in which customer information is stored or processed.

Customer information must be processed and stored in the United States unless Rio Grande Freight Solutions provides written approval for another location.

The provider must notify the customer before making a material change to an approved processing location.

## 6. AI model data use

Northstar AI Solutions must not use customer documents, extracted information, or generated outputs to train or fine-tune general-purpose AI models.

Customer information may not be used for model improvement, evaluation datasets, or other secondary AI development purposes without prior written customer authorization.

Any approved exception must document:

- The specific data involved.
- The intended purpose.
- The retention period.
- Access restrictions.
- Whether information will be de-identified.
- The customer's approval.

## 7. Provider personnel access

Access to customer information must be limited to authorized personnel with a legitimate operational or security purpose.

Provider personnel access must:

- Require individual accounts.
- Use strong authentication.
- Be approved and limited to the necessary duration.
- Be logged with the user identity, access time, and purpose.
- Be revoked when no longer required.

Support personnel must not access customer documents merely for convenience or general product review.

## 8. Security and incident notification

Northstar AI Solutions must maintain safeguards designed to protect customer information against unauthorized access, disclosure, alteration, and loss.

The provider must notify Rio Grande Freight Solutions within 24 hours after confirming a security incident that materially affects customer information or the confidentiality, integrity, or availability of FreightDoc AI.

The notification must include available information about:

- The nature of the incident.
- Known or suspected data affected.
- Relevant dates and duration.
- Containment and investigation activities.
- Customer actions recommended by the provider.

Updates must be provided as the investigation progresses.

## 9. Subprocessors

Northstar AI Solutions must maintain an up-to-date subprocessor inventory identifying each subprocessor's legal name, processing location, service purpose, and categories of information accessed.

The provider must notify Rio Grande Freight Solutions at least 30 days before adding or materially changing a subprocessor.

Subprocessors must be subject to written data protection and security obligations appropriate to their responsibilities.

## 10. Evidence and verification requirements

Northstar AI Solutions must provide reasonable supporting evidence upon customer request, subject to appropriate confidentiality restrictions.

Examples include:

- Data retention and deletion configuration summaries.
- Deletion completion records.
- Data residency statements.
- AI data-use restrictions.
- Privileged access review records.
- Subprocessor inventories.
- Relevant independent assurance materials.

A contractual commitment alone does not establish that the corresponding technical or operational control is implemented effectively.

## 11. Simulated execution record

| Party | Role | Simulated approval date |
|---|---|---|
| Rio Grande Freight Solutions | Chief Operating Officer | November 16, 2026 |
| Northstar AI Solutions | Director of Security and Compliance | November 16, 2026 |

**Status:** Simulated approval recorded.

## 12. Evidence limitations

This artifact establishes documented contractual requirements within the simulation. It does not independently demonstrate that Northstar AI Solutions has:

- Implemented the specified retention and deletion configurations.
- Verified deletion from backups.
- Enforced the stated data residency restrictions.
- Technically prevented secondary AI model data use.
- Enforced personnel access restrictions.
- Met the incident notification requirement in an actual event.

Those requirements need separate technical, operational, or assurance evidence.

**Assessment conclusion:** REV-001 strengthens the documented data processing requirements associated with RA-001. Implementation and operating effectiveness remain subject to further evidence review.