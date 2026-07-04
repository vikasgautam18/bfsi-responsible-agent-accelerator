# Anti-Money Laundering (AML) Policy

**Document ID:** POL-COMP-AML-001
**Version:** 1.0
**Owner:** Principal Officer (AML)
**Department:** Compliance – Financial Crime Prevention Unit (FCPU)
**Effective Date:** 01 April 2018
**Review Date:** 31 March 2021
**Classification:** Internal – Restricted

---

## 1. Purpose

This Policy establishes the Bank's framework for prevention, detection, and reporting of money laundering and terrorist financing activities, in accordance with the Prevention of Money Laundering Act, 2002 (PMLA), the PML Rules, 2005, and the RBI Master Direction on KYC.

## 2. Scope

Applies to all branches, business channels, product lines, employees, and outsourced service providers involved in customer on-boarding, transaction processing, and monitoring.

## 3. Definitions

| Term | Definition |
|---|---|
| **Money Laundering** | Process of concealing the origin of illegally obtained funds. |
| **STR** | Suspicious Transaction Report filed with FIU-IND. |
| **CTR** | Cash Transaction Report — cash transactions of ₹10 lakh and above. |
| **FIU-IND** | Financial Intelligence Unit – India. |
| **Principal Officer** | Officer designated under PMLA, responsible for AML compliance. |
| **Designated Director** | A Whole-Time Director designated for PMLA compliance. |

## 4. Policy Statements

4.1 The Bank shall not knowingly permit the use of its channels for money laundering or terrorist financing.

4.2 A Principal Officer and a Designated Director shall be appointed per Rule 7 of PML Rules.

4.3 The Bank shall report to FIU-IND:
- **CTR** — all cash transactions ≥ ₹10 lakh, by the 15th of the following month.
- **STR** — within 7 days of establishing suspicion.
- **CCR** — Counterfeit Currency Reports as detected.
- **NTR** — Non-profit Organisation Transaction Reports as applicable.

4.4 Records shall be preserved for **5 years** from cessation of the transaction or relationship.

## 5. Fixed Thresholds for Alerting

At this policy version, the Bank operates on a fixed-threshold model. Alerts are generated when a transaction breaches the following thresholds:

| Rule ID | Description | Threshold |
|---|---|---|
| R-01 | Cash deposit in a single day | ≥ ₹10 lakh |
| R-02 | Cash withdrawal in a single day | ≥ ₹10 lakh |
| R-03 | Aggregate cash deposits in a month | ≥ ₹25 lakh |
| R-04 | Inward remittance (foreign) in a single transaction | ≥ USD 15,000 |
| R-05 | Outward remittance (foreign) in a single transaction | ≥ USD 25,000 |
| R-06 | Sudden activation of a dormant account (transaction) | ≥ ₹5 lakh |
| R-07 | Rapid movement — credit followed by debit within 48 hours | ≥ ₹10 lakh |

## 6. Suspicious Transaction Indicators

- Structuring — multiple sub-threshold transactions to avoid reporting.
- Rapid pass-through of funds with no business rationale.
- Transactions inconsistent with customer profile (occupation, income).
- Reluctance to provide KYC or source of funds.
- Frequent third-party deposits without linkage.

## 7. Process Sections

### 7.1 Alert Generation

- Alerts triggered daily in the batch-based Alert Monitoring System (AMS).
- Alert queue routed to FCPU Analyst pool.

### 7.2 Analyst Review

1. Analyst reviews customer profile, past transactions, and KYC record.
2. Categorises alert as True Positive, False Positive, or Requires More Information.
3. Documents decision in the case file.

### 7.3 STR Filing

- If confirmed suspicious, STR is drafted and reviewed by FCPU Manager.
- STR is approved by the Principal Officer.
- Filed with FIU-IND on the FINnet portal within 7 days.

## 8. Exception Handling

- Any deviation from reporting timelines shall be reported to the Principal Officer with root cause.
- Under no circumstances shall an STR filing be waived; delay is not deviation.

**Example:** A customer at Kanpur branch deposited ₹9.5 lakh in cash on three consecutive days. R-03 threshold breached in the monthly window. Alert reviewed, structuring pattern confirmed, STR filed on the 6th day.

## 9. Risk Classification

Under v1.0, the Bank does not maintain a formal customer risk rating for AML purposes. All customers are subject to the same fixed threshold monitoring.

## 10. Escalation Matrix

| Trigger | L1 | L2 | L3 |
|---|---|---|---|
| Alert requiring further review | FCPU Analyst | FCPU Manager | Principal Officer |
| STR-worthy activity | FCPU Manager | Principal Officer | CCO |
| Regulatory query | FCPU Manager | Principal Officer | Designated Director |

## 11. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| STR filing | FCPU Analyst | FCPU Manager | Principal Officer |
| CTR filing | Central Ops | Central Ops Manager | Principal Officer |
| Account exit on AML grounds | RCO | Principal Officer | CCO |

## 12. Training

- All customer-facing staff: annual AML/KYC training.
- FCPU staff: dedicated AML certification within 6 months of joining.

## 13. Record Keeping

- Case files, alert reviews, STRs, and CTRs preserved for 5 years post relationship end / filing date.

## 14. References

- Prevention of Money Laundering Act, 2002
- PML (Maintenance of Records) Rules, 2005
- RBI Master Direction – KYC
- FIU-IND Reporting Guidelines
- Internal KYC Policy (POL-COMP-KYC-001)

---

```json
{
  "document_id": "POL-COMP-AML-001",
  "document_name": "Anti-Money Laundering Policy",
  "document_type": "Policy",
  "version": "1.0",
  "effective_date": "2018-04-01",
  "department": "Compliance",
  "classification": "Internal",
  "supersedes": "",
  "keywords": ["AML", "PMLA", "STR", "CTR", "FIU-IND", "Fixed Thresholds", "Structuring", "Cash Transaction", "Principal Officer"]
}
```
