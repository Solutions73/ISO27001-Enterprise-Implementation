````

# Information Security Risk Assessment Procedure
**Document ID:** OPS-RISK-001
**Version:** 1.0
**Classification:** Internal
**Owner:** Information Security Manager
**Approver:** CEO
**Review Frequency:** Annual

---

# 1. Purpose

This procedure defines how NovaCare Digital B.V. identifies, analyses, evaluates, documents, approves, and reviews information security risks as part of its Information Security Management System (ISMS).

The procedure supports ISO/IEC 27001:2022 Clause 8 and aligns with the organization's Risk Management Methodology.

# 2. Scope

This procedure applies to:

- Business processes
- Information assets
- Employees
- Contractors
- Cloud services
- Third-party suppliers
- Applications
- Infrastructure
- Physical facilities
- Projects introducing new technology

# 3. References

- ISO/IEC 27001:2022
- ISO/IEC 27002:2022
- ISO 31000
- NIST SP 800-30
- COBIT 2019
- Information Security Policy
- Risk Management Methodology
- Statement of Applicability

# 4. Definitions

| Term | Definition |
|------|------------|
| Asset | Anything that has value to the organization |
| Threat | Potential cause of an unwanted incident |
| Vulnerability | Weakness that can be exploited |
| Risk | Effect of uncertainty on objectives |
| Residual Risk | Remaining risk after controls |
| Risk Owner | Person accountable for managing a risk |

# 5. Roles and Responsibilities

## Executive Management
- Approves risk appetite
- Accepts high residual risks
- Reviews enterprise risks

## Information Security Manager
- Coordinates assessments
- Maintains Risk Register
- Reports KPIs

## Asset Owners
- Identify assets
- Validate risks
- Approve treatment actions

## Department Managers
- Participate in assessments
- Allocate resources

## Employees
- Report new risks
- Support assessments

# 6. Risk Assessment Principles

Assessments shall be:

- Business driven
- Repeatable
- Evidence based
- Consistent
- Traceable
- Risk based
- Reviewed regularly

# 7. Risk Assessment Lifecycle

1. Establish business context
2. Identify assets
3. Identify threats
4. Identify vulnerabilities
5. Identify existing controls
6. Assess likelihood
7. Assess business impact
8. Calculate inherent risk
9. Evaluate against risk appetite
10. Determine treatment
11. Assess residual risk
12. Obtain approval
13. Update Risk Register
14. Monitor continuously

# 8. Asset Identification

Assess at minimum:

- Information
- Software
- Hardware
- Cloud resources
- Networks
- Personnel
- Suppliers
- Business services
- Facilities

Record:
- Owner
- Classification
- CIA requirements
- Business value
- Dependencies

# 9. Threat Identification

Consider:

- Malware
- Ransomware
- Insider threats
- Human error
- Phishing
- Social engineering
- Supply chain attacks
- Natural disasters
- Power failures
- AI misuse

# 10. Vulnerability Identification

Review:

- Missing patches
- Weak passwords
- Lack of MFA
- Misconfigurations
- Excessive privileges
- Unsupported software
- Weak monitoring
- Poor backup practices

# 11. Existing Controls

Document preventive, detective and corrective controls.

Evaluate:
- Design effectiveness
- Operating effectiveness
- Control owner
- Evidence available

# 12. Likelihood Assessment

| Score | Description |
|------:|-------------|
|1|Rare|
|2|Unlikely|
|3|Possible|
|4|Likely|
|5|Almost Certain|

# 13. Business Impact Assessment

Assess:

- Financial
- Operational
- Legal
- Regulatory
- Customer
- Reputation
- Safety

Rate each from 1 (Insignificant) to 5 (Critical).

# 14. Risk Scoring

Inherent Risk = Likelihood × Impact

Risk bands:

- 1–5 Low
- 6–10 Moderate
- 11–15 High
- 16–25 Critical

# 15. Risk Evaluation

Each identified risk shall be:

- Accepted
- Reduced
- Avoided
- Transferred

Critical risks require executive review.

# 16. Risk Treatment

Treatment plans shall include:

- Control improvements
- Owner
- Budget
- Target date
- Success criteria
- Residual risk target

# 17. Residual Risk

Residual risk shall be reassessed after implementation of controls.

Residual risks above appetite require formal approval.

# 18. Risk Acceptance

Risk acceptance requires:

- Business justification
- Residual risk score
- Expiry/review date
- Executive approval where applicable

# 19. Reporting

The Information Security Manager shall provide:

- Monthly operational reports
- Quarterly executive reports
- Annual management review summary

# 20. Monitoring and Review

Risk assessments shall be reviewed:

- Annually
- Following major incidents
- Following significant business changes
- Following major technology changes
- Following regulatory changes

# 21. KPIs

- Assessments completed on time
- High risks outstanding
- Treatment completion %
- Residual risk trend
- Overdue reviews
- Risks accepted
- Average assessment duration

# 22. Audit Evidence

Maintain:

- Risk Assessment Forms
- Workshop minutes
- Risk Register
- Treatment Plans
- Acceptance records
- Review reports
- Executive approvals

# 23. Records Retention

Risk records shall be retained for a minimum of seven years unless legal or contractual obligations require longer.

# 24. Related Documents

- Risk Register
- Risk Treatment Plan
- Statement of Applicability
- Asset Register
- Information Security Policy
- Business Continuity Procedure
- Incident Response Procedure

# Appendix A – Assessment Workflow

```text
Business Context
      ↓
Identify Assets
      ↓
Identify Threats
      ↓
Identify Vulnerabilities
      ↓
Assess Existing Controls
      ↓
Likelihood
      ↓
Impact
      ↓
Risk Score
      ↓
Treatment
      ↓
Residual Risk
      ↓
Approval
      ↓
Monitoring
```

# Appendix B – RACI

| Activity | Exec | ISM | Asset Owner | Manager |
|----------|:---:|:---:|:-----------:|:------:|
|Risk Assessment|I|R|R|C|
|Risk Approval|A|C|C|I|
|Treatment|I|C|R|R|
|Review|A|R|C|C|

# Version History

|Version|Date|Description|
|---|---|---|
|1.0|2026-07-21|Initial release|
````