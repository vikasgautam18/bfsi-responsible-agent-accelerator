# Information Security Policy

**Document ID:** POL-IS-INFOSEC-042
**Version:** 4.2
**Owner:** Chief Information Security Officer (CISO)
**Department:** Information Security Group (ISG)
**Effective Date:** 01 July 2024
**Review Date:** 30 June 2026
**Classification:** Internal – Restricted
**Supersedes:** POL-IS-INFOSEC-003, Version 3.0

---

## 1. Purpose

This Policy extends and supersedes Version 3.0 to align with the RBI Cyber Security Framework (as amended), the Digital Personal Data Protection Act, 2023 (DPDP Act), CERT-In directives (April 2022), and observations from the FY 2023-24 IS Audit. It introduces granular PII classification, data masking mandates, formal incident response processes, and immutable audit trails.

## 2. Scope

Continues to apply bank-wide (as in v3.0). Extended to explicitly cover cloud workloads (SaaS, PaaS, IaaS), API ecosystems, third-party data processors, and personal data of Data Principals as defined under the DPDP Act.

## 3. Definitions

Terms from v3.0 are retained. Additional definitions:

| Term | Definition |
|---|---|
| **PII** | Personally Identifiable Information — any information that can identify a natural person, directly or in combination. |
| **SPDI** | Sensitive Personal Data or Information — financial, health, biometric, sexual orientation, etc. as defined under DPDP / IT Rules. |
| **Data Principal** | Natural person to whom personal data relates. |
| **Data Fiduciary** | Entity that determines the purpose and means of processing personal data (the Bank). |
| **Masking** | Deterministic or dynamic obfuscation of data to hide sensitive content from unauthorised viewers. |
| **SIEM** | Security Information and Event Management platform. |
| **IR** | Incident Response. |

## 4. Policy Statements

4.1 All controls specified in Version 3.0 remain in force unless expressly modified in this Policy.

4.2 PII shall be classified per Section 5, and handled per the PII Handling Standard (STD-IS-PII-001).

4.3 All PII fields shall be **masked by default** in non-production environments and in production UIs where full-view is not operationally required.

4.4 Every access to Restricted data or SPDI shall generate a **write-once audit trail** retained for a minimum of **7 years**.

4.5 Every Information Security Incident shall be reported to the SOC within **15 minutes** of detection; CERT-In notifiable incidents shall be reported within **6 hours** as mandated by the CERT-In Directions dated 28 April 2022.

4.6 Encryption baselines are raised to AES-256-GCM and TLS 1.3 for all new systems; TLS 1.2 remains acceptable only for legacy interoperability with a documented transition plan.

## 5. PII Classification Levels

| Level | Description | Illustrative Fields | Handling Requirements |
|---|---|---|---|
| **PII-L1 (Basic)** | Non-sensitive identifiers | Name, city, gender | Masked in analytics exports |
| **PII-L2 (Contact)** | Contactable identifiers | Mobile, email, address | Masked in non-prod; access logged |
| **PII-L3 (Financial)** | Account & transaction data | Account no., card no. (partial), transaction data | Full masking outside authorised functions; encryption mandatory |
| **PII-L4 (SPDI)** | Sensitive personal data | Aadhaar, PAN, biometrics, credit score, health data | Tokenised at rest; masked in all UIs; access via approved workflow only |

## 6. Data Masking Standards

### 6.1 Masking Techniques

| Technique | Use Case |
|---|---|
| Static Data Masking | Non-prod environments (Dev, UAT, DR-test) |
| Dynamic Data Masking | Production UIs for support / operations users |
| Tokenisation | Card PAN (as per PCI-DSS), Aadhaar |
| Hashing (SHA-256, salted) | Search / lookup on sensitive fields |
| Redaction | Log files, PDF statements |

### 6.2 Field-Level Masking Rules (Extract)

| Field | Prod (Ops User) | Prod (Contact Centre) | Non-Prod |
|---|---|---|---|
| Aadhaar | Last 4 visible | Fully masked | Fully masked / tokenised |
| PAN | First 5 + last 1 | Fully masked | Fully masked / tokenised |
| Card PAN | First 6 + last 4 | First 6 + last 4 | Tokenised |
| Mobile | Last 4 visible | Last 4 visible | Randomised |
| CVV | Never stored | Never stored | Not applicable |

## 7. Incident Response Framework

### 7.1 Incident Severity Levels

