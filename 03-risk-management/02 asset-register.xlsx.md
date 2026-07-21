# What is a Risk Register?

A **Risk Register** is the central repository that records all identified information security risks affecting the organisation.

Think of it as the organisation's **"security risk dashboard."**

It answers questions such as:

- What could go wrong?
- Which assets are affected?
- How likely is it?
- What would the impact be?
- What controls already exist?
- Do we need additional controls?
- Who owns the risk?
- Has management accepted the remaining risk?

Without a Risk Register, an organisation cannot effectively demonstrate that it manages information security risks systematically.

---

# How the Asset Register and Risk Register Work Together

The Asset Register tells you **what you are protecting**.

The Risk Register tells you **what could happen to those assets**.

```
Asset Register
────────────────────────────
AST-001 Customer Database
AST-002 Employee Records
AST-003 Source Code
AST-004 Production Platform
```

↓

```
Risk Register
────────────────────────────
RISK-001
Asset:
Customer Database

Threat:
Data Breach

Vulnerability:
Weak Passwords

Impact:
Critical
```

Every risk should reference one or more assets from the Asset Register.

---

# ISO 27001 Risk Management Process

```
Business Process
        │
        ▼
Identify Assets
        │
        ▼
Identify Threats
        │
        ▼
Identify Vulnerabilities
        │
        ▼
Assess Existing Controls
        │
        ▼
Calculate Risk
        │
        ▼
Treat Risk
        │
        ▼
Monitor
```

This is exactly what auditors expect to see.

---

# Anatomy of a Risk Register

Let's examine each column.

---

## Risk ID

Unique identifier.

Example

```
RISK-001
RISK-002
RISK-003
```

Why?

Makes every risk traceable.

---

## Asset ID

Links directly to the Asset Register.

Example

```
AST-001
```

Meaning

Customer Database

---

## Asset Name

Human-readable description.

```
Customer Database
```

---

## Threat

A threat is something that **could cause harm**.

Examples

- Hacker
- Fire
- Flood
- Malware
- Ransomware
- Phishing
- Human Error
- Insider Threat

Think:

> **Who or what could damage this asset?**

---

## Vulnerability

A weakness that allows the threat to succeed.

Examples

- Weak Passwords
- Missing MFA
- No Backups
- Unpatched Server
- Misconfigured Firewall
- Employees not trained
- Default Passwords

Think:

> **Why is this threat possible?**

---

## Existing Controls

Controls already implemented.

Examples

- MFA
- Firewall
- Encryption
- Security Awareness
- Patch Management
- Backups
- Logging
- SIEM

These reduce the likelihood or impact of a threat.

---

## Likelihood

How likely is the risk?

|Score|Meaning|
|---|---|
|1|Rare|
|2|Unlikely|
|3|Possible|
|4|Likely|
|5|Almost Certain|

---

## Impact

If it happens...

How bad is it?

|Score|Meaning|
|---|---|
|1|Insignificant|
|2|Minor|
|3|Moderate|
|4|Major|
|5|Severe|

---

## Inherent Risk

Risk **before** adding any new treatment controls.

Formula

```
Likelihood × Impact
```

Example

Likelihood

```
4
```

Impact

```
5
```

Risk

```
20
```

Critical.

---

## Existing Controls Reduce Risk

Example

Before

```
Weak Passwords
No MFA

Likelihood = 5
Impact = 5

Risk = 25
```

After implementing MFA

Likelihood

```
2
```

Impact

```
5
```

Residual Risk

```
10
```

The impact remains high, but the chance of occurrence has been significantly reduced.

---

## Risk Level

Typical classification:

|Score|Level|
|---|---|
|1–4|Low|
|5–9|Medium|
|10–16|High|
|17–25|Critical|

---

## Risk Owner

Every risk must have an owner.

Examples

- IT Manager
- HR Manager
- Finance Manager
- Information Security Manager

The owner is responsible for ensuring the risk is monitored and treated, even if they don't implement every control personally.

---

## Treatment Option

ISO 27001 recognises four treatment strategies.

### Reduce

Implement controls.

Example

Install MFA.

---

### Avoid

Stop the risky activity.

Example

Stop exposing an insecure internet-facing service.

---

### Transfer

Shift some of the financial or operational impact.

Example

Purchase cyber insurance or outsource a service under agreed security requirements.

---

### Accept

Management formally accepts the remaining (residual) risk because it falls within the organisation's risk appetite.

---

## Treatment Actions

Examples

- Enable MFA
- Patch server
- Encrypt database
- Replace unsupported software
- Conduct phishing awareness training
- Restrict privileged access

Each action should have:

- Owner
- Due date
- Status

---

## Residual Risk

Residual Risk is:

```
Risk
AFTER
controls are implemented
```

This is the risk management ultimately decides whether to accept or treat further.

---

## Review Date

Risk management is continuous.

Typical reviews:

- Quarterly
- After major changes
- After incidents
- After audits
- After supplier changes

---

# Example Risk

|Field|Example|
|---|---|
|Risk ID|RISK-001|
|Asset|Customer Database|
|Threat|Ransomware|
|Vulnerability|Missing MFA|
|Existing Controls|Antivirus, Backups|
|Likelihood|4|
|Impact|5|
|Inherent Risk|20|
|Treatment|Enable MFA and privileged access management|
|Residual Risk|10|
|Owner|IT Manager|
|Status|In Progress|

---

# Relationship to Other ISO 27001 Documents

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
Policies & Procedures
        │
        ▼
Internal Audit
        │
        ▼
Management Review
```

The Risk Register is the **bridge** between identifying what matters (assets) and deciding what to do about it (controls and treatment).

---

# Auditor's Perspective

During an ISO 27001 audit, an auditor may ask:

- How do you identify information security risks?
- How do you calculate risk?
- How do you determine whether a risk is acceptable?
- Who approves high-risk acceptance?
- How do you monitor treatment actions?
- How do risks map to Annex A controls?
- When was this risk last reviewed?

A well-maintained Risk Register provides evidence for all of these questions.

---

![[Asset_Register_ISO27001.xlsx]]