# 🏥 Mediroza General Hospital
## Web Application & Information Exposure Penetration Testing

<p align="center">
  <strong>NetworkWalks Cybersecurity Internship | Week 4 (B084)</strong>
  <br>
  Authorised Educational Black-Box Security Assessment
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Assessment-Week%204-blue" alt="Week 4 Assessment">
  <img src="https://img.shields.io/badge/Testing-Black--Box-orange" alt="Black Box Testing">
  <img src="https://img.shields.io/badge/Risk%20Assessment-High-red" alt="High Risk">
  <img src="https://img.shields.io/badge/Documentation-Complete-success" alt="Documentation">
</p>

---

## 📌 Project Overview

This repository documents an authorised educational black-box penetration testing assessment of the **Mediroza General Hospital** web environment, completed as part of the NetworkWalks Cybersecurity Internship – Week 4.

The assessment focused on identifying potential information exposure, examining password-protected laboratory reports, investigating an exposed historical database backup, evaluating security risks, and preparing professional remediation recommendations.

The work involved reviewing supplied assessment evidence, analysing database backup contents offline, documenting security observations, and preparing a structured penetration testing report.

**Assessment Details**

| Particular | Details |
|---|---|
| Organisation | Mediroza General Hospital |
| Internship | NetworkWalks Cybersecurity Internship |
| Assignment | Week 4 – B084 |
| Assessment Date | 2 December 2026 |
| Assessment Type | Authorised Educational Black-Box Testing |
| Target | `https://medirozahospital.com` |
| Overall Risk Assessment | High |
| Report Version | 1.0 |

---

## 🎯 Objectives

The assessment was conducted to accomplish the following objectives:

1. **Patient Report Retrieval:** Retrieve three confidential PDF laboratory reports through the supplied report portal.
2. **PDF Password Assessment:** Assess and recover access to the encryption on all three retrieved PDF reports within the authorised exercise.
3. **Database Backup Investigation:** Examine the retrieved materials and identify additional information exposure, including employee salary and shareholder information.
4. **Professional Documentation:** Analyse the observations, assess their security impact, and prepare a structured penetration testing report with remediation recommendations.

---

## 🔍 Scope of Assessment

**In Scope**
- Supplied Mediroza General Hospital web environment.
- Laboratory report portal and PDF report evidence.
- Exposed `/old/` directory listing.
- Historical SQL database backup.
- Offline analysis of supplied database evidence.
- Security findings and remediation recommendations.

**Out of Scope**
- Social engineering.
- Denial-of-service testing.
- Systems and domains outside the authorised assignment scope.
- Destructive testing or activities that could affect real users.

All activities were limited to the authorised educational assessment.

---

## ⚙️ Assessment Methodology

The assessment followed a structured evidence-based workflow:

| Step | Activity | Purpose |
|---|---|---|
| 01 | Scope verification | Confirm the authorised target and assessment boundaries. |
| 02 | Report portal examination | Identify and retrieve the three supplied laboratory report PDFs. |
| 03 | PDF password assessment | Examine password protection and assess access recovery within the exercise. |
| 04 | Directory investigation | Review the `/old/` directory and identify the exposed SQL backup. |
| 05 | Offline database analysis | Examine the supplied SQL dump and identify sensitive information categories. |
| 06 | Security reporting | Document findings, assess risks, and recommend corrective actions. |

---

## 🖥️ Evidence & Screenshots

The following screenshots provide visual evidence of the assessment activities and observations.

### 1. Laboratory Report Portal

This screenshot demonstrates the laboratory report portal containing three pathology report entries marked as encrypted PDF files, along with their download options.

<img width="1663" height="672" alt="Lab reports" src="https://github.com/user-attachments/assets/74cbcd52-18ed-4b82-b585-24af1bd62456" />


### 2. Laboratory Report – Evidence 01

This screenshot documents the first retrieved laboratory report as part of the authorised PDF assessment.

<img width="977" height="806" alt="Report 1" src="https://github.com/user-attachments/assets/a54e43d1-e703-478f-be93-ffe668987182" />


### 3. Laboratory Report – Evidence 02

This screenshot documents the second retrieved laboratory report and supports the report examination activity.

<img width="990" height="807" alt="Report 2" src="https://github.com/user-attachments/assets/f503f643-f180-4e56-975f-386c032add27" />


### 4. Laboratory Report – Evidence 03

This screenshot documents the third retrieved laboratory report, completing the visual evidence set for the three report entries.

<img width="987" height="810" alt="Report 3" src="https://github.com/user-attachments/assets/af355e1f-71c8-4daa-88c7-e1a20cb099f3" />


### 5. Exposed Directory Listing

This screenshot demonstrates the `/old/` directory index displaying the historical SQL backup file `mediroza_db_backup_2019.sql`.

The observation highlights the security risks associated with publicly accessible backup files and directory indexing.

<img width="1657" height="317" alt="old" src="https://github.com/user-attachments/assets/acc515ad-e321-45b5-a693-b4cdc54aab31" />


> **Evidence protection:** Publicly shared screenshots must be sanitised to remove patient information, personal identifiers, credentials, and other confidential details. The screenshots are supporting evidence and do not independently establish every security conclusion.

---

## 🚨 Key Security Findings

