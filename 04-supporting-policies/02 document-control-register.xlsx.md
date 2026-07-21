This is one of the core administrative documents of an ISMS. Although it looks simple, auditors rely on it heavily because it demonstrates that the organisation has **control over its documented information**, as required by **ISO/IEC 27001:2022 Clause 7.5**.

# What is a Document Control Register?

A Document Control Register is the **master inventory of all ISMS documentation**.

Think of it as the **table of contents for the entire ISMS**.

Instead of searching through folders to find the latest version of a policy or procedure, the register tells you:

- What documents exist
- Where they are located
- Who owns them
- Which version is current
- When they were approved
- When they must be reviewed
- Whether they are still valid

Without a document control process, organisations often end up with:

- Multiple versions of the same policy
- Outdated procedures being used
- Missing approvals
- Unclear ownership
- Audit findings due to poor document governance

---

# How It Supports ISO/IEC 27001 Clause 7.5

Clause 7.5 requires organisations to control documented information throughout its lifecycle.

This includes:

- Creating documents
- Reviewing documents
- Approving documents
- Distributing documents
- Updating documents
- Protecting documents
- Retaining records
- Archiving obsolete versions

The register provides evidence that these activities are managed consistently.

---

# Workbook Structure

The enterprise workbook contains five worksheets.

## 1. Document Register

This is the central register and includes:

- Document ID
- Document Title
- Category
- Owner
- Version
- Status
- Classification
- ISO Clause
- Approval Date
- Review Date
- Next Review Date
- Storage Location
- Related Documents
- Change Summary
- Comments

Example entries include:

- Information Security Policy
- Access Control Policy
- Incident Response Procedure
- Risk Register
- Internal Audit Checklist

---

## 2. Document Categories

This worksheet provides a structured classification of ISMS documents, such as:

- Policies
- Procedures
- Standards
- Registers
- Templates
- Records
- Guidelines

This makes it easier to organise documentation consistently across the ISMS.

---

## 3. Change Log

The Change Log records:

- Date of change
- Document ID
- Version
- Person making the change
- Description of the update
- Approver

This provides traceability and supports version control.

---

## 4. Dashboard

A simple management dashboard summarises document status and includes a pie chart showing the distribution of:

- Approved documents
- Draft documents
- Documents under review

This gives management a quick view of documentation maturity.

---

## 5. Guide

The Guide worksheet explains:

- The purpose of the register
- The meaning of each column
- Document lifecycle stages
- Review expectations
- Classification levels
- Relationships between documents

---

# Understanding the Document Lifecycle

Every controlled document moves through a defined lifecycle:

```
Draft
   │
   ▼
In Review
   │
   ▼
Approved
   │
   ▼
Periodic Review
   │
   ▼
Updated Version
   │
   ▼
Obsolete
   │
   ▼
Archived
```

Only **approved** documents should be used operationally, while obsolete versions should be retained only for historical or legal purposes.

---

# Recommended Document Categories

As your ISMS grows, a structured naming convention helps maintain consistency.

|Prefix|Category|Example|
|---|---|---|
|POL|Policy|POL-001 Information Security Policy|
|PROC|Procedure|PROC-001 Incident Response Procedure|
|STD|Standard|STD-001 Password Standard|
|REG|Register|REG-001 Risk Register|
|TMP|Template|TMP-001 Audit Checklist|
|REC|Record|REC-001 Training Attendance|
|GUIDE|Guideline|GUIDE-001 Remote Working Guide|

---

# Enterprise Best Practices

In larger organisations, the Document Control Register is often integrated with document management systems such as:

- Microsoft SharePoint
- Confluence
- ServiceNow
- OpenText
- Documentum

Additional capabilities typically include:

- Automated approval workflows
- Version history
- Electronic signatures
- Access permissions
- Review reminders
- Retention schedules
- Audit trails

---

# How This Fits Into Your ISMS

Your documentation framework now looks like this:

```
Document Control Register
          │
          ├── Policies
          ├── Procedures
          ├── Standards
          ├── Registers
          ├── Templates
          ├── Records
          └── Guidelines
```

This register becomes the central reference point linking all the ISMS documents you've created, including your Risk Register, Risk Treatment Plan, Statement of Applicability, Competence & Training Matrix, and Security Awareness Programme.

---

![[Enterprise_Document_Control_Register_ISO27001.xlsx]]