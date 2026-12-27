# ISO/IEC 27001:2022 Project — Information Security Management System Audit

**Language:** English | [Türkçe](./README_TR.md)

## Project Identity

- **Author:** Mehmet Yusuf Serin (co-auditor with Ahmet Hamza Çağrıcı)
- **Organization audited:** anonymized (original name replaced with placeholder)
- **Engagement type:** An internal audit exercise carried out for coursework on an anonymized organization — not an accredited certification audit
- **Standard:** ISO/IEC 27001:2022

## Scope

From the internal audit report:

- **Physical scope:** Organization's Istanbul headquarters office, server room, open-plan work areas
- **Organizational scope:** Software Development, Systems & Network Management, Human Resources, and Administration units
- **Technological scope:** On-premise servers, cloud service providers (AWS, DigitalOcean), employee computers, network infrastructure
- **Excluded:** The Ankara sales liaison office, because its IT infrastructure is not connected to the central system

## Methodology

Audit conducted with reference to ISO 19011 (Guidelines for auditing management systems):

1. **Document review:** Information security policy and related procedures; risk log and Statement of Applicability (SoA); previous external audit and penetration test reports
2. **On-site observation:** Physical security (turnstile access, server room entry); unannounced clean-desk/clean-screen checks during working hours
3. **Personnel interviews:** System Administrator (backup and patch management), Software Team Lead (secure development), HR Specialist (onboarding/offboarding security procedures)

## Risk Assessment Approach

Risks were scored as Likelihood (1–5) × Impact (1–5) = Risk Score and recorded in the risk log. Eight risks were logged. Level labels are used exactly as in the source RT 2 file; some source labels are internally inconsistent with the score bands (e.g., R-003 score 10 labelled High while R-005 score 12 labelled Medium).

| ID | Asset Group | Asset | Threat | Vulnerability | Likelihood | Impact | Score | Level | Decision | Owner |
|---|---|---|---|---|---|---|---|---|---|---|
| R-001 | Hardware | Central Server Room | Flood / Water damage | Ground-floor room, no water sensor | 3 | 5 | 15 | High | Mitigate (plan) | Admin Manager |
| R-002 | Data | Customer Database | Ransomware | Backups online (network-connected), not offline | 4 | 5 | 20 | Critical | Mitigate (plan) | System Admin |
| R-003 | Service | Cloud Services (AWS) | Service outage / data loss | SLA recovery times unspecified | 2 | 5 | 10 | High | Mitigate (plan) | CTO |
| R-004 | Hardware | Staff Laptops | Theft / loss | BitLocker disk encryption not active on some devices | 3 | 3 | 9 | Medium | Mitigate | IT |
| R-005 | Software | Web Application | SQL Injection | No security testing in SDLC | 3 | 4 | 12 | Medium | Mitigate | Software Lead |
| R-006 | People | Software Team | Social engineering / phishing | Staff may be untrained against phishing | 2 | 3 | 6 | Low | Accept | HR Manager |
| R-007 | Document | Physical Archive | Fire | Extinguishers present, no automatic suppression | 1 | 5 | 5 | Low | Accept | Admin |
| R-008 | Access | VPN Connection | Unauthorized access | Simple passwords, no 2FA | 4 | 3 | 12 | Medium | Mitigate | System Admin |

