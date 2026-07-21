# What is a Risk Treatment Plan?

If the **Risk Register** answers:

> **"What risks do we have?"**

Then the **Risk Treatment Plan** answers:

> **"What are we going to do about those risks?"**

It is essentially the organisation's **action plan** for reducing information security risks to an acceptable level.

During an ISO 27001 certification audit, auditors don't just want to see that risks have been identified—they also want evidence that the organisation has planned, assigned, and monitored actions to address those risks.

---

# Relationship Between the Documents

Each document in the ISMS builds on the previous one:

```
Organisation Profile
        │
        ▼
Context Analysis
        │
        ▼
ISMS Scope
        │
        ▼
Asset Register
        │
        ▼
Risk Register
        │
        ▼
Risk Treatment Plan
        │
        ▼
Statement of Applicability (SoA)
        │
        ▼
Implementation of Annex A Controls
        │
        ▼
Internal Audit
        │
        ▼
Management Review
```

The **Risk Treatment Plan** transforms risk assessment into concrete work.

---

# What's Included in the Workbook

The workbook contains two worksheets.

## 1. Risk Treatment Plan

The main worksheet includes:

- Treatment ID
- Risk ID (linked to the Risk Register)
- Asset
- Risk Description
- Priority
- Treatment Strategy
- Treatment Action
- ISO/IEC 27001:2022 Annex A Control Reference
- Action Owner
- Start Date
- Target Date
- Estimated Cost
- Resources
- Success Criteria
- Progress %
- Status
- Residual Risk Target
- Approval Required
- Approved By
- Comments

It also contains realistic sample treatment actions for the fictional organisation **NovaCare Digital B.V.**

---

## 2. Guide

The Guide worksheet explains:

- Purpose of the Risk Treatment Plan
- Meaning of every important field
- Treatment strategies
- Annex A references
- Progress tracking
- Success criteria
- Management approval

This makes the workbook useful for both implementation and training.

---

# Understanding the Treatment Process

Imagine this scenario.

### Asset

Customer Database

↓

### Risk

Ransomware attack

↓

### Cause

Missing MFA

↓

### Risk Score

20 (Critical)

↓

### Treatment Strategy

Reduce

↓

### Treatment Action

Deploy Multi-Factor Authentication

↓

### Owner

IT Manager

↓

### Target Date

30 September

↓

### Success Criteria

100% of privileged accounts protected by MFA

↓

### Residual Risk

High (acceptable until additional improvements are implemented)

This is exactly the type of evidence an auditor expects.

---

# The Four Treatment Strategies

The workbook supports all four ISO 27001 treatment options.

## 1. Reduce

Implement controls to lower the likelihood or impact.

Examples:

- Enable MFA
- Encrypt laptops
- Patch systems
- Security awareness training

---

## 2. Avoid

Stop the activity causing the risk.

Example:

- Decommission an insecure legacy application.

---

## 3. Transfer

Transfer part of the risk to another party.

Examples:

- Cyber insurance
- Managed Security Service Provider (MSSP)
- Contractual obligations with suppliers

---

## 4. Accept

Management formally accepts the residual risk because it is within the organisation's approved risk appetite.

Acceptance should always be documented and, for significant risks, approved by management.

---

# Why This Document Matters

A Risk Register identifies the problem.

A Risk Treatment Plan ensures that the problem is actually addressed.

Without a treatment plan:

- Risks remain open.
- Controls may never be implemented.
- There is no accountability.
- Management cannot track progress.
- Auditors cannot verify continual improvement.

---

# How Auditors Review It

An auditor may ask:

- Which risks are currently being treated?
- Who owns each treatment action?
- How is progress monitored?
- What evidence shows the action was completed?
- Which Annex A controls are being implemented?
- Which risks have been accepted by management?

A well-maintained treatment plan answers all of these questions.

---

# How This Fits into ISO/IEC 27001

The treatment plan supports several key clauses:

|ISO/IEC 27001 Clause|How the Treatment Plan Supports It|
|---|---|
|6.1.3 Risk Treatment|Documents treatment decisions and planned actions.|
|6.2 Information Security Objectives|Tracks improvement activities that support security objectives.|
|8 Operation|Demonstrates implementation of planned controls.|
|9 Performance Evaluation|Enables monitoring of progress and effectiveness.|
|10 Improvement|Records corrective actions and continual improvement activities.|

---

![[Risk_Treatment_Plan_ISO27001.xlsx]]