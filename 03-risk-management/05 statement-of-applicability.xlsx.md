# What is the Statement of Applicability (SoA)?

The Statement of Applicability is the document that explains:

- **Which Annex A controls are applicable**
- **Which controls are not applicable**
- **Why each decision was made**
- **How each applicable control is implemented**
- **Which risks each control mitigates**
- **What evidence demonstrates the control is operating**

Think of it as the **bridge between risk management and security controls**.

---

# Why is it Required?

The process is:

```
Identify Assets
        │
        ▼
Identify Risks
        │
        ▼
Assess Risks
        │
        ▼
Treat Risks
        │
        ▼
Select Annex A Controls
        │
        ▼
Document them in the Statement of Applicability
```

The SoA proves that your control selection is **risk-based**, not arbitrary.

---

# Relationship to Your Other Documents

Your portfolio now follows the same logical flow used in real ISO 27001 implementations:

|Document|Purpose|
|---|---|
|Organisation Profile|Defines the organisation|
|Context Analysis|Understands internal and external context|
|ISMS Scope|Defines ISMS boundaries|
|Asset Register|Identifies what needs protection|
|Risk Register|Identifies and evaluates risks|
|Risk Treatment Plan|Defines how risks will be addressed|
|**Statement of Applicability**|Shows which controls have been selected and why|

---

# What's Included in the Workbook?

The workbook contains two worksheets.

## 1. Statement of Applicability

The main register includes:

- Control ID
- Control Name
- Domain
- Applicable? (Yes/No)
- Business Justification
- Implementation Status
- Control Owner
- Linked Risk IDs
- Linked Policy or Procedure
- Evidence
- Review Date
- Comments

It includes realistic sample entries such as:

- A.5.1 – Policies for Information Security
- A.5.15 – Access Control
- A.5.18 – Access Rights
- A.8.5 – Secure Authentication
- A.8.13 – Information Backup
- A.8.24 – Use of Cryptography

---

## 2. Guide

The Guide worksheet explains:

- The purpose of the SoA
- What each column means
- How to determine applicability
- Why justification is required
- How to link risks, policies, and evidence
- How auditors use the document

---

# Understanding Each Column

### Control ID

The official ISO/IEC 27001:2022 Annex A control reference.

Example:

```
A.5.15
```

---

### Applicable?

This answers:

> **Does our organisation need this control?**

Examples:

**Yes**

- Customer information is processed.
- Access control is required.

**No**

- A control is genuinely not relevant to the organisation's scope or activities.

Any "No" decision should be documented with a clear justification.

---

### Justification

Every applicability decision should have a business reason.

Example:

> Access control is required to protect customer information and support least-privilege access.

---

### Implementation Status

Typical values include:

- Implemented
- Partially Implemented
- In Progress
- Planned
- Not Implemented
- Not Applicable

This gives management and auditors a quick view of the maturity of each control.

---

### Linked Risk IDs

This is where the SoA connects back to the Risk Register.

Example:

```
RISK-001
```

This demonstrates that the selected control addresses a specific identified risk.

---

### Linked Policy or Procedure

Each implemented control should point to the document that describes how it is carried out.

Examples:

- Information Security Policy
- Access Control Procedure
- Backup Procedure
- Cryptography Policy

---

### Evidence

Auditors look for objective evidence that a control is operating.

Examples include:

- Approved policies
- Access review reports
- MFA deployment records
- Backup restoration test logs
- Security awareness training records
- Internal audit reports

---

# Example

Suppose the Risk Register contains:

|Risk|Description|
|---|---|
|RISK-001|Ransomware affecting the Customer Database|

The Risk Treatment Plan says:

- Deploy MFA
- Improve privileged access management

The SoA then records:

|Field|Example|
|---|---|
|Control|A.8.5 – Secure Authentication|
|Applicable|Yes|
|Justification|MFA reduces the likelihood of credential compromise.|
|Status|In Progress|
|Owner|IT Manager|
|Linked Risk|RISK-001|
|Evidence|MFA deployment records|

This demonstrates complete traceability from **risk → treatment → control → evidence**.

---

# How Auditors Use the SoA

One of the first requests during a certification audit is often:

> "Please provide your Statement of Applicability."

They use it to verify:

- Whether all selected controls are justified.
- Whether excluded controls have valid reasons.
- Whether controls relate to identified risks.
- Whether implementation status matches reality.
- Whether supporting evidence exists.

In many organisations, the SoA becomes the **master index** that links policies, procedures, registers, and technical evidence.

---

![[Statement_of_Applicability_ISO27001.xlsx]]