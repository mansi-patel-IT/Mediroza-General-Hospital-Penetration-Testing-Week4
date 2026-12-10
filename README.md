# 🏥 Mediroza General Hospital
## Web Application Penetration Testing & Sensitive Information Exposure Assessment

<p align="center">

**NetworkWalks Cybersecurity Internship | Week 4 – B084**

**Authorised Educational Black-Box Security Assessment**

</p>

---

## 📌 1. Project Overview

This repository documents a practical penetration testing assessment of the Mediroza General Hospital web environment, completed as part of the NetworkWalks Cybersecurity Internship – Week 4 (B084).

The assessment focused on identifying information exposure, investigating a patient laboratory report portal, assessing password-protected PDF documents, examining an exposed historical SQL database backup, and analysing sensitive organisational information.

The practical investigation involved Kali Linux, HTTP-based web information discovery, PDF hash extraction, password recovery techniques, offline SQL database analysis, and professional security reporting.

The primary objective was to understand how exposed resources and insufficient security controls can create risks for healthcare organisations.

## 🎯 2. Project Objectives

The assessment was conducted with the following objectives:

1. **Web Information Discovery:** Investigate the target environment and examine its `robots.txt` file for exposed paths and information.
2. **Patient Portal Investigation:** Identify and retrieve the three supplied password-protected laboratory PDF reports.
3. **PDF Password Assessment:** Extract PDF password hashes and perform authorised password-recovery exercises.
4. **Directory Investigation:** Identify exposed directories and investigate the historical `/old/` directory.
5. **Database Backup Analysis:** Examine the historical SQL backup and identify sensitive employee and shareholder information.
6. **Data Organisation:** Organise extracted salary information into a structured two-column presentation for analysis.
7. **Security Assessment:** Identify security weaknesses, evaluate potential impacts, and recommend appropriate remediation measures.
8. **Professional Reporting:** Document the complete assessment with supporting evidence and recommendations.

---

## 📋 3. Assessment Information

| Particular | Details |
|---|---|
| Organisation | Mediroza General Hospital |
| Internship | NetworkWalks Cybersecurity Internship |
| Assignment | Week 4 – B084 |
| Assessment Date | 2 December 2026 |
| Assessment Type | Authorised Educational Black-Box Testing |
| Operating Environment | Kali Linux |
| Web Investigation | HTTP / Browser |
| PDF Assessment | NetworkWalks Hash Calculator |
| Password Recovery | NetworkWalks Password Cracker / practical recovery method |
| Database Analysis | Historical SQL Backup |
| Overall Risk Assessment | High |
| Report Version | 1.0 |

**Target:** `https://medirozahospital.com`

**Laboratory resource investigated:** `http://mediroza/robots.txt`

The laboratory hostname was used during the practical exercise.

---

## 🔍 4. Scope of Assessment

### In Scope

- Supplied Mediroza General Hospital web environment.
- `robots.txt` investigation.
- Patient laboratory report portal.
- Three supplied encrypted PDF reports.
- PDF hash extraction and password assessment.
- Exposed `/old/` directory.
- Historical SQL database backup.
- Offline database investigation.
- Employee salary and shareholder information analysis.
- Security findings and remediation recommendations.

### Out of Scope

- Social engineering.
- Denial-of-service testing.
- Unauthorised third-party systems.
- Destructive testing.
- Activities affecting real users or production services.

All practical activities were limited to the authorised educational exercise.

---

# ⚙️ 5. Practical Implementation – Step-by-Step Methodology

## Step 1: Initial Web Investigation – robots.txt

**Environment:** Kali Linux

**Resource:** `http://mediroza/robots.txt`

I started the practical investigation by accessing the target's `robots.txt` file through HTTP.

The purpose was to examine information intentionally or unintentionally disclosed through the file.

### Activities performed

1. Opened the Kali Linux environment.
2. Accessed the supplied laboratory hostname.
3. Requested the `/robots.txt` resource using HTTP.
4. Examined the information and paths listed in the file.
5. Used the discovered information as a starting point for further investigation.

### Security observation

A robots.txt file can disclose paths that website administrators intend search-engine crawlers to avoid.

However, it does not provide access control or protect sensitive resources.

**Security risk:** Exposing sensitive paths or internal application information through publicly accessible files can assist further reconnaissance.

---

## Step 2: Patient Laboratory Portal Investigation

After examining the web information, I proceeded to the supplied patient laboratory report portal.

