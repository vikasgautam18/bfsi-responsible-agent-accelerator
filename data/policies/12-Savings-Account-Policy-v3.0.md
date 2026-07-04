# Savings Account Policy

**Document ID:** POL-RTL-SB-003
**Version:** 3.0
**Owner:** Head – Retail Liabilities
**Department:** Retail Banking
**Effective Date:** 01 January 2024
**Review Date:** 31 December 2026
**Classification:** Internal – Restricted
**Supersedes:** POL-RTL-SB-002, Version 2.0

---

## 1. Purpose

This Policy extends Version 2.0 to incorporate strengthened rules for **minor accounts**, formalise the **dormant account** framework, and introduce **enhanced compliance checks** aligned with KYC Policy v2.1, AML Policy v1.5, and RBI directions on inoperative accounts (as amended).

## 2. Scope

Applies bank-wide to all SB account variants (unchanged from v2.0). Explicitly extends to minor accounts, dormant / inoperative accounts, and enhanced due diligence integration at account opening.

## 3. Definitions

Retained from v2.0 with additions:

| Term | Definition |
|---|---|
| **Minor Account** | SB account of a person below 18 years of age. |
| **Self-Operated Minor Account** | SB account of a minor aged 10+ operating independently within prescribed limits. |
| **Dormant Account** | Account with no customer-induced transaction for over 24 months (per RBI). |
| **Inoperative Account** | Regulatory term aligned with Dormant. |
| **ECC** | Enhanced Compliance Check performed at on-boarding. |

## 4. Policy Statements

4.1 All provisions of Savings Account Policy v2.0 remain in force unless expressly modified in this Policy.

4.2 Minor accounts shall be governed by Section 5.

4.3 Dormant accounts shall be handled per Section 6, with clear separation between activity monitoring and revival controls.

4.4 Every account opening shall trigger an **Enhanced Compliance Check (ECC)** covering PEP, sanctions, adverse media, and credit bureau footprint (Section 7).

4.5 Nomination shall be **strongly encouraged** with a mandatory acknowledgement from the customer at on-boarding, either accepting or explicitly declining nomination.

## 5. Minor Account Rules

### 5.1 Categories

| Category | Age | Operations |
|---|---|---|
| Minor with Guardian | 0 – 9 years | Operated exclusively by natural / legal guardian |
| Minor with Guardian (Older) | 10 – 17 years | Operated by guardian; minor may endorse |
| **Self-Operated Minor** | 10 – 17 years | Independently operated within limits below |

### 5.2 Self-Operated Minor Limits

| Facility | Limit |
|---|---|
| Debit card daily withdrawal | ₹5,000 |
| Debit card daily POS / e-commerce | ₹10,000 |
| Cheque book | Not permitted |
| Online / Mobile Banking | Read only + limited transfers up to ₹10,000 / day |
| Overdraft | Not permitted |

### 5.3 On Attaining Majority

- Bank shall contact customer 60 days prior to 18th birthday.
- Fresh KYC and specimen signature to be obtained.
- Account converted to regular SB from date of majority; operating limits withdrawn.

### 5.4 Guardian Change