**Scoring bands (from the project's own Impact & Probability sheet):** Impact 1 Insignificant … 5 Catastrophic; Likelihood 1 Remote … 5 Highly Probable.

**Summary:** 1 Critical, 2 High, 3 Medium, 2 Low (total 8).

**Key observation:** Risks were identified and scored, but the Risk Treatment Plan template was empty and no risk owners were assigned — meaning risks were documented on paper but not actually treated.

## Risk Matrix (from the project's own risk log data)

![Risk Matrix](./assets/charts/iso_risk_matrix.png)

## Key Findings (Internal Audit)

| # | Finding | Severity | Standard Reference |
|---|---|---|---|
| 1 | Risk Treatment Plan missing — template empty; no risk owners assigned | Major | Clause 6.1.3 |
| 2 | Cloud service contracts (AWS, DigitalOcean) lack security and SLA clauses (data location, backup frequency, data deletion on exit) | Minor | Annex A 5.23 |
| 3 | No secure software development testing (SAST/DAST) performed before production release | Minor | Annex A 8.29 |
| 4 | Antivirus updates not centrally enforced | Observation | Annex A 8.7 |

**Audit result:** 1 Major, 2 Minor, 1 Observation.

![Findings by severity](./assets/charts/iso_findings.png)

## Key Controls Addressed (Annex A / Clauses)

From the audit checklist and internal audit report:

| Control | Name | Status | Evidence / Notes |
|---|---|---|---|
| 5.1 | Information security policies | Implemented | Policy published and approved by top management |
| 5.8 | Information security in project management | Implemented | Security steps integrated into project plans |
| 5.19–5.22 | Supplier and third-party security | Implemented (partially) | Supplier list and NDAs signed |
| 5.23 | Information security for cloud services | Nonconformity (NC-02) | AWS/DigitalOcean contracts lack security/SLA clauses |
| 5.24–5.27 | Incident management | Implemented | Annual drill performed, response plan exists |
| 5.34 | Privacy and personal data protection | Implemented | Disclosure texts and data inventory exist |
| 6.1 | Security screening (recruitment) | Implemented | Criminal record and reference checks |
| 6.3 | Awareness, education, training | Implemented | Orientation training records and exam results |
| 6.5 | Responsibilities after termination/change | Implemented | Access revoked same day of departure |
| 7.1 | Physical security perimeter | Implemented | Card access and camera system at office entry |
| 7.7 | Clear desk and clear screen | Implemented | Observed compliant during audit |
| 7.14 | Secure disposal or re-use of equipment | Partially stated | Old disks wiped before disposal |
| 8.7 | Protection against malware | Observation (NC-04) | Antivirus installed but updates manual, not automatic |
| 8.9 | Configuration management | Implemented | Standard server images used |
| 8.20 | Network security | Implemented | Firewall rules active, guest network isolated |
| 8.15 | Logging | Implemented | Server and access logs retained per legal period |
| 8.16 | Monitoring activities | Stated | SIEM anomaly alarms defined |
| 8.28 | Secure coding rules | Not implemented | No SAST reports provided |
| 8.29 | Security testing in development and acceptance | Not implemented (NC-03) | No SAST/DAST performed |

![Control status (audited sample)](./assets/charts/iso_controls.png)

## Nonconformity Register

| ID | Issue | Reference | Severity | Status | Owner | Improvement Action |
|---|---|---|---|---|---|---|
| NC-01 | Risk Treatment Plan not created; template empty | Clause 6.1.3 | Major | Open | IT Manager | Prepare treatment plan, assign risk owners, set deadlines |
| NC-02 | Cloud provider contracts missing security and SLA clauses | Annex A 5.23 | Minor | Open | Procurement & IT Management | Review contracts; add security, backup, data-deletion clauses |
| NC-03 | Secure software development testing (SAST/DAST) not performed | Annex A 8.29 | Minor | Open | Software Lead | Integrate automated security scanning into CI/CD |
| NC-04 | Antivirus updates not centrally enforced | Annex A 8.7 | Observation | Open | System Administrator | Configure central automatic updates via management console |

Finding numbers follow the detailed audit findings.

## Deliverables

- Compliance checklist against clauses and Annex A controls
- Risk log (8 risks scored Likelihood × Impact)
- Risk Treatment Plan template (found empty — Major nonconformity NC-01)
- Internal audit report
- Nonconformity register (4 items)

## What I Learned

- How an ISO 27001 internal audit is planned and executed under ISO 19011 (document review, on-site observation, personnel interviews)
- How to build and interpret a Likelihood × Impact risk matrix and risk register
- The gap between documenting risks and actually treating them — an empty treatment plan is a Major finding
- How Annex A:2022 controls map to real organizational evidence (policies, logs, contracts, training records)
- The importance of risk ownership and the Management Review closing the PDCA loop

## Limitations

- The Risk Treatment Plan was empty in the sources; no post-treatment or residual risk values exist
- No quantitative evidence (e.g., number of devices audited, log volumes) was provided in the sources
- Organization names and personal names in the sources have been anonymized with placeholders

---