I identified three password-protected PDF laboratory reports available through the portal.

### Activities performed

1. Opened the laboratory report portal.
2. Examined the available report entries.
3. Identified three encrypted PDF documents.
4. Downloaded the supplied reports for the authorised assessment.
5. Examined their password protection.

### Observation

Three password-protected PDF reports were identified.

The next stage involved assessing their password protection and verifying document access.

---

## Step 3: PDF Hash Extraction – NetworkWalks Hash Calculator

**Tool:** NetworkWalks Academy – Hash Calculator

**Official Tool:** https://networkwalks.com/hash-calculator/

I used the NetworkWalks Hash Calculator for all three password-protected PDF reports.

The tool provides a PDF hash extraction function that generates a crackable PDF hash for password-recovery exercises.

### Activities performed

1. Opened the NetworkWalks Hash Calculator.
2. Selected the PDF functionality.
3. Loaded the first password-protected PDF.
4. Extracted its PDF password hash.
5. Repeated the process for the second PDF.
6. Repeated the process for the third PDF.
7. Used the extracted hashes in the corresponding password-assessment exercises.

### Assessment results

| Document | Hash Extraction |
|---|---|
| Laboratory Report 1 | NetworkWalks Hash Calculator |
| Laboratory Report 2 | NetworkWalks Hash Calculator |
| Laboratory Report 3 | NetworkWalks Hash Calculator |

### Technical understanding

A PDF password hash is a representation of the information required for a password-verification or recovery process.

The hash extraction process allows the password protection to be assessed without directly modifying the original PDF document.

The NetworkWalks tool performs its file processing locally in the browser.

---

## Step 4: PDF Password Recovery Assessment

After extracting the hashes, I proceeded with the password-recovery exercises.

### Reports 1 and 2

For the first and second PDF reports, I applied the password-recovery method used during the practical exercise.

The extracted PDF hashes were used as part of the assessment, and access was verified by opening the corresponding documents.

### Report 3 – Dictionary-Based Password Attack

**Tool:** NetworkWalks Academy – Password Cracker

**Official Tool:** https://networkwalks.com/password-cracker/

For the third PDF report, I used the NetworkWalks Password Cracker to perform a wordlist-based dictionary attack.

### Activities performed

1. Opened the NetworkWalks Password Cracker.
2. Supplied the extracted PDF hash.
3. Selected the available wordlist.
4. Started the dictionary-based password recovery process.
5. Examined the result for a matching password.
6. Used the recovered password to open the corresponding PDF.
7. Verified successful document access.

### Tool references

