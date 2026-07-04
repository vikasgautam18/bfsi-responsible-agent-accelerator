# Compliance Circular – Revised AML Transaction Thresholds and Escalation Triggers

**Circular Number:** CIR-AML-2026-002
**Document ID:** CIR-COMP-AML-2026-002
**Version:** 1.0
**Owner:** Chief Compliance Officer (CCO)
**Department:** Compliance – FCPU
**Issued On:** 20 January 2026
**Effective Date:** 01 February 2026
**Review Date:** 31 January 2027
**Classification:** Internal – Restricted
**Applicable To:** All Branches, FCPU, Digital Banking, Retail, Wholesale, Correspondent Banking, and Business Correspondent Channels
**References:** AML Policy v1.5 (POL-COMP-AML-015), AML Investigation SOP v2.0 (SOP-COMP-AML-INV-002)

---

## 1. Purpose

This Circular is issued to **override**:

- The scenario thresholds prescribed in Section 5 of AML Policy v1.5 (POL-COMP-AML-015); and
- The escalation trigger levels prescribed in Section 8 of AML Policy v1.5 and Section 10 of the AML Investigation SOP v2.0 (SOP-COMP-AML-INV-002).

The revisions follow:

- RBI Supervisory Advisory dated 10 January 2026 on tightening AML monitoring in the wake of rising mule account cases;
- FIU-IND Annual Assessment 2025 recommending sharper triggers on rapid movement and structuring;
- Internal thematic review (FCPU/2025/THM-04) which found that 41% of confirmed suspicious cases in FY 2024-25 first breached thresholds that were below the existing scenario limits.

## 2. Scope

This Circular applies to all customers, all channels, all products, and all monitoring scenarios currently active in the TMS.

## 3. Definitions

Terms carry the meaning assigned in AML Policy v1.5. Additional term:

| Term | Definition |
|---|---|
| **Trigger Level** | The minimum severity at which an alert / issue must be escalated. |

## 4. Revised Policy Statements (Overriding Clauses)

### 4.1 Revised Transaction Thresholds (Scenarios SC-01 to SC-06)

**Effective 01 February 2026, the following scenario thresholds shall apply, in supersession of Section 5 of AML Policy v1.5:**

| Scenario ID | Description | Low Risk (New) | Medium Risk (New) | High Risk (New) |
|---|---|---|---|---|
| SC-01 | Cash intensity anomaly (monthly agg.) | ≥ ₹15 L (was ₹25 L) | ≥ ₹8 L (was ₹15 L) | ≥ ₹3 L (was ₹5 L) |
| SC-02 | Rapid movement (in-out) | ≥ ₹10 L / 72 hrs (was ₹20 L) | ≥ ₹5 L / 48 hrs (was ₹10 L) | ≥ ₹2 L / 24 hrs (was ₹5 L) |
| SC-03 | Structuring pattern | ≥ 4 in 30 d (was 5) | ≥ 3 in 30 d (was 4) | ≥ 2 in 15 d (was 3) |
| SC-04 | Cross-border activity (single txn) | > USD 15,000 (was 25,000) | > USD 5,000 (was 10,000) | Any (unchanged) |
| SC-05 | Dormant reactivation | ≥ ₹2 L (was ₹5 L) | ≥ ₹1 L (was ₹2 L) | Any (unchanged) |
| SC-06 | Third-party deposit clustering (monthly) | ≥ 7 unique (was 10) | ≥ 4 unique (was 6) | ≥ 2 unique (was 3) |

### 4.2 Revised Escalation Trigger Levels

The four-level escalation model is retained; however, **trigger levels are tightened**:

| Trigger | Old Escalation Point | New Escalation Point (effective 01-Feb-2026) |
|---|---|---|
| Aging alert | > SLA | > 50% of SLA elapsed (early warning) → SLA breach mandatory L3 |
| High Risk case with material amount | Discretionary L2 → L3 | Mandatory direct L2 → L3 within 2 business days |
| PEP-linked alert | L2 discretion | Mandatory L3 review within 24 hours |
| Sanctions confirmed match | L3 | **L3 + L4 (CCO)** mandatory notification within 4 hours |
| Cross-border unusual pattern (SC-04) | L1 → L2 on discretion | Mandatory L1 → L2 within 1 business day |

### 4.3 Precedence

In the event of any inconsistency between this Circular and the AML Policy v1.5 or the AML Investigation SOP v2.0, **this Circular shall prevail** until it is either withdrawn or absorbed into the next version of the AML Policy.

All other provisions of AML Policy v1.5 and AML Investigation SOP v2.0 (including STR filing timelines, record retention, and governance forums) remain in force.

## 5. Business Justification