The assessment identified three primary findings.

| Finding ID | Security Finding | Severity |
|---|---|---|
| F-01 | Exposed directory listing and downloadable SQL backup | High |
| F-02 | Sensitive employee and shareholder information in the backup | High |
| F-03 | Patient report confidentiality and download-control concerns requiring validation | High |

### F-01: Exposed Directory Listing and SQL Backup

**Observation:** The `/old/` directory displayed an index containing `mediroza_db_backup_2019.sql`, with a displayed file size of 7 KB.

**Potential Impact:**
- Unauthorised access to historical backup files.
- Exposure of internal file names and directory information.
- Increased risk of information disclosure.

**Recommendation:**
- Disable directory indexing.
- Block public access to backup files.
- Store database backups outside the public web root.
- Implement access controls and deployment security checks.

### F-02: Sensitive Employee and Shareholder Information

**Observation:** Offline examination of the supplied historical SQL backup identified:

- 30 staff records containing job title, department, and monthly salary fields.
- 10 shareholder records containing share percentage, shares held, and share class.
- Shareholder percentages totalling 100%, representing 1,000,000 shares.

**Potential Impact:**
- Employee privacy exposure.
- Targeted phishing and impersonation risks.
- Disclosure of organisational and ownership information.

**Recommendation:**
- Treat the exposed backup as potentially compromised.
- Remove public copies and investigate access logs.
- Review exposed information and rotate any compromised secrets.
- Apply secure backup storage and retention policies.

**Note:** The backup dates to 27 August 2019. Its contents should not be interpreted as current employee or ownership information.

### F-03: Patient Report Confidentiality and Download Controls

**Observation:** The supplied portal evidence displayed three encrypted PDF laboratory reports with download controls. The corresponding screenshots showed opened report documents.

**Potential Impact:**
- Potential exposure of sensitive health information.
- Privacy and confidentiality risks.
- Unauthorised report access if access controls are insufficient.

**Recommendation:**
- Enforce authenticated sessions.
- Implement per-user authorisation for report access.
- Use non-guessable report identifiers.
- Apply password-attempt rate limiting.
- Review encryption and secure password delivery.
- Maintain download logs and monitor unusual access.

**Important:** The available screenshots do not independently establish that the report portal was publicly accessible without authentication.

---

## 🛡️ Remediation Plan

The following actions are recommended to address the identified security concerns.

| Priority | Recommended Action | Timeframe |
|---|---|---|
| P0 | Remove public access to `/old/` and the exposed SQL backup; disable directory listing. | Immediate |
| P0 | Preserve forensic copies and review server access logs. | Immediate |
| P1 | Audit exposed backups and remove sensitive artefacts from web directories. | 24–72 hours |
| P1 | Validate authentication and per-user report authorisation. | 7 days |
| P1 | Review PDF encryption and password handling. | 7 days |
| P2 | Implement backup retention, monitoring, and deployment security checks. | 30 days |
| P2 | Conduct a focused security retest and document closure evidence. | After remediation |

---

## 📄 Project Documentation

The complete penetration testing assessment report is available below.

📑 **[View / Download Mediroza Penetration Testing Report (PDF)](Mediroza_Penetration_Test_Report.pdf)**

The report contains:

- Executive Summary
- Assessment Objectives and Scope
- Testing Methodology
- Evidence and Observations
- Security Findings and Risk Ratings
- Remediation Plan
- Conclusion
- Evidence Register
- Limitations and Assumptions

---

## 📊 Assessment Outcome

The assessment demonstrated the importance of secure backup storage, directory access restrictions, sensitive information protection, and appropriate access controls for healthcare-related documents.

The most significant evidenced concern was the exposure of a historical SQL backup through a browsable directory. The report portal evidence also highlighted the need to validate patient report confidentiality and download security.

The assessment resulted in three documented security findings, corresponding remediation recommendations, and a structured professional security report.

---

## ⚠️ Limitations & Responsible Disclosure

- This was an authorised educational black-box assessment.
- The analysis was based on the supplied screenshots, report evidence, and historical SQL backup.
- The database backup was dated 27 August 2019.
- The available evidence does not establish server-side code execution, database write access, privilege escalation, or network pivoting.
- The report does not claim that the identified issues were remediated or independently retested.
- Sensitive personal and health information is excluded from the public-safe documentation.

This project is an educational security assessment and does not constitute a legal determination or certification of security compliance.

---

## 🎓 Key Learning Outcomes

Through this assignment, I gained practical experience in:

- Understanding authorised black-box penetration testing.
- Examining web application information exposure.
- Assessing password-protected PDF documents.
- Investigating historical SQL database backups.
- Identifying sensitive information exposure.
- Evaluating security risks and their potential impact.
- Developing practical remediation recommendations.
- Preparing structured cybersecurity assessment documentation.

---

## 👩‍💻 Author

**Mansi Patel**

Cybersecurity Intern – NetworkWalks

**Assignment:** Week 4 – B084

**LinkedIn:** https://www.linkedin.com/in/mansi-patel-8a2715346/

---

<p align="center">
  <strong>Mediroza General Hospital – Week 4 Penetration Testing</strong>
  <br>
  <em>Learn • Analyse • Identify • Secure</em>
</p>