- [NetworkWalks Hash Calculator](https://networkwalks.com/hash-calculator/)
- [NetworkWalks Password Cracker](https://networkwalks.com/password-cracker/)

### Security observation

Dictionary attacks demonstrate why weak, predictable and commonly used passwords can create risks for encrypted documents.

Strong, unique passwords and secure password-management practices are important for protecting confidential documents.

**Privacy note:** Actual passwords, extracted hashes and confidential patient information are excluded from this public repository.

---

## Step 5: Exposed `/old/` Directory Investigation

During the subsequent investigation, I examined the exposed `/old/` directory.

The directory listing revealed a historical SQL database backup.

**Identified file:**

`mediroza_db_backup_2019.sql`

**Displayed file size:** Approximately 7 KB.

### Activities performed

1. Investigated the exposed `/old/` directory.
2. Examined the directory listing.
3. Identified the historical SQL backup file.
4. Retrieved the supplied backup for the authorised assessment.
5. Examined the backup offline.

### Security observation

Database backups should never be placed in publicly accessible directories without appropriate access restrictions.

An exposed database backup may contain confidential organisational information even when it is no longer actively used.

---

## Step 6: Historical SQL Database Analysis

After identifying the historical database backup, I examined its contents to understand the information stored in the database.

The investigation identified two important categories of information.

### A. Employee / Staff Information

The historical backup contained 30 staff records.

The information included:

- Employee-related records.
- Job titles.
- Departments.
- Monthly salary fields.

### B. Shareholder Information

The historical backup also contained 10 shareholder records.

The information included:

- Share percentages.
- Shares held.
- Share classes.

The shareholder percentages totalled 100%, representing 1,000,000 shares.

### Analysis summary

| Data Category | Records Identified |
|---|---:|
| Staff Information | 30 |
| Shareholder Information | 10 |
| Total Records Across Both Categories | 40 |
| Total Shareholder Percentage | 100% |
| Total Shares Represented | 1,000,000 |

**Important:** The database backup dates to 27 August 2019. Its contents should not be treated as current employee or ownership information.

---

## Step 7: Staff Salary Data Organisation Using ChatGPT

During the database investigation, I identified employee salary information within the historical SQL backup.

To make the extracted information easier to read and analyse, I used ChatGPT to organise the salary information into a structured two-column table.

### Activities performed

1. Identified the relevant staff salary information in the supplied database backup.
2. Organised the relevant fields for analysis.
3. Used ChatGPT to help arrange the information into a two-column presentation.
4. Reviewed the resulting structure for readability.
5. Used the organised information as part of the assessment analysis.

### Purpose

The objective was to make the extracted salary information easier to understand and present.

### Security significance

Employee salary information is sensitive organisational information.

If exposed without authorisation, it may create:

- Employee privacy concerns.
- Targeted phishing risks.
- Impersonation opportunities.
- Internal confidentiality issues.

**Privacy protection:** Individual employee names, actual salary figures and confidential records are not reproduced in this public README.

---

# 🖥️ 6. Evidence and Screenshots

The following screenshots are included in the repository to document the practical assessment.

### 1. Patient Laboratory Reports Portal

<img width="1663" height="672" alt="Lab reports" src="https://github.com/user-attachments/assets/0110d573-7dc7-4c78-98fb-bac21afbb4fa" />


**Description:** Shows the patient laboratory report portal and the three encrypted PDF report entries.

### 2. Laboratory Report – Evidence 01

<img width="977" height="806" alt="Report 1" src="https://github.com/user-attachments/assets/d02485b4-935f-42ef-abf5-64ed4543b09f" />


**Description:** Supporting evidence for the first laboratory PDF assessment.

### 3. Laboratory Report – Evidence 02

<img width="990" height="807" alt="Report 2" src="https://github.com/user-attachments/assets/41c1b835-f510-4dfb-9add-86dd4032822e" />


**Description:** Supporting evidence for the second laboratory PDF assessment.

### 4. Laboratory Report – Evidence 03

<img width="987" height="810" alt="Report 3" src="https://github.com/user-attachments/assets/e4e1921a-e46e-4f14-b21a-d14e5528555b" />


**Description:** Supporting evidence for the third laboratory PDF assessment.

### 5. Exposed Historical Directory

<img width="1657" height="317" alt="old" src="https://github.com/user-attachments/assets/c318f94d-740e-4df2-951b-f0b4e92aa5a2" />


**Description:** Demonstrates the exposed `/old/` directory listing and the historical SQL database backup.

### Evidence integrity and privacy

Screenshots are included to support the assessment observations.

Before public submission, all evidence must be checked for:

- Patient names and medical information.
- Employee names and salary figures.
- Actual passwords and extracted hashes.
- Personal identifiers.
- Confidential database records.

Only appropriately redacted evidence should be publicly shared.

---

# 🚨 7. Key Security Findings

The assessment identified three primary security findings.

| Finding ID | Security Finding | Severity |
|---|---|---|
| F-01 | Exposed directory listing and downloadable SQL backup | High |
| F-02 | Sensitive employee and shareholder information in the backup | High |
| F-03 | Patient report confidentiality and download-control concerns requiring validation | High |

## F-01: Exposed Directory Listing and SQL Backup

**Severity:** High

**Observation:**

The exposed `/old/` directory displayed a historical SQL database backup named `mediroza_db_backup_2019.sql`.

**Potential impact:**

- Unauthorised access to historical backup files.
- Exposure of internal organisational information.
- Disclosure of sensitive database contents.

**Recommendations:**

1. Disable public directory indexing.
2. Block public access to backup files.
3. Store database backups outside the public web root.
4. Implement appropriate access controls.
5. Conduct regular security checks of deployed web directories.

## F-02: Sensitive Employee and Shareholder Information

**Severity:** High

**Observation:**

Offline analysis of the historical SQL backup identified 30 staff records and 10 shareholder records.

The information included employee salary fields, departments, job titles, share percentages, shares held and share classes.

**Potential impact:**

- Employee privacy exposure.
- Targeted phishing and impersonation.
- Disclosure of confidential organisational information.
- Unauthorised access to historical business information.

**Recommendations:**

1. Treat the exposed backup as potentially compromised.
2. Remove publicly accessible backup files.
3. Investigate server access logs.
4. Review exposed information and rotate any compromised secrets.
5. Implement secure backup storage and retention policies.
6. Apply least-privilege access controls.

## F-03: Patient Report Confidentiality and Download Controls

**Severity:** High

**Observation:**

The supplied patient laboratory portal displayed three password-protected PDF reports with download options.

**Potential impact:**

- Exposure of sensitive health information.
- Unauthorised report access if access controls are insufficient.
- Patient privacy and confidentiality risks.

**Recommendations:**

1. Enforce authenticated user sessions.
2. Implement per-user report authorisation.
3. Use non-guessable report identifiers.
4. Apply password-attempt rate limiting.
5. Review PDF encryption and password-management practices.
6. Maintain download logs and monitor suspicious access.

**Assessment limitation:** The available screenshots do not independently establish that the report portal was publicly accessible without authentication.

---

# 🛡️ 8. Security Remediation Plan

The following recommendations are prioritised according to their potential security impact.

| Priority | Recommended Action | Suggested Timeframe |
|---|---|---|
| P0 | Remove public access to the exposed SQL backup and disable directory listing. | Immediate |
| P0 | Preserve evidence and review server access logs. | Immediate |
| P1 | Audit historical backups and remove sensitive files from public directories. | 24–72 hours |
| P1 | Validate authentication and report-level authorisation. | 7 days |
| P1 | Review PDF encryption and password-management practices. | 7 days |
| P2 | Implement secure backup retention and monitoring. | 30 days |
| P2 | Conduct a security retest and document remediation evidence. | After remediation |

---

# 📄 9. Project Report

The complete penetration testing assessment report is included in this repository.

📑 **[View / Download Mediroza Penetration Testing Report](Mediroza_Penetration_Test_Report.pdf)**

The report contains:

- Executive Summary.
- Assessment Objectives.
- Scope and Methodology.
- Practical Investigation.
- Evidence and Observations.
- Security Findings.
- Risk Assessment.
- Remediation Recommendations.
- Conclusion.
- Evidence Register.
- Limitations and Assumptions.

---

# 📊 10. Overall Assessment Outcome

The Week 4 practical assessment provided experience in investigating web information exposure, analysing password-protected PDF documents, examining historical database backups and identifying sensitive organisational information.

The investigation demonstrated the following:

- Information disclosed through `robots.txt` can assist reconnaissance.
- Password-protected PDF files can be assessed through hash extraction and password-recovery techniques.
- Dictionary-based attacks can identify weak or predictable passwords.
- Publicly accessible database backups can expose sensitive organisational information.
- Historical employee and shareholder information requires appropriate protection.
- Security findings should be supported by evidence and accompanied by practical remediation recommendations.

The assessment resulted in three documented security findings and a structured penetration testing report.

---

# ⚠️ 11. Limitations and Responsible Disclosure

- This was an authorised educational black-box security assessment.
- Activities were limited to the supplied educational environment and materials.
- The historical database backup was dated 27 August 2019.
- The analysis does not establish that historical records represent current organisational information.
- The available evidence does not establish server-side code execution, database write access, privilege escalation or network pivoting.
- The report does not claim that the identified issues were remediated or independently retested.
- Sensitive patient, employee and organisational information is excluded from this public documentation.

This project is intended for cybersecurity education and responsible security assessment.

---

# 🎓 12. Key Learning Outcomes

Through this practical assignment, I developed experience in:

- Understanding authorised black-box penetration testing.
- Using Kali Linux for web investigation.
- Investigating HTTP resources and `robots.txt`.
- Examining patient laboratory report portals.
- Extracting PDF password hashes.
- Understanding password-recovery techniques.
- Performing dictionary-based password assessments.
- Investigating exposed directories.
- Analysing historical SQL database backups.
- Identifying employee salary and shareholder information.
- Organising extracted information using ChatGPT.
- Understanding healthcare data confidentiality.
- Evaluating security risks and potential impacts.
- Preparing professional security findings and remediation recommendations.

---

# 👩‍💻 13. Author Information

**Mansi Patel**

Cybersecurity Intern – NetworkWalks

**Assignment:** Week 4 – B084

**LinkedIn:** https://www.linkedin.com/in/mansi-patel-8a2715346/

---

## ⭐ Project Summary

**Mediroza General Hospital – Week 4 Penetration Testing**

A practical cybersecurity assessment covering web information discovery, PDF password assessment, exposed database backup investigation, sensitive information analysis and security remediation.

**Learn • Investigate • Analyse • Identify • Secure**
