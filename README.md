# Mediroza-General-Hospital-Penetration-Testing-Week4
Authorised Black-Box Penetration Testing of Mediroza General Hospital | NetworkWalks Cybersecurity Internship – Week 4 (B084). PDF Security Assessment, Information Exposure Analysis, Database Backup Investigation and Professional Security Reporting.
# MEDIROZA GENERAL HOSPITAL
## Web Application & Information Exposure Penetration Test Report

**Assessment date:** 2 December 2026  
**Target in scope:** `https://medirozahospital.com`  
**Report version:** 1.0  
**Assessment type:** Authorised educational black-box assessment  
**Classification:** Confidential assessment report — redact before public sharing

---

## 1. Executive summary

This report documents an authorised, educational black-box security assessment of the Mediroza General Hospital web environment. The supplied evidence indicates that a web-accessible /old/ directory exposed a directory index containing a 2019 SQL backup (mediroza_db_backup_2019.sql). Review of the supplied backup identified staff salary records and shareholder information. The assessment also obtained three password-protected pathology PDF reports through the report portal and the screenshots show their contents after opening. These records contain highly sensitive personal and health information. This report intentionally excludes patient names, identifiers, dates of birth, clinical results, staff contact details, national identifiers and individual employee salary values.

### Overall assessment
**Risk: High.** The most significant evidenced issue is exposure of a historical SQL backup through a browsable web directory. The backup contains employee compensation and shareholder information. The report portal evidence also shows access to three encrypted pathology PDFs; because these contain health information, report access control and password handling require careful validation.

## 2. Objectives and scope

The assignment objectives were:
- **M1:** Retrieve three confidential patient PDF laboratory reports.
- **M2:** Assess/recover access to the encryption on all three retrieved PDFs.
- **M3:** Examine the retrieved material and identify further critical server exposure, including employee salary and shareholder information.
- **M4:** Document the assessment professionally.

**In-scope target:** `https://medirozahospital.com`  
**Out of scope:** Social engineering, denial-of-service testing, and any systems or domains outside the written assignment scope. Testing should stop if an action risks service availability or affects real users.

## 3. Methodology

1. Confirm the written scope and authorised target.
2. Browse the target's report functionality and identify the three report-download items.
3. Save the supplied report files as evidence and assess their password protection within the authorised exercise.
4. Review the `/old/` directory listing and identify the exposed SQL backup.
5. Parse the supplied SQL backup offline and identify the categories and scale of exposed records.
6. Correlate observations with screenshots, record limitations, and prepare remediation guidance.

No destructive testing was performed or is claimed in this report.

## 4. Evidence and observations

### 4.1 Report portal
The supplied portal screenshot shows a “My lab reports” page with three pathology report entries, each marked **PDF (encrypted)** and accompanied by a Download control. The separate report screenshots show opened pathology report documents.

**Security significance:** Health reports are highly sensitive. The evidence supports a review of authentication, per-record authorisation, encryption, password delivery and download logging. The screenshots alone do not prove that the portal was publicly accessible without authentication.

