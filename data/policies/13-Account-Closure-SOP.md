# Account Closure Standard Operating Procedure (SOP)

**Document ID:** SOP-RTL-SB-CLS-001
**Version:** 1.0
**Owner:** Head – Retail Operations
**Department:** Retail Banking – Operations
**Effective Date:** 01 March 2024
**Review Date:** 28 February 2026
**Classification:** Internal – Restricted
**Governing Policies:** Savings Account Policy v3.0 (POL-RTL-SB-003), KYC Policy v2.1 (POL-COMP-KYC-003), AML Policy v1.5 (POL-COMP-AML-015)

---

## 1. Purpose

This SOP defines the end-to-end operational workflow for closure of Savings Bank accounts — customer-initiated, Bank-initiated, and closure on death — including mandatory KYC and AML validation, and exception handling.

## 2. Scope

Applies to all Savings Bank account variants covered under the Savings Account Policy v3.0. Excludes NRI accounts (separate SOP).

## 3. Definitions

| Term | Definition |
|---|---|
| **Customer-Initiated Closure** | Closure requested by the account holder(s). |
| **Bank-Initiated Closure** | Closure driven by non-compliance, dormancy, AML exit, or risk decision. |
| **Deceased Case** | Closure and settlement following the death of the sole account holder. |
| **KYC Validation** | Re-verification that current KYC is valid, refreshed, and unresticted. |

## 4. Trigger Types

| Trigger | Description | Governing Rule |
|---|---|---|
| Customer request | Written request via branch, netbanking, or app | Savings Account Policy §7 (v2.0), §5 (v3.0) |
| Charges dispute | Customer chooses to close after dispute | Same |
| Dormancy > 10 years | Transfer to DEAF | Savings Account Policy v3.0 §6 |
| AML exit | Recommendation from FCPU | AML Policy v1.5 §12 |
| KYC non-compliance | Refresh not completed beyond 180 days | KYC Policy v2.1 §8 |
| Legal / regulatory order | Court, LEA, or regulator direction | Legal SOP |
| Deceased sole holder | Death of account holder | Savings Account Policy v2.0 §6.3 |

## 5. Steps to Close Account – Customer Initiated

### 5.1 Request Capture

1. Customer submits Account Closure Form (Form ACF-01) at Branch **or** initiates request via Net Banking / Mobile App with OTP + additional factor.
2. Ops Officer verifies signatures and captures the reason for closure (mandatory drop-down for MIS).
3. Ops Officer confirms request with all joint holders for joint accounts.

### 5.2 KYC Validation Before Closure (Mandatory)

- Verify that KYC record is up-to-date per KYC Policy v2.1.
- If KYC is due for refresh (per risk-based schedule), a **light refresh** is completed at closure with:
  - Fresh OVD sighting (OSV)
  - Confirmation of current address
  - PEP / Sanctions screening
- Purpose: to avoid transferring stale KYC into CKYCR at the tail-end of the relationship.

### 5.3 AML Validation

- FCPU flag check: if any open case / alert exists, closure is put on hold pending FCPU disposition.
- No closure permitted while an STR is under review for the account.

### 5.4 Product & Facility Closure

Sequence:

1. Standing instructions cancelled.
2. Cheque book / debit card surrendered or blocked; ATM card destroyed on-site if presented.
3. UPI / third-party mandates de-linked.
4. Nominee record archived.
5. Locker (if any) confirmed to be closed separately (Locker Closure SOP).

### 5.5 Balance Settlement

- Residual balance paid by:
  - Cheque / DD in favour of account holder
  - NEFT / RTGS / IMPS to another account of the holder in any bank (post name-match validation)
- No cash payout above regulatory cash handling thresholds; per RBI cash handling and TDS rules.

### 5.6 Account Status & Recordkeeping

- CBS status set to "Closed"; effective closure date recorded.
- Closure acknowledgement dispatched via SMS + Email.
- Physical / scanned closure packet archived per Record Retention Policy (5 years post closure).

## 6. Bank-Initiated Closure

### 6.1 AML Exit

- Approved per AML Policy §12 (Maker – RCO, Checker – Principal Officer, Approver – CCO).
- 15-day advance notice to customer, unless regulatorily prohibited from disclosure.
- Balance refunded via banker's cheque; unclaimed amounts routed per SOP.

