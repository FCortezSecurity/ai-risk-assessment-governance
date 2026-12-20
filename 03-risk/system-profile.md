# AI System Profile

**Document ID:** SP-001  
**Version:** 0.1 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)  
**System:** FreightDoc AI  
**AI Service Provider:** Northstar AI Solutions (fictional)  
**Assessment:** AI Risk Assessment & Governance Engagement

> **SYNTHETIC — SIMULATED ASSESSMENT DOCUMENT**  
> This profile describes a fictional AI system and business environment. Statements identified as assumptions have not been independently verified.

## 1. System purpose

FreightDoc AI is a proposed third-party SaaS application intended to assist Rio Grande Freight Solutions employees with processing freight and customs-related documents.

The system is intended to extract selected information, summarize document contents, and classify document types or selected shipment information.

Its business purpose is to reduce manual document-processing effort and improve employee productivity.

The system is an assistive tool. It is not intended to replace employee judgment or independently make legally binding, financial, customs, or shipment-release decisions.

## 2. Business process and intended use

The proposed workflow is:

1. An employee receives a freight or customs-related document.
2. The employee accesses FreightDoc AI through a browser-based SaaS interface.
3. The employee submits the document for AI-assisted processing.
4. The AI service processes the document and returns extracted fields, summaries, or classifications.
5. The employee compares the AI-generated output against the original document.
6. The employee corrects, rejects, or accepts the output as appropriate.
7. Verified information may then be used in the relevant business process.

The employee is responsible for verifying AI-generated information before downstream business use.

## 3. AI system capabilities

The assessed use case includes:

- Extraction of selected fields from commercial invoices, bills of lading, and packing lists.
- Summarization of document contents.
- Classification of document types and selected shipment information.
- Generation of outputs for employee review.

The assessment does not assume that these capabilities operate accurately or consistently. Their performance and associated safeguards require supporting evidence.

## 4. Users and stakeholders

| Stakeholder | Role |
|---|---|
| Freight and customs employees | Submit documents and review AI outputs. |
| Business Process Owner | Oversees the business workflow and operational monitoring. |
| IT/Security Lead | Coordinates security assessment, evidence review, and remediation. |
| COO | Final deployment approval authority and designated approver for High residual risks. |
| Northstar AI Solutions | Operates and maintains the external AI SaaS service. |

## 5. Information processed

The proposed workflow may process:

- Commercial invoices.
- Bills of lading.
- Packing lists.
- Customer and shipment information.
- Customs-related business information.
- Employee-submitted documents.
- AI-generated summaries, extracted fields, and classifications.

The precise data classification, sensitivity, and volume have not been independently established.

## 6. System architecture and dependencies

The assumed architecture uses a browser-based SaaS interface operated by Northstar AI Solutions.

Northstar operates and manages its own underlying AI model and supporting processing environment.

The proposed architecture does not include direct integration with Rio Grande's transportation management, customs, or financial systems.

External dependencies may include:

- Cloud infrastructure and storage providers.
- Security monitoring services.
- Customer support services.
- Other provider-managed subprocessors.

The identities, locations, access privileges, and security arrangements of these dependencies require further evidence.

## 7. Human oversight and decision authority

AI-generated outputs are advisory.

Employees are expected to verify extracted information and other AI-generated outputs against the original source documents.

The proposed system must not independently:

- Submit customs declarations.
- Make legally binding customs classifications.
- Authorize payments.
- Release shipments.
- Modify authoritative business records.

The existence and effectiveness of these restrictions must be evaluated through configuration evidence, procedures, and operational records.

## 8. Security and governance considerations

The assessment will evaluate the following areas:

- User authentication and privileged access.
- Data confidentiality, retention, and deletion.
- Provider access to customer information.
- AI model data use and potential training or service-improvement activities.
- Logging, monitoring, and incident detection.
- Provider incident response and customer notification.
- Subprocessor transparency and third-party assurance.
- Human review effectiveness.
- Employee acceptable-use requirements and training.
- AI-specific risks, including incorrect outputs and malicious instructions embedded in submitted documents.

## 9. Key evidence limitations

The current evidence package consists of synthetic documents created for this assessment.

Provider statements and configuration summaries are not independently verified implementation evidence.

The following areas remain particularly important:

- Actual data residency and processing locations.
- Technical enforcement of data-use restrictions.
- Effectiveness of access controls and privileged-access oversight.
- Completeness and integrity of processing logs.
- Effectiveness of human review.
- Provider incident notification commitments.
- Subprocessor identities and contractual safeguards.
- Independent assurance scope and results.

These limitations must be reflected in subsequent findings and risk ratings.

## 10. Assessment status

**Status:** Draft — Initial system profile established.

This profile is based on the engagement charter, assessment scope, system architecture, and synthetic evidence package.

It establishes the system context for evidence analysis and risk identification. It does not represent confirmation that the proposed system or its safeguards are production-ready.