### 4.2 Exposed `/old/` directory
A browser screenshot shows an index page titled **Index of /old/** and lists `mediroza_db_backup_2019.sql` (displayed size: 7 KB).

**Security significance:** Backup files should never be directly downloadable from a public web directory. Directory indexing also reveals retained file names and can expose additional forgotten artefacts.

### 4.3 SQL backup contents
The supplied SQL dump identifies a database named `mediroza_hr` and a backup timestamp of **2019-08-27 02:14:03**. Offline review identified:
- **30 staff records**, including job title, department and monthly salary fields.
- **10 shareholder records**, including share percentage, shares held and share class.
- The shareholder percentages in the supplied records total **100%**, representing **1,000,000 shares**.

The backup is historical. The records should not be assumed to describe current staffing, salaries or ownership. Individual names, salaries, contact information and identifiers are deliberately omitted from this public-safe report.

## 5. Findings and risk ratings

| ID | Finding | Severity |
|---|---|---|
| F-01 | Exposed directory listing and downloadable SQL backup | High |
| F-02 | Sensitive employee and shareholder information in backup | High |
| F-03 | Access to password-protected patient report files; access controls require validation | High |

### F-01 — Exposed directory listing and backup file
**Evidence:** `/old/` directory index and the SQL backup filename/size.  
**Impact:** A visitor able to reach the directory may enumerate and retrieve backup files.  
**Recommendation:** Disable directory indexing; deny public access to backup/archive/temp files; store backups outside the web root; require strong access controls; add automated deployment checks.

### F-02 — Sensitive employee and shareholder information in exposed backup
**Evidence:** SQL dump tables containing 30 staff records and 10 shareholder records.  
**Impact:** Potential privacy harm, targeted phishing, impersonation and organisational reconnaissance.  
**Recommendation:** Treat the exposed backup as compromised; remove public copies; review access logs; rotate any secrets found; assess notification obligations; enforce retention and secure backup storage policies.

### F-03 — Patient report confidentiality and download controls
**Evidence:** Portal page showing three encrypted PDF report downloads and screenshots of opened pathology reports.  
**Impact:** Exposure of health information would create serious privacy and regulatory consequences.  
**Recommendation:** Enforce authenticated sessions and per-user object-level authorisation; use non-guessable report IDs; rate-limit password attempts; transmit passwords separately; use modern encryption; audit downloads and alert on unusual access.

## 6. Remediation plan

| Priority | Action | Suggested timeframe |
|---|---|---|
| P0 | Remove public access to `/old/` and the SQL backup; disable directory listing | Immediate |
| P0 | Preserve forensic copies and review web/server access logs for backup downloads | Immediate |
| P1 | Audit all exposed backups and remove sensitive artefacts from web roots and deployment packages | 24–72 hours |
| P1 | Validate report authentication and per-user authorisation for every report ID and download endpoint | 7 days |
| P1 | Review PDF encryption/password generation and secure password delivery | 7 days |
| P2 | Implement backup retention, access monitoring, secret scanning and deployment security checks | 30 days |
| P2 | Conduct a focused retest and document closure evidence | After remediation |

## 7. Conclusion

The evidence demonstrates a significant information-disclosure risk associated with a browsable `/old/` directory and a downloadable historical HR database backup. The backup contains sensitive employee compensation and shareholder information. The patient-report screenshots additionally justify a focused validation of report access controls and password handling. The highest-priority remediation is to remove public backup exposure, preserve logs, and verify that only authorised users can access their own reports.

## 8. Evidence register

Public-safe evidence images are included in the `evidence/` folder:
<img width="1663" height="672" alt="Screenshot 2026-12-02 120450" src="https://github.com/user-attachments/assets/d692257c-1161-4c5a-ab93-467824831453" />

Report 1.
<img width="977" height="806" alt="Screenshot 2026-12-02 121739" src="https://github.com/user-attachments/assets/6f865f01-d5d9-4ba2-bf16-f5ea0f23b328" />

Report 2.
<img width="990" height="807" alt="Screenshot 2026-12-02 121834" src="https://github.com/user-attachments/assets/98c3207d-052a-4c3e-a084-d3c2aabae6eb" />

Report 3.
<img width="987" height="810" alt="Screenshot 2026-12-02 122541" src="https://github.com/user-attachments/assets/e3658326-63f4-4839-b3e7-bf21b0f46c7f" />

<img width="1657" height="317" alt="Screenshot 2026-12-02 130428" src="https://github.com/user-attachments/assets/31337b75-8157-4a64-9c80-ba91aee8023d" />








## 9. Limitations and assumptions

- Evidence reviewed includes five screenshots supplied for this report and the SQL dump previously supplied as assignment evidence.
- The SQL backup header identifies the database as mediroza_hr, CMS version 1.4.2, and backup timestamp 2019-08-27 02:14:03.
- The directory-index screenshot shows /old/ and a 7 KB file named mediroza_db_backup_2019.sql.
- The report-portal screenshot labels three reports as PDF (encrypted) and provides Download controls. The three report screenshots show opened pathology reports.
- The user-reported M2 activity included password recovery/decryption work. This report does not assert a specific cryptographic weakness or password unless separately evidenced.
- No evidence was supplied for server-side code execution, database write access, privilege escalation, network pivoting, or exploitation of other hosts.
- Because the backup is dated 2019, its records must not be represented as current employee or ownership information.

This is an evidence-based educational report, not a legal determination or a certification of compliance. Severity ratings are qualitative and should be confirmed by the system owner during remediation and retesting.

## 10. Author and approval

**Prepared by:** [Mansi Patel]

**LinkdIn:** https://www.linkedin.com/in/mansi-patel-8a2715346/

**Organisation / course:** NetworkWalks — Week 4 Penetration Testing Internship  

**Authorisation:** Assessment performed under the written assignment authorisation described in the brief.  
**Date:** 2 December 2026

---