### 6.2 KYC Non-Compliance

- Sequence: partial freeze (60 days) → full freeze (180 days) → closure notice (post 365 days).
- Notice period: 30 days minimum before closure.

### 6.3 DEAF Transfer

- After 10 years of continuous dormancy, balance transferred to DEAF.
- Account remains reclaimable by customer / nominee / heir subject to DEAF Scheme rules.

## 7. Deceased Case Closure

1. Death certificate received; account marked "Deceased" in CBS.
2. Debits blocked; credits (e.g., pension arrears) allowed.
3. Claim received on Form DC-01 from nominee / legal heirs.
4. Depending on account operating instructions and nomination:

| Scenario | Payee | Documentation |
|---|---|---|
| Single account with nominee | Nominee | Claim form, death certificate, ID proof |
| Single account without nominee | Legal heirs | Claim form, death certificate, succession certificate / letter of administration / probate |
| Joint (Either or Survivor) | Survivor | Claim form, death certificate |
| Joint (Jointly) with nominee | Survivor + nominee (of deceased) | Claim form, death certificate, joint indemnity |

5. Payment made within **15 working days** of complete documentation.
6. Account closed post settlement.

## 8. SLA Summary

| Activity | SLA (Working Days) |
|---|---|
| Closure request acknowledgement | T+0 |
| Customer-initiated closure completion | T+3 |
| Deceased claim settlement (complete docs) | T+15 |
| AML exit notice → closure | 15 days notice + T+3 |
| Balance refund via NEFT/RTGS | Same day post closure |

## 9. Exception Handling

- Closure with negative balance (fees outstanding) requires waiver approval by Branch Manager or write-off (>₹5,000) by Regional Head.
- Closure without physical customer visit (bed-ridden / abroad) requires notarised affidavit + video KYC, approved by Regional Head.
- Closure where nominee and legal heir disagree: referred to Legal Cell; account frozen pending resolution.

**Example (Edge Case):** A customer at Coimbatore branch requested closure. On KYC validation, the record was 34 months old and due for refresh (Low Risk, 36-month cycle). Branch performed a light refresh, sighted current Aadhaar, re-ran PEP screening (clean), and completed closure with balance settlement via NEFT within T+2 days. Refresh + closure both captured in CBS and CKYCR.

## 10. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| Customer-initiated closure | Ops Officer | Ops Manager | Branch Manager |
| Deceased claim | Ops Officer | Ops Manager | Branch Manager (up to ₹5 L), Regional Head (> ₹5 L) |
| AML exit | RCO | Principal Officer | CCO |
| KYC non-compliance closure | Ops Manager | Branch Manager | RCO |
| Negative balance waiver | Ops Manager | Branch Manager | Regional Head |
| Legal dispute closure | Branch Manager | Legal Cell | Regional Head |

## 11. Escalation Matrix

| Trigger | L1 | L2 | L3 |
|---|---|---|---|
| Closure delay > SLA | Branch Manager | Regional Head | Head Retail Ops |
| Deceased claim dispute | Branch Manager | Legal Cell | Regional Head |
| AML exit escalation | RCO | Principal Officer | CCO |
| Charges dispute at closure | Branch Manager | Zonal Head Retail | Head Retail Liabilities |

## 12. References

- Savings Account Policy v3.0 (POL-RTL-SB-003)
- Savings Account Policy v2.0 (POL-RTL-SB-002) — historical
- KYC Policy v2.1 (POL-COMP-KYC-003)
- AML Policy v1.5 (POL-COMP-AML-015)
- DEAF Scheme, 2014
- Record Retention Policy (POL-OPS-REC-001)
- Locker Closure SOP (SOP-RTL-LKR-CLS-001)

---

```json
{
  "document_id": "SOP-RTL-SB-CLS-001",
  "document_name": "Account Closure Standard Operating Procedure",
  "document_type": "SOP",
  "version": "1.0",
  "effective_date": "2024-03-01",
  "department": "Retail Banking",
  "classification": "Internal",
  "supersedes": "",
  "keywords": ["Account Closure", "SOP", "KYC Validation", "AML Exit", "Deceased Claim", "Nominee", "Legal Heir", "DEAF", "Dormant"]
}
```