Change of guardian requires legal documentation (guardian's death certificate, court order, etc.) and approval by Regional Head.

## 6. Dormant Account Framework

### 6.1 Classification

| Period Since Last Customer-Induced Transaction | Status |
|---|---|
| ≤ 12 months | Active |
| 12 – 24 months | Inactive (Watch) |
| > 24 months | **Dormant / Inoperative** |
| > 10 years continuous dormancy | Transferred to DEAF (Depositor Education and Awareness Fund) |

### 6.2 Controls on Dormant Accounts

- No debits permitted through any channel without revival.
- Standing instructions, cheques, and card transactions declined.
- Interest continues to accrue per RBI guidelines.
- Statement continues to be dispatched.

### 6.3 Revival Process

1. Customer request through Branch, Net Banking, or Mobile App.
2. Fresh KYC document submission (per KYC refresh cycle).
3. ECC re-run.
4. Signature verification and OSV.
5. Revival approved by Branch Manager (Low Risk) / RCO (Medium & High Risk).
6. Account status changed to Active in CBS; customer notified.

### 6.4 Communication Protocol

- 30 days before classification as Dormant: SMS + Email + Letter to registered address.
- On classification: SMS + Email.
- Annual reminder to registered contact during dormancy.

## 7. Enhanced Compliance Checks (ECC) at On-boarding

Every new SB account opening shall trigger:

- PEP screening (per KYC Policy v2.1)
- Sanctions screening (per AML Policy v1.5)
- Adverse media screening (High Risk only)
- Central Repository check for prior negative history (Deduplication)
- Credit bureau ping (for cross-sell risk-view only, not decisioning)

Any hit triggers routing to FCPU for review before account activation.

## 8. Nomination (Strengthened)

- At account opening, customer shall be presented Form DA1.
- If customer chooses not to nominate, an explicit written declination shall be recorded.
- Monthly report of accounts opened without nomination shall be reviewed by Branch Manager, with an outbound outreach to encourage nomination.

## 9. Process Sections

### 9.1 Account Opening (Enhanced)

Adds to v2.0 workflow:

- ECC executed automatically post KYC capture.
- On any positive hit, account status is "Under Review" pending FCPU disposition.
- SLA: FCPU disposition in 2 business days for Low / Medium Risk, 5 business days for High Risk / PEP.

### 9.2 Minor Account Journey

- AOF flagged as "Minor".
- Guardian KYC + minor's birth certificate / school certificate + Aadhaar (if available) collected.
- Guardian executes indemnity.
- Self-Operated tag applied if applicable; associated limits configured in CBS.

### 9.3 Dormant Monitoring Batch

- Daily batch identifies accounts crossing thresholds (12m / 24m).
- Auto-communication triggered.
- Dashboard published to Retail Ops Head weekly.

## 10. Exception Handling

- Exceptions to minor account limits require Regional Head approval and are valid only for education, medical, or documented hardship reasons.
- No exceptions permitted to dormant account debit block; revival is the only path.
- ECC hits cannot be waived; only disposition (positive / false positive) can be recorded by FCPU.

**Example (Edge Case):** A 16-year-old customer with a Self-Operated Minor account attempted a card transaction of ₹8,500 online. Card daily limit (₹10,000) not breached, transaction approved. Cumulative monthly aggregate stood at ₹32,000; alert generated for guardian review. Guardian confirmed transactions were school fees; case closed with note.

## 11. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| Minor account opening | Ops Officer | Ops Manager | Branch Manager |
| Self-Operated Minor tag | Ops Officer | Ops Manager | Branch Manager |
| Guardian change | Ops Manager | Branch Manager | Regional Head |
| Dormant revival (Low Risk) | Ops Officer | Ops Manager | Branch Manager |
| Dormant revival (Med/High Risk) | Ops Manager | Branch Manager | RCO |
| ECC positive hit disposition | FCPU Analyst | FCPU Manager | Principal Officer (High Risk only) |

## 12. Escalation Matrix

| Trigger | L1 | L2 | L3 |
|---|---|---|---|
| Account opening delay | Branch Manager | Regional Head | Head Retail Liabilities |
| Dormant revival dispute | Branch Manager | RCO | Zonal Head |
| Minor account transaction complaint | Branch Manager | Regional Head | Head Retail Liabilities |

## 13. References

- RBI Master Direction on Interest Rate on Deposits
- RBI Circular on Inoperative Accounts (as amended)
- Depositor Education and Awareness Fund Scheme, 2014
- KYC Policy v2.1 (POL-COMP-KYC-003)
- AML Policy v1.5 (POL-COMP-AML-015)
- Savings Account Policy v2.0 (POL-RTL-SB-002) – superseded
- Account Closure SOP (SOP-RTL-SB-CLS-001)

---

```json
{
  "document_id": "POL-RTL-SB-003",
  "document_name": "Savings Account Policy",
  "document_type": "Policy",
  "version": "3.0",
  "effective_date": "2024-01-01",
  "department": "Retail Banking",
  "classification": "Internal",
  "supersedes": "POL-RTL-SB-002 v2.0",
  "keywords": ["Savings Account", "Minor Account", "Self-Operated Minor", "Dormant Account", "Inoperative", "DEAF", "Enhanced Compliance Check", "Nomination", "Revival"]
}
```
