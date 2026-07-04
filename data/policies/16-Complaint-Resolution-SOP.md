# Complaint Resolution Standard Operating Procedure (SOP)

**Document ID:** SOP-CS-GRV-001
**Version:** 1.0
**Owner:** Head – Customer Service Operations
**Department:** Customer Service
**Effective Date:** 01 June 2024
**Review Date:** 31 May 2026
**Classification:** Internal – Restricted
**Governing Policy:** Customer Grievance Redressal Policy v2.0 (POL-CS-GRV-002)

---

## 1. Purpose

This SOP operationalises the Customer Grievance Redressal Policy v2.0 by defining the **ticket lifecycle**, **resolution workflow**, and **escalation triggers** for customer complaints across all channels.

## 2. Scope

Applies to all complaint handlers, Team Leads, Product Owners, Zonal Nodal Officers, and the Principal Nodal Officer (PNO). Extends to complaints received from any Bank-owned channel and those referred from Internal / RBI Ombudsman.

## 3. Definitions

Terms carry the meaning assigned in the Customer Grievance Redressal Policy v2.0.

## 4. Ticket Lifecycle

### 4.1 Lifecycle Stages

| Stage | System State | Owner |
|---|---|---|
| Created | NEW | CMS / Handler |
| Acknowledged | ACK | L1 Handler |
| Under Investigation | INV | L1 Handler |
| Awaiting Customer | AWCUST | L1 Handler |
| Awaiting Third Party | AWTP | L1 Handler |
| Resolved – Awaiting Confirmation | RESOLV | L1 Handler |
| Closed | CLOSED | L1 Handler |
| Escalated – L2 | ESC-L2 | Zonal Nodal Officer |
| Escalated – L3 | ESC-L3 | PNO |
| IO Review | IO | Internal Ombudsman |
| Reopened | REOPEN | L1 / L2 |

### 4.2 State Transitions

- NEW → ACK: automatic on ticket creation.
- ACK → INV: handler starts investigation within 1 working day.
- INV → RESOLV: on handler proposing resolution to customer.
- RESOLV → CLOSED: on customer confirmation, or after 5 working days of silence with reminder.
- Any state → ESC-L2 / L3: on customer request or SLA breach.
- Proposed rejection → IO: mandatory before customer communication.

## 5. Resolution Workflow

### 5.1 Receipt