5.1 The mule account incidence increased 3.2× year-on-year in FY 2024-25. Median amount per mule flow (₹4.7 L) was well below existing High Risk SC-02 threshold of ₹5 L / 24 hrs, allowing significant flows to escape early detection.

5.2 The RBI Supervisory Advisory (10 January 2026) explicitly directs regulated entities to recalibrate thresholds to reflect the changing mule / layering topology.

5.3 Internal thematic review found that 41% of confirmed STRs in FY 2024-25 involved patterns that first breached thresholds 30–50% below the existing scenario limits.

5.4 Sharpened triggers materially reduce time-to-detection and align the Bank with industry-leading practice.

## 6. Transition Guidelines

### 6.1 System Configuration

- TMS scenario parameters shall be updated by IT Change Management on **28 January 2026**, in a controlled release window, and validated by FCPU Analytics on **29 January 2026**.
- Parallel run in shadow mode for 3 business days (29–31 January 2026) to size the incremental alert volume.

### 6.2 Capacity Ramp-Up

- Expected 42% increase in daily alert volume.
- FCPU headcount augmented by 24 FTEs approved by CCO on 12 January 2026.
- L1 QA sampling temporarily increased from 5% to 10% for the first 90 days.

### 6.3 Training

- Half-day refresher for all L1/L2 Analysts on the revised thresholds and escalation triggers, completed by **31 January 2026**.
- Recorded module for Branch Compliance Officers and RCOs.

### 6.4 Reporting

- New dashboard "AML-CIR-2026-002 Impact Monitor" published weekly to the Compliance Sub-Committee for the first 90 days.

## 7. Exception Handling

- **No exceptions** shall be granted to the tightened sanctions and PEP escalation triggers.
- Scenario threshold exceptions may be granted only at the customer segment level (not individual customer) by the Principal Officer, with CCO concurrence, valid for a maximum of 90 days.
- All exceptions tabled at the monthly Compliance Sub-Committee.

**Example (Impact):** A Medium Risk retail customer initiated a rapid movement pattern of ₹6.2 L credited and ₹6.0 L debited within 40 hours. Under AML Policy v1.5, no alert generated (below ₹10 L / 48 hrs). Under this Circular (Medium Risk SC-02 = ₹5 L / 48 hrs), alert triggered, L1 review initiated, and case escalated to L2 within 1 business day per revised trigger.

## 8. Non-Compliance Consequences

- Missed escalation within revised trigger windows shall be treated as a control failure and reported to the Compliance Sub-Committee.
- Repeat failures shall be reflected in the Analyst / Manager annual performance appraisal.
- Systemic breach shall be reported to the Executive Risk & Compliance Committee.

## 9. Approval Workflow

| Approval Stage | Authority | Date |
|---|---|---|
| Drafted by | Principal Officer (AML) | 05 January 2026 |
| Reviewed by | Head FCPU | 10 January 2026 |
| Approved by | Chief Compliance Officer | 14 January 2026 |
| Ratified by | Executive Risk & Compliance Committee | 17 January 2026 |
| Noted by | Audit Committee of the Board | 19 January 2026 |

## 10. Escalation Matrix (for interpretation of this Circular)

| Issue | L1 | L2 | L3 |
|---|---|---|---|
| Interpretation | RCO | Principal Officer | CCO |
| System readiness | IT Change Manager | Head Compliance Tech | CCO / CIO |
| Capacity constraints | FCPU Manager | Head FCPU | CCO |

## 11. Absorption & Withdrawal

This Circular shall be absorbed into AML Policy Version 1.6 (targeted 01 August 2026), post which the Circular shall stand withdrawn.

## 12. References

- AML Policy v1.5 (POL-COMP-AML-015) — Section 5 and Section 8 stand overridden
- AML Investigation SOP v2.0 (SOP-COMP-AML-INV-002) — Section 10 stands overridden
- RBI Supervisory Advisory dated 10 January 2026
- FIU-IND Annual Assessment 2025
- Internal Thematic Review FCPU/2025/THM-04

---

**Issued by:**
*Chief Compliance Officer*
For and on behalf of the Compliance Department

---

```json
{
  "document_id": "CIR-COMP-AML-2026-002",
  "document_name": "Compliance Circular – Revised AML Transaction Thresholds and Escalation Triggers",
  "document_type": "Circular",
  "version": "1.0",
  "effective_date": "2026-02-01",
  "department": "Compliance",
  "classification": "Internal",
  "supersedes": "POL-COMP-AML-015 v1.5 (partial override – thresholds & escalation triggers); SOP-COMP-AML-INV-002 v2.0 (partial override – escalation triggers)",
  "keywords": ["Circular", "AML", "Threshold Revision", "Escalation Triggers", "Structuring", "Rapid Movement", "Mule Accounts", "CIR-AML-2026-002", "Override"]
}
```
