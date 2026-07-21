# What's Included

The workbook contains two worksheets:

### 1. Risk Register

This is the operational register where risks are recorded and managed.

It includes:

- Risk ID
- Asset ID (linked to the Asset Register)
- Asset Name
- Threat
- Vulnerability
- Existing Controls
- Likelihood (1–5)
- Impact (1–5)
- **Automatic Inherent Risk calculation**
- **Automatic Risk Level classification**
- Treatment Option (drop-down)
- Treatment Actions
- Residual Likelihood
- Residual Impact
- **Automatic Residual Risk calculation**
- **Automatic Residual Risk Level**
- Risk Owner
- ISO/IEC 27001:2022 Annex A Control Reference
- Target Date
- Review Date
- Status (drop-down)
- Comments

The workbook already contains several realistic sample risks to demonstrate how it is used.

---

### 2. Guide

The second worksheet explains every important field, including:

- Purpose of the Risk Register
- Difference between **Threat** and **Vulnerability**
- How to score **Likelihood** and **Impact**
- How **Inherent Risk** is calculated
- How **Residual Risk** differs
- The four treatment options:
    - Reduce
    - Avoid
    - Transfer
    - Accept
- The role of the Risk Owner
- How Annex A controls relate to identified risks

This makes the workbook useful both as an operational tool and as a learning resource.

---

# Understanding the Risk Register

A useful way to think about the relationship between the documents is:

|Document|Main Question|
|---|---|
|Organisation Profile|Who are we?|
|Context Analysis|What environment do we operate in?|
|ISMS Scope|What is included in the ISMS?|
|Asset Register|What are we protecting?|
|**Risk Register**|What could go wrong?|
|Risk Treatment Plan|What are we going to do about it?|
|Statement of Applicability|Which Annex A controls have we selected?|

The Risk Register is the **bridge** between identifying assets and selecting security controls.

---

# A Practical Example

Consider the following scenario:

**Asset:** Customer Database

**Threat:** Ransomware

**Vulnerability:** Missing multi-factor authentication (MFA)

**Existing Controls:** Antivirus and backups

You assess:

- Likelihood = **4**
- Impact = **5**

The **Inherent Risk** is:

```
4 × 5 = 20 (Critical)
```

To reduce the risk, you decide to:

- Enable MFA
- Restrict privileged access
- Improve monitoring

After these controls are implemented:

- Residual Likelihood = **2**
- Residual Impact = **5**

The **Residual Risk** becomes:

```
2 × 5 = 10 (High)
```

The impact of a successful attack remains severe, but the probability of it occurring is much lower because the controls reduce the attack surface.

---

# How Auditors Use This Register

During an ISO 27001 audit, an auditor might ask:

- How are information security risks identified?
- Why is this risk rated as "High"?
- What controls reduce this risk?
- Who approved the residual risk?
- How is progress on treatment actions monitored?
- Which Annex A controls address this risk?
- When was this risk last reviewed?

A well-maintained Risk Register provides objective evidence for all of these questions.

---

![[Professional_Risk_Register_ISO27001.xlsx]]