1. Complaint captured in CMS via omni-channel intake (Branch, Contact Centre, Email, Web, App, Social Media, Chatbot).
2. NLP model suggests category, product, and sentiment; handler validates.
3. Unique ticket ID (format: BNK-YYYYMM-######) generated.
4. Acknowledgement (SMS + Email) with ticket ID and expected resolution date.

### 5.2 Investigation

- Handler retrieves customer 360°, transaction trace, prior tickets.
- If information required from customer, ticket state moved to AWCUST; reminder auto-triggered every 3 working days (max 2 reminders).
- If information required from another bank / NPCI / vendor, ticket state moved to AWTP with reference number logged.

### 5.3 Resolution & Confirmation

- Handler drafts resolution note (mandatory fields: root cause, action taken, customer impact, compensation if any).
- Team Lead approves resolutions involving compensation.
- Customer notified of resolution; ticket moved to RESOLV.
- Ticket closed on customer confirmation or after 5 working days of no response (with reminder).

### 5.4 Compensation Guidelines (Illustrative)

| Scenario | Compensation |
|---|---|
| Failed ATM txn – debit not reversed within T+5 | ₹100 per day of delay per RBI |
| Failed UPI txn – reversal delay | Per NPCI Turn Around Time framework |
| Cheque return charge levied in error | Reversal + goodwill ₹250 |
| Service failure causing customer inconvenience | Goodwill up to ₹1,000 (Team Lead), ₹5,000 (Product Head) |

## 6. Escalation Triggers

Automatic in CMS:

| Trigger | Auto-Escalation |
|---|---|
| SLA breach on standard complaint (10 wd) | L1 → L2 |
| SLA breach on complex complaint (21 wd) | L1 → L2 |
| Customer dissatisfaction flag | L1 → L2 |
| No progress > 7 calendar days without update | L1 → Team Lead + notify L2 |
| Repeat complaint on same issue within 90 days | Auto-tag "Repeat"; L2 review |
| High-value dispute (> ₹1 L) | Direct L2 |
| Fraud-linked | L1 → Fraud Ops + parallel L2 |
| Social media escalation | Direct L2 + Communications team |
| Proposed rejection | Mandatory IO referral |

Manual:

- Customer request for escalation shall always be honoured; ticket moved to next level.

## 7. Ombudsman-Referred Tickets

- Received via PNO desk; captured in CMS with tag "RBI-OMB".
- Investigation and response consolidated by PNO within Ombudsman-specified timeline.
- Award, if any, actioned by PNO within 30 days.

## 8. Reopens

- A closed ticket may be reopened within 30 days of closure on customer request, or up to 90 days at Team Lead's discretion for repeat issues.
- Beyond 90 days, a fresh ticket is raised with linkage to the original.

## 9. Example Scenarios

### 9.1 Failed UPI Transaction

- Customer transferred ₹4,500 via UPI; recipient did not receive but sender debited.
- L1 (Digital Banking) checks UPI reference; NPCI ticket raised as AWTP.
- Reversal received on day 3; credited to customer; ticket moved to RESOLV.
- Compensation as per NPCI TAT rules if delay warrants.
- Closed on day 5 upon customer confirmation.

### 9.2 Unauthorised Card Transaction

- Customer disputes card transaction of ₹18,000.
- L1 blocks card, raises chargeback with network.
- Provisional credit within 10 working days per RBI Limited Liability framework.
- Final resolution post chargeback outcome (up to 90 days per network).
- Interim updates every 15 days.

### 9.3 Rude Staff Conduct

- Customer complains about behaviour at branch.
- L1 (Branch Manager) reviews CCTV, interviews staff, apologises to customer.
- Corrective action per HR policy.
- Resolution communicated in writing.
- If customer dissatisfied → escalated to L2 (Zonal HR + Zonal Nodal).

### 9.4 Deemed Rejection Path

- Customer claims charge reversal; investigation confirms charge was correctly levied.
- Handler proposes rejection.
- Case referred to IO with full documentation.
- IO agrees with Bank's position.
- Final response to customer with reasoning and right-of-appeal to RBI Ombudsman.

## 10. Exception Handling

- Where the customer is unreachable (invalid contact details), 3 attempts across channels shall be made before closing "Unable to Contact".
- For legal / regulatory matters, tickets are transferred to Legal Cell and paused in CMS.
- Complaints involving suspected fraud follow parallel Fraud Investigation SOP.

## 11. Approval Workflow

| Activity | Maker | Checker | Approver |
|---|---|---|---|
| Standard resolution | Handler | Team Lead | — |
| Compensation ≤ ₹1,000 | Handler | Team Lead | — |
| Compensation > ₹1,000 up to ₹5,000 | Team Lead | Product Head | — |
| Compensation > ₹5,000 up to ₹1 L | Product Head | Head Customer Service | — |
| Compensation > ₹1 L | Head Customer Service | CCO | MD & CEO |
| Reopen > 90 days | Team Lead | Product Head | — |
| Deemed Rejection communication | Handler | Team Lead / PNO | Internal Ombudsman |

## 12. Reporting

- Weekly SLA Compliance Dashboard.
- Monthly Complaint Analytics with root cause trends.
- Quarterly Regulatory Report to RBI (Complaints & Grievances Redressal Return).

## 13. References

- Customer Grievance Redressal Policy v2.0 (POL-CS-GRV-002)
- RBI Integrated Ombudsman Scheme, 2021
- RBI Master Direction on Internal Ombudsman
- RBI Circular on Limited Liability of Customers in Unauthorised Electronic Banking Transactions
- CMS User Manual

---

```json
{
  "document_id": "SOP-CS-GRV-001",
  "document_name": "Complaint Resolution Standard Operating Procedure",
  "document_type": "SOP",
  "version": "1.0",
  "effective_date": "2024-06-01",
  "department": "Customer Service",
  "classification": "Internal",
  "supersedes": "",
  "keywords": ["Complaint SOP", "Ticket Lifecycle", "Resolution Workflow", "Escalation Triggers", "SLA", "Internal Ombudsman", "Deemed Rejection", "Compensation", "CMS"]
}
```
