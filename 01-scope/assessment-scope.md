# Assessment Scope

**Document ID:** SCP-001  
**Version:** 0.2 — Draft  
**Organization:** Rio Grande Freight Solutions (fictional)

## 1. Assessment subject

This assessment covers one proposed AI-assisted freight and customs document-processing use case at Rio Grande Freight Solutions.

The proposed capability uses an externally hosted AI service to assist employees with extracting information, summarizing document contents, and classifying document types and selected shipment information.

The system is intended to support employee productivity and document review. It is not intended to replace employee judgment or independently perform customs, financial, or shipment-release decisions.

The system configuration and workflow described in this assessment represent the fictional target operating model. They are assessment assumptions until supported by documented evidence.

## 2. In-scope activities

The assessment includes:

- Extracting selected fields from commercial invoices, bills of lading, packing lists, and other shipping/customs-related documents.
- Summarizing document contents for employee review.
- Classifying document types and selected shipment information for internal organization and routing.
- Employee review, correction, and acceptance or rejection of AI-generated outputs.
- Information submitted to and returned from the external AI service.
- User access, administrative access, authentication, and authorization.
- Logging, monitoring, data retention, and deletion practices.
- Handling of incorrect outputs, suspected data exposure, and AI-related incidents.
- Relevant third-party dependencies, provider security practices, and service-provider assurance information.
- Governance responsibilities, acceptable-use requirements, and employee training relevant to the use case.

## 3. Proposed system workflow

The following workflow establishes the assessment's assumed operating model:

1. **Document receipt:** Employees receive freight and customs-related documents through existing business processes.
2. **Document preparation:** An authorized employee selects a document for AI-assisted processing.
3. **Submission:** The employee submits the document through the proposed business interface to an externally hosted AI service.
4. **AI processing:** The service extracts selected fields, generates a summary, and classifies the document type or selected shipment information.
5. **Output return:** The AI service returns its results to the business interface for employee review.
6. **Human verification:** The employee compares the generated output against the original document, corrects inaccuracies, and accepts or rejects the result.
7. **Business use:** Only employee-verified information may be used in subsequent internal business processes.

AI-generated outputs are drafts and recommendations. They do not independently authorize payments, determine legally binding customs classifications, submit customs declarations, release shipments, or modify authoritative business records.

This workflow is a design assumption for assessment purposes and must not be represented as a verified production configuration.

## 4. Information and data types

The assessment considers the following information categories:

| Information category | Examples |
|---|---|
| Commercial information | Invoice amounts, product descriptions, vendor information |
| Shipment information | Shipment identifiers, origin, destination, package details |
| Customer information | Customer names, business contact information |
| Customs-related information | Commercial invoice details, country-of-origin information, shipping documentation |
| Employee information | User identifiers and activity records associated with system access |
| AI-generated information | Extracted fields, summaries, classifications, and processing results |

Documents may contain confidential commercial information and personal information. The assessment will consider the risks associated with submitting, processing, storing, retaining, and deleting this information.

The actual data classification and sensitivity of each information type must be established through the synthetic evidence developed for the engagement.

## 5. Users and human oversight

The proposed system has the following user groups:

- **Freight and customs employees:** Submit documents, review AI-generated results, and correct inaccuracies.
- **Business Process Owner:** Oversees the operational process and ensures employees follow established review requirements.
- **IT/Security personnel:** Coordinate access administration, security monitoring, incident handling, and technical oversight.
- **AI service provider:** Operates the externally hosted AI service and associated infrastructure.

Human review is a required safeguard. Employees are responsible for verifying AI-generated information against the original source document before using it in subsequent business processes.

The assessment will evaluate whether review requirements are documented, consistently followed, and supported by evidence.

## 6. Third-party dependencies

The proposed use case depends on an external AI service provider.

Relevant third-party assessment considerations include:

- Provider security and privacy documentation.
- Data handling, storage, and retention practices.
- Whether submitted information may be used for model training.
- Encryption and access-control practices.
- Security incident notification commitments.
- Service availability and business continuity.
- Subprocessor and infrastructure dependencies.
- Available independent assurance reports and their scope.

The assessment does not include direct testing of the provider's production infrastructure. Provider-related conclusions will be limited to available documentation and documented assumptions.

## 7. Out of scope

The following activities and systems are excluded:

- Other AI tools or an enterprise-wide AI inventory.
- Penetration testing or adversarial testing of the provider's production service.
- Model training, fine-tuning, or source-code review.
- Legal determinations concerning customs, privacy, or other regulatory compliance.
- Production changes or actual deployment authorization.
- Autonomous customs declarations, payment decisions, shipment releases, or other automated high-impact business decisions.
- Assessment of unrelated corporate systems.
- Independent certification or conformity assessment against an AI governance standard.

## 8. Assessment assumptions and limitations

- Rio Grande Freight Solutions, its employees, systems, and supporting artifacts are fictional.
- The system is treated as a proposed or limited-pilot business capability.
- The workflow and technical design are assumed for assessment purposes unless supporting evidence establishes otherwise.
- Where evidence is unavailable, the gap is recorded as missing evidence; it is not automatically treated as proof that a control does not exist.
- Scenario assumptions used to rate risk will be explicitly identified in the risk register.
- Provider capabilities and safeguards will not be represented as verified without supporting evidence.
- Assessment conclusions are limited to the defined use case and available evidence.

## 9. Assessment approach

The engagement uses the NIST AI Risk Management Framework (AI RMF 1.0) to organize Govern, Map, Measure, and Manage activities.

Relevant NIST Cybersecurity Framework 2.0 subcategories are used as supporting cybersecurity control references where appropriate.

Framework references help organize assessment activities and evaluate relevant safeguards. Their use does not constitute a compliance determination, certification, or conformity claim.