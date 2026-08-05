# GRC-Risk-Assessment-NIST-800-30
A practical Risk Assessment and Risk Register based on NIST SP 800-30 guidelines.
#  NIST SP 800-30 Risk Assessment & Risk Register

##  Project Overview
This project demonstrates a practical Risk Assessment performed for a hypothetical e-commerce platform (**Techworx Solutions**). The assessment follows the **NIST SP 800-30 Rev. 1** framework (*Conducting Risk Assessments*) to identify, analyze, and document organizational IT risks.

---

##  Methodology & Scope
- **Framework**: NIST SP 800-30 Rev. 1
- **Scope**: Internal network, Customer Data (PII/Payment info), and Web Infrastructure.
- **Risk Calculation**: $\text{Risk Level} = \text{Likelihood} \times \text{Impact}$ (Scaled 1–5).

---

##  Risk Register Matrix

| Risk ID | Asset / System | Threat Event | Vulnerability | Likelihood (1-5) | Impact (1-5) | Risk Score | Planned Mitigation |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **RISK-01** | E-commerce DB | Ransomware attack via phishing | Lack of Multi-Factor Authentication (MFA) | 4 | 5 | **20 (High)** | Enforce MFA across all administrative accounts; implement immutable backups. |
| **RISK-02** | Web Server | SQL Injection (SQLi) breach | Unsanitized user inputs on checkout form | 3 | 4 | **12 (Medium)** | Deploy Web Application Firewall (WAF); patch input validation routines. |
| **RISK-03** | Cloud Storage | Publicly exposed S3 bucket | Misconfigured access permissions | 3 | 4 | **12 (Medium)** | Implement automated cloud posture management (CSPM) and enforce bucket privacy policies. |
| **RISK-04** | Employee Laptops | Data leakage upon theft | Unencrypted hard drives | 2 | 3 | **6 (Low)** | Enforce BitLocker drive encryption across all corporate laptops via MDM. |

---

##  Executive Key Recommendations      
1. **Enforce MFA Immediately**: Mitigates high-probability identity-based attack vectors.
2. **Standardize Patch & Vulnerability Management**: Weekly scanning schedule for web-facing assets.
3. **Incident Response Drills**: Conduct quarterly tabletop exercises simulating ransomware recovery.