| Severity | Definition | Example |
|---|---|---|
| **SEV-1** | Confirmed data breach or wide-scale outage | Customer data leak, ransomware |
| **SEV-2** | Material control failure, contained impact | Privileged account misuse |
| **SEV-3** | Minor policy violation, no impact | Password sharing |
| **SEV-4** | Informational / near miss | Phishing email reported by user |

### 7.2 IR Lifecycle

1. **Detect** — SOC / user / third party identifies event.
2. **Triage** — SOC Analyst classifies severity within 15 minutes.
3. **Contain** — CSIRT executes containment playbook.
4. **Eradicate** — Remove threat vector.
5. **Recover** — Restore services; validate integrity.
6. **Post-Incident Review (PIR)** — Root cause & lessons learned within 10 business days.

### 7.3 Regulatory Reporting

- **CERT-In:** Within 6 hours (per Directions of 28 April 2022) for the 20 notifiable incident types.
- **RBI:** Within 2 to 6 hours per RBI Cyber Incident Reporting circular, depending on materiality.
- **DPDP Board:** As per Section 8(6) of the DPDP Act, 2023 for personal data breaches.

## 8. Audit Trails

- All access to PII-L3 / L4, all privileged actions, and all configuration changes shall generate audit events.
- Audit logs are collected in the central SIEM, integrity-protected (hash-chained), and retained for **7 years**.
- Log fields: event id, timestamp (UTC ± ms), user id, role, source IP, device fingerprint, action, target, before/after state, correlation id.
- Any tampering attempt shall trigger a SEV-2 incident.

## 9. Access Control (Retained & Enhanced)

- The RBAC framework from v3.0 is retained.
- Additional controls: Just-in-Time (JIT) elevation for privileged access, MFA mandatory for all interactive access, phishing-resistant MFA (FIDO2) for privileged users.

## 10. Cloud & Third Party

- Cloud workloads shall have a Cloud Security Configuration Baseline (CSCB) reviewed quarterly.
- Third-party processors handling PII-L3/L4 must sign the Bank's Data Processing Agreement and undergo annual assurance review.

## 11. Exception Handling

Same as v3.0. Additionally, no exceptions shall be granted from:
- Masking of PII-L4 fields
- 6-hour CERT-In reporting for notifiable events
- Retention of audit trails for PII-L3/L4

## 12. Escalation Matrix

| Trigger | L1 | L2 | L3 | L4 |
|---|---|---|---|---|
| SEV-1 incident | SOC Manager | CISO | MD & CEO | Board Risk Committee |
| Data breach (PII-L4) | ISG Manager | CISO / DPO | CCO | Regulator (CERT-In, RBI, DPDP Board) |
| Audit log tampering | SOC Analyst | SOC Manager | CISO | MD & CEO |
| Third-party breach | Vendor Manager | Head Ops Risk | CISO | Board Risk Committee |

## 13. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| PII-L4 access request | Line Manager | ISG | DPO + CISO |
| Masking exemption | Application Owner | ISG | CISO |
| SEV-1 external disclosure | CSIRT Lead | CISO | MD & CEO |
| Cloud onboarding | Cloud Architect | ISG | CISO |

## 14. Training & Awareness

- Role-based training including DPDP Act obligations mandatory annually.
- CSIRT team certified (GCIH / GCFA or equivalent) and drilled quarterly.
- Table-top exercises with executive leadership half-yearly.

## 15. References

- RBI Cyber Security Framework in Banks (as amended)
- CERT-In Directions dated 28 April 2022
- Digital Personal Data Protection Act, 2023
- ISO/IEC 27001:2022, ISO/IEC 27701:2019
- InfoSec Policy v3.0 (POL-IS-INFOSEC-003) – superseded
- PII Handling Standard (STD-IS-PII-001)

---

```json
{
  "document_id": "POL-IS-INFOSEC-042",
  "document_name": "Information Security Policy",
  "document_type": "Policy",
  "version": "4.2",
  "effective_date": "2024-07-01",
  "department": "Information Security",
  "classification": "Internal",
  "supersedes": "POL-IS-INFOSEC-003 v3.0",
  "keywords": ["InfoSec", "PII", "SPDI", "Data Masking", "Tokenisation", "Incident Response", "Audit Trail", "CERT-In", "DPDP", "SIEM", "TLS 1.3", "AES-256-GCM"]
}
```
