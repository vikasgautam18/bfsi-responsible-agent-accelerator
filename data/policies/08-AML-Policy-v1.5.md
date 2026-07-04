# Anti-Money Laundering (AML) Policy

**Document ID:** POL-COMP-AML-015
**Version:** 1.5
**Owner:** Principal Officer (AML)
**Department:** Compliance – Financial Crime Prevention Unit (FCPU)
**Effective Date:** 01 October 2023
**Review Date:** 30 September 2025
**Classification:** Internal – Restricted
**Supersedes:** POL-COMP-AML-001, Version 1.0

---

## 1. Purpose

This Policy modernises the Bank's AML framework by introducing risk-based scoring, machine-driven monitoring, and multi-layered escalation, in line with the RBI Master Direction on KYC (as amended to 10 May 2021), FATF Recommendations, and the FIU-IND Compliance Guide (2022).

## 2. Scope

Bank-wide. Explicitly extends to digital on-boarding channels, wallets, UPI, and correspondent banking relationships.

## 3. Definitions

Retained from v1.0 with additions:

| Term | Definition |
|---|---|
| **CRR** | Customer Risk Rating — composite score per KYC Policy v2.0+. |
| **TMS** | Transaction Monitoring System — machine-learning / rule-based platform. |
| **Sanctions Screening** | Real-time / batch screening against UN, OFAC, EU, MHA (India), and internal watchlists. |
| **Scenario** | A parametrised alerting logic in the TMS. |
| **False Positive Rate (FPR)** | Ratio of non-actionable alerts to total alerts. |

## 4. Policy Statements

4.1 The Bank shall adopt a **risk-based approach** for AML monitoring, driven by the CRR (Low / Medium / High) from the KYC Policy.

4.2 A machine-driven **Transaction Monitoring System (TMS)** shall replace the earlier fixed-threshold model. Scenarios shall be calibrated at least annually, with tuning statistics reported to the Compliance Sub-Committee.

4.3 Sanctions screening shall be conducted:
- **Real-time** at on-boarding
- **Real-time** for all cross-border payments
- **Daily delta** against updated lists for existing customer base

4.4 STR filing timelines and record retention obligations from v1.0 remain unchanged.

4.5 Escalation follows a **four-level model** (Section 9).

## 5. Risk-Based Monitoring Scenarios (Illustrative)

| Scenario ID | Description | Low Risk | Medium Risk | High Risk |
|---|---|---|---|---|
| SC-01 | Cash intensity anomaly | Monthly aggregate ≥ ₹25 L | ≥ ₹15 L | ≥ ₹5 L |
| SC-02 | Rapid movement (in-out) | ≥ ₹20 L / 72 hrs | ≥ ₹10 L / 48 hrs | ≥ ₹5 L / 24 hrs |
| SC-03 | Structuring pattern | ≥ 5 sub-threshold in 30 d | ≥ 4 in 30 d | ≥ 3 in 15 d |
| SC-04 | Cross-border activity | > USD 25,000 | > USD 10,000 | Any |
| SC-05 | Dormant account activation | ≥ ₹5 L | ≥ ₹2 L | Any |
| SC-06 | Third-party deposit clustering | ≥ 10 unique / month | ≥ 6 unique / month | ≥ 3 unique / month |

Thresholds are indicative; production values are maintained in the TMS Scenario Register (TMS-SR-001).

## 6. Machine Monitoring & Analytics

- TMS uses a hybrid of rule engines and unsupervised anomaly detection (isolation forests, peer-group deviation).
- Model risk governance per RBI Model Risk Guidance: annual validation by Model Risk Management (MRM) team.
- Alert prioritisation via a Risk-Weighted Score (RWS) = CRR weight × Scenario severity × Amount factor.

## 7. Sanctions & Adverse Media

- Real-time screening at on-boarding via the Screening Engine (fuzzy matching, threshold 85%).
- Daily delta screening of the entire customer base.
- Adverse media screening (weekly) for High Risk and PEP customers.

## 8. Process Sections

### 8.1 Alert Lifecycle

1. TMS generates alert; auto-triaged by RWS.
2. **Level 1** — FCPU Analyst reviews within 3 business days.
3. **Level 2** — FCPU Manager escalates cases with material suspicion.
4. **Level 3** — Principal Officer decides on STR filing.
5. **Level 4** — CCO for regulatory disclosure / exit.

### 8.2 STR Filing

- Draft prepared by Level 2 Analyst; reviewed by Manager.
- Approval by Principal Officer.
- Filed on FINnet within 7 days of establishing suspicion.

### 8.3 Case Closure

Closures documented with rationale, evidence links, and reviewer identity. Random 5% sample independently re-reviewed monthly.

## 9. Escalation Layers (Four-Level Model)

| Level | Handler | Focus |
|---|---|---|
| L1 | FCPU Analyst | Alert review, initial disposition |
| L2 | FCPU Manager | Complex cases, cross-scenario patterns |
| L3 | Principal Officer | STR decisions, regulatory reporting |
| L4 | CCO / Designated Director | Exits, board reporting, regulator engagement |

## 10. Exception Handling

- No exception permitted in STR filing timelines.
- Scenario tuning changes require documented business justification, MRM validation, and CCO approval.

**Example (Scenario in Action):** A Medium Risk salaried customer received four inward NEFT credits of ₹2.3 L each within 5 days, followed by same-day outward transfers to unrelated beneficiaries. SC-02 (rapid movement) triggered; RWS elevated. L2 review revealed lack of business rationale; source of funds enquiry inconclusive; STR filed on day 11 of establishing suspicion.

## 11. Risk Classification

Aligned with KYC Policy v2.0+ (Low / Medium / High). AML monitoring intensity scales with the customer's CRR.

## 12. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| Scenario tuning | FCPU Analytics | MRM | CCO |
| STR filing | L2 Analyst | FCPU Manager | Principal Officer |
| Account exit on AML | RCO | Principal Officer | CCO |
| Sanctions delisting request | FCPU Analyst | FCPU Manager | Principal Officer |

## 13. Training

- FCPU staff: 40 hours per annum, including TMS scenario deep-dives.
- All staff: annual AML e-learning + phishing / mule account awareness.

## 14. Governance & Reporting

- Monthly report to Compliance Sub-Committee (alerts, STRs, FPR, tuning changes).
- Quarterly report to Executive Risk & Compliance Committee.
- Annual independent audit of the AML framework.

## 15. References

- Prevention of Money Laundering Act, 2002 and PML Rules, 2005
- RBI Master Direction – KYC (as amended)
- FIU-IND Compliance Guide, 2022
- FATF Recommendations 10, 20, 21
- Internal KYC Policy v2.0 / v2.1 (POL-COMP-KYC-002 / 003)
- AML Policy v1.0 (POL-COMP-AML-001) – superseded
- AML Investigation SOP v2.0 (SOP-COMP-AML-INV-002)

---

```json
{
  "document_id": "POL-COMP-AML-015",
  "document_name": "Anti-Money Laundering Policy",
  "document_type": "Policy",
  "version": "1.5",
  "effective_date": "2023-10-01",
  "department": "Compliance",
  "classification": "Internal",
  "supersedes": "POL-COMP-AML-001 v1.0",
  "keywords": ["AML", "Risk Scoring", "CRR", "TMS", "Machine Monitoring", "Sanctions Screening", "Escalation Layers", "STR", "Scenario", "FIU-IND", "PMLA"]
}
```
