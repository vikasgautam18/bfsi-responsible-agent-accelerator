# AML Investigation Standard Operating Procedure (SOP)

**Document ID:** SOP-COMP-AML-INV-002
**Version:** 2.0
**Owner:** Head – Financial Crime Prevention Unit (FCPU)
**Department:** Compliance – FCPU
**Effective Date:** 01 December 2023
**Review Date:** 30 November 2025
**Classification:** Internal – Restricted
**Governing Policy:** AML Policy v1.5 (POL-COMP-AML-015)

---

## 1. Purpose

This SOP defines the end-to-end operational workflow for handling AML alerts — from generation in the Transaction Monitoring System (TMS) through investigation, reporting, and closure — pursuant to the AML Policy v1.5 and the KYC Policy v2.1.

## 2. Scope

Applies to all FCPU Analysts, Managers, and supervising officers involved in alert investigation across TMS scenarios, sanctions screening, adverse media, and manual referrals.

## 3. Definitions

| Term | Definition |
|---|---|
| **Alert** | A system-generated indication of a potentially suspicious activity. |
| **Case** | A grouping of one or more alerts for a customer, treated as a single investigation. |
| **Disposition** | Final decision on an alert (True Positive with STR, True Positive without STR, False Positive, Escalate). |
| **SLA** | Service Level Agreement — timeline within which action is required. |

## 4. Alert Generation

### 4.1 Sources

- TMS scenario alerts (batch, daily)
- Sanctions screening hits (real-time / daily delta)
- Adverse media hits (weekly)
- Manual referrals from Branch, RCO, Internal Audit
- Regulator / FIU-IND requests

### 4.2 Auto-Enrichment

Each alert is enriched with:
- Customer 360° view (KYC data, CRR, tenure)
- 12-month transaction history
- Related-party graph (up to 2 hops)
- Prior alerts, prior STRs, prior case notes

## 5. Investigation Workflow

### 5.1 Level 1 – Analyst Review

**SLA:** 3 business days from alert generation.

Steps:
1. Open case in the Case Management System (CMS).
2. Review enrichment data and scenario logic that triggered the alert.
3. Check for false-positive indicators (known salary credit, recurring EMI, tax refund, IPO refund, etc.).
4. Attempt customer contact only if permitted by scenario type (tipping-off rules apply).
5. Record disposition — with a minimum 250-word rationale for material decisions.

**Decision Matrix:**

| Observation | Suggested Action |
|---|---|
| Fully explained by CRR profile + KYC + prior history | Close as False Positive |
| Partially explained; some anomaly | Request more information (RMI) |
| Unexplained + material amount + risk indicators | Escalate to L2 |
| Sanctions confirmed match | Immediate freeze + Escalate to L3 |

### 5.2 Level 2 – Manager Review

**SLA:** 5 business days from L2 receipt.

- Reviews L1 rationale, consults customer relationship team (without tipping off).
- Assesses cross-scenario patterns and links to prior cases.
- Decides on continued investigation, closure, or escalation to Principal Officer.

### 5.3 Level 3 – Principal Officer Decision

**SLA:** 3 business days from L3 receipt.

- Final decision on STR filing.
- STR draft approved and filed on FINnet within 7 days of establishing suspicion (statutory limit).
- Coordinates with Business for exit consideration if warranted.

## 6. Investigation Scenarios (Illustrative)

### 6.1 Structuring Scenario

Customer deposits cash of ₹9.5 L on three consecutive days across two branches. Aggregate ₹28.5 L in 3 days.

- **Trigger:** SC-03 Structuring pattern
- **Analysis:** 12-month history shows average monthly deposit of ₹4 L; sudden spike.
- **Action:** L1 unable to reconcile with customer's declared profile (small trader); escalated to L2; L2 confirmed structuring; STR filed.

### 6.2 Rapid Movement Scenario

₹18 L credited via IMPS from three unrelated senders on Day 1; ₹17.8 L debited via three RTGS transfers on Day 2 to two new beneficiaries.

- **Trigger:** SC-02 Rapid movement
- **Analysis:** Customer is a High Risk retail customer; sender / beneficiary graph shows no economic linkage.
- **Action:** Escalated to L3; STR filed; account placed on transaction hold pending exit review.

### 6.3 Dormant Reactivation

Savings account dormant for 26 months; ₹6 L cash deposit on reactivation day.

- **Trigger:** SC-05 Dormant activation
- **Analysis:** Customer explained inheritance from deceased parent; provided legal heir certificate.
- **Action:** RMI closed; disposition: False Positive with documentation retained.

## 7. Closure Process

- Every case shall have a **final disposition note** and a **checklist confirmation** signed by the L1 Analyst and L2 Manager.
- 5% of False Positive closures shall be independently re-reviewed by the QA team monthly.
- Cases closed as True Positive with STR shall have the STR reference, filing date, and FIU-IND acknowledgement recorded.

## 8. SLAs (Consolidated)

| Stage | SLA (Business Days) |
|---|---|
| L1 review | 3 |
| L2 review | 5 |
| L3 review | 3 |
| STR filing (from suspicion) | 7 (statutory) |
| RMI response wait | 10 |
| Total case lifecycle (target) | ≤ 21 |

## 9. Exception Handling

- Any SLA breach shall be flagged in the daily aging report to the Head FCPU.
- SLA extensions may be granted by the Principal Officer for cases requiring external inputs, subject to a maximum of 15 additional days.
- No exception is permitted on the 7-day statutory STR filing timeline.

## 10. Escalation Matrix

| Trigger | L1 | L2 | L3 | L4 |
|---|---|---|---|---|
| Aging alert (> SLA) | FCPU Analyst | FCPU Manager | Head FCPU | Principal Officer |
| Regulatory query | L2 Analyst | FCPU Manager | Principal Officer | CCO |
| Tipping-off concern | L1 Analyst | FCPU Manager | Principal Officer | CCO |
| Sanctions confirmed | L1 Analyst | FCPU Manager | Principal Officer | CCO / Designated Director |

## 11. Records & Audit

- Case files retained for **5 years** post closure.
- CMS logs are immutable and retained for 7 years.
- Internal Audit sample-tests investigations annually.

## 12. References

- AML Policy v1.5 (POL-COMP-AML-015)
- KYC Policy v2.1 (POL-COMP-KYC-003)
- FIU-IND Reporting Guidelines
- CMS User Manual
- TMS Scenario Register (TMS-SR-001)

---

```json
{
  "document_id": "SOP-COMP-AML-INV-002",
  "document_name": "AML Investigation Standard Operating Procedure",
  "document_type": "SOP",
  "version": "2.0",
  "effective_date": "2023-12-01",
  "department": "Compliance",
  "classification": "Internal",
  "supersedes": "",
  "keywords": ["AML", "Investigation", "SOP", "Alert Lifecycle", "STR", "Case Management", "SLA", "TMS", "Escalation", "Closure"]
}
```
