# Information Security Policy

**Document ID:** POL-IS-INFOSEC-003
**Version:** 3.0
**Owner:** Chief Information Security Officer (CISO)
**Department:** Information Security Group (ISG)
**Effective Date:** 01 April 2020
**Review Date:** 31 March 2023
**Classification:** Internal – Restricted

---

## 1. Purpose

This Policy establishes the baseline controls for protecting the confidentiality, integrity, and availability of information assets across the Bank, in alignment with the RBI Master Direction on Information Technology Framework for NBFCs / Banks, ISO/IEC 27001:2013, and the Bank's Cyber Security Framework (Board approved dated 12 March 2019).

## 2. Scope

Applies to all Bank employees, contractors, third-party vendors, interns, and any personnel who access, process, transmit, or store Bank information, whether on Bank-owned or personal devices, from any location.

Applicable to all information assets: applications (CBS, Internet Banking, Mobile Banking), infrastructure (servers, network devices, endpoints, cloud), data repositories, and physical records.

## 3. Definitions

| Term | Definition |
|---|---|
| **Information Asset** | Any data, system, application, or infrastructure of value to the Bank. |
| **Data Owner** | Business Head accountable for the classification and access decisions of a data set. |
| **Data Custodian** | IT / Operations team responsible for implementing security controls prescribed by the Data Owner. |
| **CIA** | Confidentiality, Integrity, Availability. |
| **RBAC** | Role-Based Access Control. |
| **Encryption at Rest / in Transit** | Cryptographic protection of stored / transmitted data using approved algorithms. |

## 4. Policy Statements

4.1 All information assets shall be classified per Section 5 by the respective Data Owner within 30 days of creation.

4.2 Access to information assets shall be granted on a **need-to-know** and **least-privilege** basis using RBAC.

4.3 All data classified **Confidential** and above shall be encrypted at rest and in transit using Bank-approved algorithms (AES-256, TLS 1.2+).

4.4 All privileged access shall be routed through the Privileged Access Management (PAM) solution with session recording.

4.5 Passwords shall meet minimum complexity — 12 characters, mixed case, digits, symbols — and shall be rotated every 90 days.

4.6 No production data shall be used in non-production environments without written approval of the Data Owner and CISO.

## 5. Data Classification

| Class | Description | Examples |
|---|---|---|
| **Public** | Information intended for public disclosure | Marketing brochures, published rates |
| **Internal** | For internal Bank use only | Internal memos, org charts |
| **Confidential** | Sensitive business information | Financial statements pre-publication, vendor contracts |
| **Restricted** | Highly sensitive; unauthorised disclosure would cause material harm | Customer transaction data, credentials, cryptographic keys |

Handling requirements per class are prescribed in the Data Handling Standard (STD-IS-DH-001).

## 6. Access Control

### 6.1 User Access Lifecycle

1. **Provisioning:** Access requests raised in Identity Management System (IdM) by Line Manager, approved by Data Owner.
2. **Modification:** On role change, access is auto-recertified within 15 days.
3. **De-provisioning:** All access revoked on the last working day; batch and privileged access within 4 hours.
4. **Recertification:** Half-yearly campaign for all users; quarterly for privileged accounts.

### 6.2 Access Control Matrix (Illustrative)

| Role | CBS Read | CBS Write | HRMS | Internet Banking Admin | DB Direct |
|---|---|---|---|---|---|
| Teller | ✔ | ✔ (own branch) | Self-service only | ✘ | ✘ |
| Branch Manager | ✔ | ✔ (approvals) | Team view | ✘ | ✘ |
| IT Support L2 | ✔ (read only) | ✘ | ✘ | ✔ (change mgmt) | Via PAM only |
| DBA | ✘ | ✘ | ✘ | ✘ | ✔ (via PAM, audited) |

## 7. Cryptography

- Approved algorithms: AES-256 (symmetric), RSA-2048 or higher (asymmetric), SHA-256 (hashing).
- Key management via Hardware Security Module (HSM), FIPS 140-2 Level 3 or higher.
- Deprecated: DES, 3DES, MD5, SHA-1, TLS 1.0/1.1.

## 8. Endpoint & Network Security

- All endpoints hardened per CIS Benchmarks Level 1 minimum.
- Anti-malware (EDR) mandatory on all endpoints and servers.
- Network segmentation between Core Banking, DMZ, Corporate, and Guest zones.
- Firewalls, IPS, and Web Proxy deployed and monitored 24×7 by SOC.

## 9. Process Sections

### 9.1 Change Management

All changes to production systems shall be raised via the ITSM tool, reviewed by Change Advisory Board (CAB), and executed only within approved windows.

### 9.2 Vulnerability Management

- Monthly VA scans on all production infrastructure.
- Annual VAPT for all critical applications and Internet-facing assets.
- Remediation SLAs: Critical – 15 days, High – 30 days, Medium – 60 days.

## 10. Exception Handling

- Exceptions to this Policy require a documented business justification, compensating controls, and approval by CISO.
- Validity of any exception shall not exceed 6 months; renewals require fresh review.

**Example:** A legacy Treasury application was unable to support TLS 1.2 due to vendor product limitations. A compensating control (dedicated VLAN with source-restricted ACLs and enhanced network monitoring) was approved by CISO for 6 months pending vendor upgrade.

## 11. Risk Classification

| Risk Level | Description | Response SLA |
|---|---|---|
| Critical | Exploit in the wild, no compensating control | 24 hours |
| High | Material impact possible | 15 days |
| Medium | Limited impact | 60 days |
| Low | Cosmetic / theoretical | Next release |

## 12. Escalation Matrix

| Trigger | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Unauthorised access attempt | SOC Analyst | SOC Manager | CISO |
| Malware outbreak | IT Operations | Head IT Ops | CISO |
| Data leakage suspicion | ISG Analyst | Head ISG | CISO / CCO |

## 13. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| Standard access request | Requestor | Line Manager | Data Owner |
| Privileged access | Requestor | ISG | CISO |
| Policy exception | Application Owner | ISG | CISO |

## 14. Training & Awareness

- Annual mandatory Information Security e-learning for all staff.
- Phishing simulation quarterly; failure requires remedial training.

## 15. References

- RBI Cyber Security Framework in Banks – 2 June 2016
- ISO/IEC 27001:2013
- Internal IT Policy (POL-IT-001)
- Data Handling Standard (STD-IS-DH-001)

---

```json
{
  "document_id": "POL-IS-INFOSEC-003",
  "document_name": "Information Security Policy",
  "document_type": "Policy",
  "version": "3.0",
  "effective_date": "2020-04-01",
  "department": "Information Security",
  "classification": "Internal",
  "supersedes": "",
  "keywords": ["InfoSec", "Data Classification", "Access Control", "RBAC", "Encryption", "AES-256", "TLS", "PAM", "Cryptography"]
}
```
