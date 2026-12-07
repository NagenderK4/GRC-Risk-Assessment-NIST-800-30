# 🛡️ NIST SP 800-30 Risk Assessment & Risk Register

![Framework](https://img.shields.io/badge/Framework-NIST_SP_800--30_Rev._1-blue?style=flat-square)
![Controls](https://img.shields.io/badge/Controls-NIST_CSF_2.0_%7C_SP_800--53_Rev._5-informational?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

A practical Governance, Risk, and Compliance (GRC) risk assessment for a hypothetical e-commerce organization (**Techworx Solutions**), conducted in accordance with **NIST SP 800-30 Rev. 1** (*Guide for Conducting Risk Assessments*). Recommended remediation controls are mapped to **NIST Cybersecurity Framework (CSF) 2.0** and **NIST SP 800-53 Rev. 5**.

> **Disclaimer:** *Techworx Solutions is a fictional scenario created for learning and portfolio purposes. All assets, ratings, and findings are illustrative assumptions rather than data from a real organization.*

---

## 📑 Table of Contents
- [Executive Summary](#-executive-summary)
- [Scope & Assumptions](#-scope--assumptions)
- [Risk Assessment Methodology](#-risk-assessment-methodology)
- [Risk Register](#-risk-register)
- [Risk Heat Map (Inherent Risk)](#-risk-heat-map-inherent-risk)
- [Treatment Plan & Control Mapping](#-treatment-plan--control-mapping)
- [Key Recommendations](#-key-recommendations)
- [Review, Maintenance & Limitations](#-review-maintenance--limitations)
- [References](#-references)

---

## 📊 Executive Summary

* **Critical Findings:** Three **High** risks require immediate remediation: ransomware via phishing (`RISK-01`), unpatched web-facing software (`RISK-07`), and Active Directory service-account compromise (`RISK-05`).
* **Risk Reduction:** Implementing the proposed technical and administrative controls reduces **all 10 identified risks** from High/Medium down to **Medium or Low** residual risk.
* **Highest-Value Actions:** Enforce multi-factor authentication (MFA), deploy email filtering and Endpoint Detection & Response (EDR), establish a strict vulnerability patching schedule, and test offline backup restoration.

---

## 🎯 Scope & Assumptions

| Parameter | Details |
| :--- | :--- |
| **In Scope** | Internal network, Active Directory, e-commerce web application & database, cloud storage, employee laptops |
| **Data Classification** | Customer Personally Identifiable Information (PII) and payment-related information |
| **Out of Scope** | Physical security controls; third-party vendor risk beyond the payment provider |
| **Assumed Environment** | ~150 employees, single web storefront, cloud-hosted storage, Windows domain for corporate staff |
| **Assessment Type** | Qualitative / semi-quantitative (`1–5` scoring scales) |

---

## 📐 Risk Assessment Methodology

This assessment follows the four-step process outlined in **NIST SP 800-30 Rev. 1**:
1. **Prepare:** Defined assessment purpose, scope, organizational assumptions, and scoring scales.
2. **Conduct:** Identified realistic threat events and vulnerabilities, estimated likelihood and impact, and calculated inherent risk scores.
3. **Communicate:** Summarized findings, heat maps, and prioritized recommendations for executive leadership.
4. **Maintain:** Established an ongoing review cycle to track remediation and reassess emerging threats.

$$\text{Risk Score} = \text{Likelihood} \times \text{Impact}$$

### Risk Rating Bands

| Score Range | Rating | Expected Response |
| :---: | :---: | :--- |
| **15 – 25** | 🔴 **High** | Treat immediately |
| **7 – 14** | 🟡 **Medium** | Treat within planned timeline |
| **1 – 6** | 🟢 **Low** | Monitor or accept |

<details>
<summary><strong>Click to expand Likelihood & Impact Scoring Scales (1–5)</strong></summary>
<br>

#### Likelihood Scale
| Score | Level | Definition |
| :---: | :--- | :--- |
| **1** | Very Low | Highly unlikely to occur in the next 12 months |
| **2** | Low | Unlikely, but possible |
| **3** | Moderate | Could occur in the next 12 months |
| **4** | High | Likely to occur in the next 12 months |
| **5** | Very High | Expected to occur or already occurring |

#### Impact Scale
| Score | Level | Definition |
| :---: | :--- | :--- |
| **1** | Very Low | Negligible operational disruption or financial cost |
| **2** | Low | Minor disruption; quickly recovered |
| **3** | Moderate | Noticeable disruption or limited data exposure |
| **4** | High | Major system outage or significant data exposure |
| **5** | Very High | Severe harm: large-scale data breach, extended outage, regulatory or legal consequences |

</details>

---

## 📋 Risk Register

Risks are sorted in descending order by **Inherent Risk Score**.

| ID | Asset | Threat Event | Vulnerability | L | I | Score | Rating | Owner | Treatment |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **RISK-01** | E-commerce database | Ransomware delivered via phishing | No MFA on admin accounts; no email filtering or EDR; backups not tested | 4 | 5 | **20** | 🔴 High | CISO | Mitigate |
| **RISK-07** | Web server | Exploitation of unpatched software | No regular patching or vulnerability scanning schedule | 4 | 4 | **16** | 🔴 High | IT Manager | Mitigate |
| **RISK-05** | Active Directory | Kerberoasting leading to service-account compromise | Service accounts with weak or non-expiring passwords | 3 | 5 | **15** | 🔴 High | IT Manager | Mitigate |
| **RISK-02** | Web server | SQL injection breach | Unsanitized user input on checkout form | 3 | 4 | **12** | 🟡 Medium | Dev Lead | Mitigate |
| **RISK-03** | Cloud storage | Publicly exposed storage bucket | Misconfigured access permissions | 3 | 4 | **12** | 🟡 Medium | Cloud Engineer | Mitigate |
| **RISK-06** | Internal systems | Insider misuse of excessive access | Over-privileged accounts; no periodic access review | 3 | 4 | **12** | 🟡 Medium | IT Manager | Mitigate |
| **RISK-08** | Enterprise logging | Attack goes undetected | Logs not centralized; no alerting on authentication anomalies | 3 | 4 | **12** | 🟡 Medium | SOC Lead | Mitigate |
| **RISK-10** | Payment provider | Compromise of third-party vendor | No vendor security review process | 2 | 5 | **10** | 🟡 Medium | Risk Manager | Transfer / Mitigate |
| **RISK-09** | Storefront | Denial-of-service (DoS) attack | No rate limiting or traffic filtering | 3 | 3 | **9** | 🟡 Medium | IT Manager | Mitigate |
| **RISK-04** | Employee laptops | Data exposure after device theft | Unencrypted local drives | 2 | 3 | **6** | 🟢 Low | IT Manager | Mitigate |

---

## Risk Heat Map (Inherent Risk)

![Risk Heat Map](risk-heat-map.png)

Visual distribution of identified risks plotted by **Likelihood (Y-axis)** vs. **Impact (X-axis)**:

| Likelihood \ Impact | 1 (Very Low) | 2 (Low) | 3 (Moderate) | 4 (High) | 5 (Very High) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **5 (Very High)** | — | — | — | — | — |
| **4 (High)** | — | — | — | **RISK-07** `(16)` | **RISK-01** `(20)` |
| **3 (Moderate)** | — | — | **RISK-09** `(9)` | **RISK-02, RISK-03, RISK-06, RISK-08** `(12)` | **RISK-05** `(15)` |
| **2 (Low)** | — | — | **RISK-04** `(6)` | — | **RISK-10** `(10)` |
| **1 (Very Low)** | — | — | — | — | — |

---

## Treatment Plan & Control Mapping

Residual risk reflects the estimated score once all planned controls are implemented and verified.

| ID | Planned Controls | NIST CSF 2.0 | NIST SP 800-53 Rev. 5 | Residual Risk (`L × I`) |
| :--- | :--- | :--- | :--- | :--- |
| **RISK-01** | Deploy email filtering and EDR on endpoints/servers; enforce MFA for admin accounts; conduct phishing awareness training; maintain immutable offline backups with quarterly restore tests | Protect, Detect, Recover | `SI-3`, `AT-2`, `IA-2`, `CP-9`, `CP-10` | `2 × 5 = 10` (**Medium**) |
| **RISK-07** | Conduct weekly vulnerability scanning of web-facing assets; enforce defined patch SLAs (critical patches within 7 days) | Identify, Protect | `RA-5`, `SI-2` | `2 × 4 = 8` (**Medium**) |
| **RISK-05** | Migrate to Group Managed Service Accounts (gMSA) or 25+ char random passwords; enforce AES encryption for Kerberos; alert on abnormal TGS requests (`Event ID 4769`) | Protect, Detect | `IA-5`, `AC-6`, `SI-4` | `1 × 5 = 5` (**Low**) |
| **RISK-02** | Implement parameterized queries / prepared statements; enforce server-side input validation; deploy WAF as defense-in-depth; conduct secure code reviews | Protect | `SI-10`, `SC-7` | `1 × 4 = 4` (**Low**) |
| **RISK-03** | Block public bucket access by default; enable continuous Cloud Security Posture Management (CSPM); apply least-privilege bucket policies | Protect, Detect | `AC-3`, `CM-6`, `CA-7` | `1 × 4 = 4` (**Low**) |
| **RISK-06** | Enforce Role-Based Access Control (RBAC); conduct quarterly access reviews; deprovision unused or stale accounts | Govern, Protect | `AC-2`, `AC-6` | `2 × 3 = 6` (**Low**) |
| **RISK-08** | Centralize logs in a SIEM; configure alerts for failed logins and privilege escalations; define log retention policies | Detect | `AU-6`, `SI-4` | `2 × 3 = 6` (**Low**) |
| **RISK-10** | Conduct annual vendor security assessments; mandate security requirements and breach notification clauses in contracts | Govern | `SR-6`, `SA-9` | `2 × 3 = 6` (**Low**) |
| **RISK-09** | Implement CDN with DDoS mitigation and application-layer rate limiting | Protect | `SC-5` | `2 × 2 = 4` (**Low**) |
| **RISK-04** | Enforce BitLocker full-disk encryption across all corporate laptops via MDM | Protect | `SC-28` | `1 × 3 = 3` (**Low**) |

---

## Key Recommendations

1. **Harden Identity & Endpoint Defenses:** Enforce MFA on all administrative accounts and deploy EDR and email filtering to sharply reduce ransomware likelihood.
2. **Establish Patch & Vulnerability Management:** Standardize weekly automated vulnerability scans for external-facing assets paired with strict remediation SLAs.
3. **Secure Active Directory:** Harden service account credentials (gMSA / AES) and monitor domain controller logs for Kerberoasting anomalies.
4. **Validate Business Continuity:** Test offline backup restoration quarterly and conduct an executive ransomware tabletop exercise.
5. **Centralize Security Telemetry:** Aggregate endpoint, server, and identity logs into a SIEM to reduce Mean Time to Detect (MTTD).

---

## Review, Maintenance & Limitations

### Review & Maintenance Cycle
* Reassess the risk register **every 6 months**, following any **major security incident**, or whenever **core architecture or third-party vendors change**.
* Update inherent/residual ratings, risk owners, and control implementation statuses during each review cycle.

### Assessment Limitations
* **Qualitative Estimates:** Ratings are based on assumed environmental conditions rather than empirical telemetry or penetration test results.
* **Scope Boundaries:** As a hypothetical scenario, this register highlights primary e-commerce risks rather than an exhaustive enterprise threat catalog.
* **Production Validation:** An operational assessment would require stakeholder interviews, configuration audits, and technical validation.

---

## References
* [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — *Guide for Conducting Risk Assessments*
* [NIST Cybersecurity Framework (CSF) 2.0](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final)
* [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — *Security and Privacy Controls for Information Systems and Organizations*
