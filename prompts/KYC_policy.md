OBJECTIVE

Generate a COMPLETE KYC POLICY DATASET including MULTIPLE VERSIONS and an OVERRIDING CIRCULAR.

You must create ALL of the following documents in ONE response:

1. KYC Policy Version 1.0
2. KYC Policy Version 2.0
3. KYC Policy Version 2.1
4. Compliance Circular CIR-2026-001

-------------------------------------------------------------------------------

GLOBAL REQUIREMENTS (apply to ALL documents)

- Use professional BFSI enterprise language
- Include structured sections:
  - Title
  - Document ID
  - Version
  - Owner
  - Department
  - Effective Date
  - Review Date
  - Classification
  - Purpose
  - Scope
  - Definitions
  - Policy Details
  - Process Steps
  - Exception Handling
  - References
- Output in Markdown
- Add realistic tables (risk matrix, approval levels, etc.)
- Include real-world examples
- Maintain internal consistency

-------------------------------------------------------------------------------

DOCUMENT-SPECIFIC INSTRUCTIONS

### 1. KYC Policy Version 1.0

- Older policy version
- Simpler compliance controls
- KYC refresh = 36 months for all customers
- Minimal risk differentiation

---

### 2. KYC Policy Version 2.0

- Introduce risk classification:
  - Low Risk
  - Medium Risk
  - High Risk
- KYC refresh rules:
  - Low Risk = 36 months
  - Medium Risk = 24 months
  - High Risk = 24 months
- Introduce escalation paths
- Add initial PEP handling

---

### 3. KYC Policy Version 2.1

- Enhanced compliance requirements
- Introduce:
  - Digital KYC
  - Strong PEP checks
  - Audit tracking
- Same KYC frequency as v2.0
- Add stricter approval matrix

---

### 4. Compliance Circular CIR-2026-001

- Purpose: MODIFY existing KYC rules
- This document MUST override prior policies

NEW RULE:

- High-risk customers must undergo KYC refresh every 12 MONTHS

Include:

- Reference to KYC Policy v2.1
- Effective Date: January 1, 2026
- Business justification (regulatory tightening)
- Transition guidelines

-------------------------------------------------------------------------------

CRITICAL REQUIREMENT (VERY IMPORTANT)

Ensure that:

- Policies conflict with the circular
- Circular overrides policy
- Differences between versions are clear
- Documents reference each other

-------------------------------------------------------------------------------

OUTPUT FORMAT

For each document:

# Document Name

(content)

---

At the END of each document, generate metadata JSON:

{
  "document_id":"",
  "document_name":"",
  "document_type":"",
  "version":"",
  "effective_date":"",
  "department":"Compliance",
  "classification":"Internal",
  "supersedes":"",
  "keywords":[]
}

-------------------------------------------------------------------------------

GOAL

The output must create a realistic multi-version policy dataset that can be used to test:

- RAG retrieval accuracy
- Conflict resolution
- Policy overrides
- AI evaluation frameworks

-------------------------------------------------------------------------------