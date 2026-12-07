NIST SP 800-30 Risk Assessment & Risk Register

A practical risk assessment for a hypothetical e-commerce company (Techworx Solutions), following NIST SP 800-30 Rev. 1 (Guide for Conducting Risk Assessments). Controls are mapped to the NIST Cybersecurity Framework (CSF) 2.0 and NIST SP 800-53 Rev. 5.

Note: Techworx Solutions is a fictional scenario created for learning and portfolio purposes. All assets, ratings and findings are assumptions, not data from a real organization.

1. Scope and Assumptions
Item	Detail
In scope	Internal network, Active Directory, e-commerce web application and database, cloud storage, employee laptops
Data	Customer PII and payment-related information
Out of scope	Physical security, third-party risk beyond the payment provider
Assumed environment	~150 employees, one web storefront, cloud-hosted storage, Windows domain for staff
Assessment type	Qualitative / semi-quantitative (1-5 scales)
2. Methodology (mapped to NIST SP 800-30 steps)
Prepare: defined purpose, scope, assumptions and rating scales (this section).
Conduct: identified threat events and vulnerabilities, estimated likelihood and impact, calculated risk.
Communicate: summarized results for leadership (Sections 6 and 7).
Maintain: defined a review cycle (Section 8).

Risk Score = Likelihood x Impact

Likelihood scale
Score	Level	Meaning
1	Very Low	Highly unlikely in the next 12 months
2	Low	Unlikely, but possible
3	Moderate	Could occur in the next 12 months
4	High	Likely to occur in the next 12 months
5	Very High	Expected or already occurring
Impact scale
Score	Level	Meaning
1	Very Low	Negligible disruption or cost
2	Low	Minor disruption, quickly recovered
3	Moderate	Noticeable disruption, limited data exposure
4	High	Major outage or significant data exposure
5	Very High	Severe harm: large-scale data breach, extended outage, regulatory or legal consequences
Risk rating bands
Score	Rating	Expected response
15 - 25	High	Treat immediately
7 - 14	Medium	Treat within planned timeline
1 - 6	Low	Monitor or accept
3. Risk Register
ID	Asset	Threat event	Vulnerability	L	I	Score	Rating	Owner	Treatment
RISK-01	E-commerce database	Ransomware delivered via phishing	No MFA on admin accounts; no email filtering or EDR; backups not tested	4	5	20	High	CISO	Mitigate
RISK-07	Web server	Exploitation of unpatched software	No regular patching or scanning schedule	4	4	16	High	IT Manager	Mitigate
RISK-05	Active Directory	Kerberoasting leading to service-account compromise	Service accounts with weak or non-expiring passwords	3	5	15	High	IT Manager	Mitigate
RISK-02	Web server	SQL injection breach	Unsanitized input on checkout form	3	4	12	Medium	Dev Lead	Mitigate
RISK-03	Cloud storage	Publicly exposed bucket	Misconfigured access permissions	3	4	12	Medium	Cloud Engineer	Mitigate
RISK-06	Internal systems	Insider misuse of excessive access	Over-privileged accounts; no periodic access review	3	4	12	Medium	IT Manager	Mitigate
RISK-08	Enterprise logging	Attack goes undetected	Logs not centralized; no alerting on authentication anomalies	3	4	12	Medium	SOC Lead	Mitigate
RISK-10	Payment provider	Compromise of third-party vendor	No vendor security review	2	5	10	Medium	Risk Manager	Transfer / Mitigate
RISK-09	Storefront	Denial-of-service attack	No rate limiting or traffic filtering	3	3	9	Medium	IT Manager	Mitigate
RISK-04	Employee laptops	Data exposure after device theft	Unencrypted drives	2	3	6	Low	IT Manager	Mitigate
4. Heat Map (Likelihood vs. Impact)
Likelihood \ Impact	1	2	3	4	5
5					
4				RISK-07	RISK-01
3			RISK-09	RISK-02, RISK-03, RISK-06, RISK-08	RISK-05
2			RISK-04		RISK-10
1					
5. Treatment Plan and Control Mapping
ID	Planned controls	NIST CSF 2.0	NIST SP 800-53	Residual (L x I)
RISK-01	Email filtering, EDR on endpoints and servers, MFA for admin accounts, user phishing training, immutable offline backups with quarterly restore tests	Protect, Detect, Recover	SI-3, AT-2, IA-2, CP-9, CP-10	2 x 5 = 10 (Medium)
RISK-07	Weekly vulnerability scanning of web-facing assets, defined patch SLAs (critical within 7 days)	Identify, Protect	RA-5, SI-2	2 x 4 = 8 (Medium)
RISK-05	Group Managed Service Accounts or 25+ character random passwords for service accounts, use AES encryption for Kerberos, alert on abnormal Kerberos ticket requests (Event ID 4769)	Protect, Detect	IA-5, AC-6, SI-4	1 x 5 = 5 (Low)
RISK-02	Parameterized queries / prepared statements, server-side input validation, WAF as a second layer, code review	Protect	SI-10, SC-7	1 x 4 = 4 (Low)
RISK-03	Block public access by default, continuous cloud configuration monitoring (CSPM), least-privilege bucket policies	Protect, Detect	AC-3, CM-6, CA-7	1 x 4 = 4 (Low)
RISK-06	Role-based access, quarterly access reviews, remove unused accounts	Protect, Govern	AC-2, AC-6	2 x 3 = 6 (Low)
RISK-08	Centralize logs in a SIEM, alert on failed logins and privilege changes, define log retention	Detect	AU-6, SI-4	2 x 3 = 6 (Low)
RISK-10	Annual vendor security review, contract security requirements, incident notification clause	Govern	SR-6, SA-9	2 x 3 = 6 (Low)
RISK-09	CDN or DDoS protection, rate limiting	Protect	SC-5	2 x 2 = 4 (Low)
RISK-04	BitLocker full-disk encryption enforced via MDM	Protect	SC-28	1 x 3 = 3 (Low)

Residual risk is the estimated score after the planned controls are in place.

6. Executive Summary
Three High risks need immediate action: ransomware (RISK-01), unpatched web software (RISK-07) and Active Directory service-account compromise (RISK-05).
Across all ten risks, planned controls would reduce every rating to Medium or Low.
Highest-value actions: enforce MFA, deploy email filtering and EDR, build a patching schedule, and test backup restores.
7. Key Recommendations
Enforce MFA on all administrative accounts and add EDR and email filtering to reduce ransomware likelihood.
Standardize patch and vulnerability management with a weekly scan schedule for web-facing assets.
Harden Active Directory service accounts and monitor for Kerberoasting activity.
Test backup restoration quarterly and run a ransomware tabletop exercise.
Centralize logging so attacks are detected quickly.
8. Review and Maintenance

Reassess the register every 6 months, after any major incident, and whenever systems or vendors change. Update ratings, owners and treatment status each cycle.

9. Limitations
Ratings are qualitative estimates based on assumed conditions, not measured data.
The scenario is hypothetical and does not cover every possible risk.
A real assessment would involve interviews with asset owners and review of actual configurations.
10. References
NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments
NIST Cybersecurity Framework (CSF) 2.0
NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations
