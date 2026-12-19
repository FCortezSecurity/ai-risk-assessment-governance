# Access Control Configuration Summary

**Evidence ID:** EV-003  
**Document Version:** 1.0  
**Organization:** Northstar AI Solutions (fictional)  
**Related System:** FreightDoc AI  
**Document Owner:** Northstar Identity and Access Management Team  
**Document Date:** October 22, 2026  
**Evidence Status:** Received — Simulated

> **SYNTHETIC — SIMULATED EVIDENCE**  
> This artifact is fictional and was created solely for a portfolio-based AI risk assessment. It does not represent an actual provider configuration or verified implementation.

## 1. Purpose

This document summarizes the reported access control configuration for FreightDoc AI.

It describes authentication, user permissions, administrative access, and account lifecycle practices relevant to Rio Grande Freight Solutions' proposed use of the service.

## 2. Customer User Authentication

Northstar reports the following customer-facing authentication settings:

| Setting | Reported Configuration | Status |
|---|---|---|
| Individual user accounts | Required | Configured |
| Shared customer accounts | Prohibited by policy | Documented |
| Multi-factor authentication (MFA) | Required for all customer users | Configured |
| Password requirements | Minimum 12 characters | Configured |
| Account lockout | Enabled after repeated failed attempts | Configured |
| Session timeout | 30 minutes of inactivity | Configured |

The provider supplied a configuration summary but did not provide screenshots, configuration exports, or independent test results confirming these settings.

## 3. Role-Based Access Control

Northstar reports that FreightDoc AI uses role-based access permissions.

The following customer roles are described:

| Role | Reported Permissions |
|---|---|
| Standard User | Upload documents, view assigned processing results |
| Supervisor | Standard User permissions plus team-level activity visibility |
| Customer Administrator | Manage customer users, assign roles, and configure account settings |

Northstar states that access is restricted according to assigned responsibilities.

No detailed permission matrix or evidence of negative access testing was supplied.

## 4. Administrative Access

Northstar reports that production administrative access is restricted to authorized personnel.

Reported safeguards include:

- Approval before privileged access is granted.
- Individual administrator accounts.
- MFA for administrative access.
- Logging of privileged activities.
- Periodic review of privileged permissions.

However, the provider's most recent privileged access review was reported as completed approximately eight months before this document's date.

No review results, administrator inventory, or evidence of remediation for identified access issues were supplied.

## 5. Customer Account Lifecycle

Northstar states that customer administrators are responsible for notifying the provider when an account requires administrative support or termination.

The provider reports that customer administrators can disable individual user accounts through the service interface.

The provider has not supplied evidence demonstrating:

- Timely removal of access following employee termination.
- Periodic customer account recertification.
- Review of inactive customer accounts.
- Validation that disabled accounts cannot access previously available resources.

## 6. Provider Support Access

Northstar support personnel may receive temporary access to customer environments when troubleshooting requires it.

The provider states that support access is restricted to authorized personnel.

However, the following details were not supplied:

- Whether customer approval is required before support access.
- Maximum duration of temporary access.
- Whether access is automatically revoked.
- Whether customer administrators receive notifications.
- Whether support sessions are recorded and reviewed.

## 7. Assessment Limitations

This configuration summary is provider-reported information. It does not independently establish that the described settings are implemented or operating effectively.

Outstanding evidence includes:

- Actual authentication configuration exports.
- Role and permission matrix.
- Privileged account inventory.
- Recent access review records.
- Account termination and deprovisioning evidence.
- Support access approval and logging records.
- Results of access control testing.

## 8. Provider Statement

Northstar AI Solutions describes the settings in this summary as representative of its intended FreightDoc AI access control configuration.

Additional technical evidence may be required to verify implementation and operating effectiveness.

**End of Evidence Artifact**