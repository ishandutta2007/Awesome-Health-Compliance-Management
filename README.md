# Awesome-Health-Compliance-Management

# Top Health Compliance Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Employer Health Mandate Compliance (ACA 1094-C/1095-C), Affordability Safe-Harbor Rules, Workforce Hours & Eligibility Tracking, X12 EDI 834 Carrier Feeds, HIPAA PHI Protection & Regulatory Tax Reporting*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Health Compliance Management**. These systems help employers, Third-Party Administrators (TPAs), and HR/benefits teams manage statutory healthcare coverage obligations—automating variable-hour employee look-back measurements, health plan affordability calculations, annual IRS 1094-C / 1095-C electronic AIR filings, ANSI X12 834 carrier enrollment feeds, HIPAA PHI redaction/encryption, and penalty notice defense.

**Examples** include ADP SmartCompliance for Health Compliance, Trusaic, Tango Health (Benefitfocus), SyncStream, Equifax Workforce Solutions (ACA Management), Benefitfocus, Greenshades, BoomTax, Sovos, and Integrity Data (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for rules-as-code statutory eligibility & affordability calculation engines (`OpenFisca`, `PolicyEngine`, `PayrollEngine`, `GoRules ZEN`), open-source health insurance & benefits management (`openIMIS`, `Frappe HR`, `Odoo Community HR`), X12 EDI 834/835 & HL7 FHIR interoperability (`HAPI FHIR`, `Medplum`, `Mirth Connect`, `X12 EDI Parsers`), HIPAA GRC & PHI de-identification (`CISO Assistant`, `Presidio`, `Paperless-ngx`), and compliance analytics (`Apache Superset`, `Metabase`) — ideal for HR-tech builders, benefits compliance engineers, TPA architects, and open-source contributors.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[ADP SmartCompliance for Health Compliance](https://adp.com)**  
  Enterprise health compliance and ACA management suite automating employee eligibility tracking, affordability calculations, annual IRS 1094-C/1095-C filings, and penalty notice defense.

- **[Trusaic (ACA Complete)](https://trusaic.com)**  
  Full-service ACA compliance and workforce analytics platform providing monthly eligibility monitoring, IRS electronic filing, penalty risk assessments, and state individual-mandate reporting.

- **[Tango Health (Benefitfocus)](https://benefitfocus.com)**  
  Cloud ACA compliance and benefits decision-support solution automating variable-hour look-back measurements, affordability safe harbors, and 1095-C form distribution.

- **[SyncStream](https://syncstream.com)**  
  Compliance reporting platform offering full-service ACA tracking, EEO-1 reporting, state health mandate filings, and real-time affordability dashboards.

- **[Equifax Workforce Solutions (ACA Management)](https://equifax.com)**  
  Enterprise compliance platform leveraging verified payroll and HR data to manage employee full-time eligibility, COBRA notices, and IRS 1094/1095 filings.

- **[Benefitfocus (Voya Financial)](https://benefitfocus.com)**  
  Enterprise benefits administration and ACA compliance platform connecting carrier EDI 834 feeds, employee enrollment portals, and statutory health reporting.

- **[Greenshades](https://greenshades.com)**  
  Payroll, tax, and compliance reporting software automating W-2, 1099, and ACA 1094-C/1095-C e-filing, employee self-service tax portals, and multi-state payroll compliance.

- **[BoomTax](https://boomtax.com)**  
  Cloud tax and compliance filing platform streamlining bulk imports, data validation, and IRS e-filing for ACA Forms 1094-B/C and 1095-B/C alongside 1099s and W-2s.

- **[Sovos (ACA & Tax Information Reporting)](https://sovos.com)**  
  Global tax and regulatory compliance software automating federal and state ACA reporting, electronic recipient delivery, and IRS AIR schema validation.

- **[Integrity Data](https://integrity-data.com)**  
  Dedicated ACA compliance and payroll-integrated reporting solution tracking employee hours, offer-of-coverage codes, safe-harbor affordability, and IRS e-filing.

## Open-Source GitHub Projects

- **[openIMIS (`openimis`)](https://github.com)**  
  AGPL-3.0 open-source Health Financing and Insurance Management Information System managing beneficiary enrollment, health plan coverage periods, contribution tracking, and claims adjudication.

- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com)**  
  AGPL-3.0 rules-as-code legislative calculation engine enabling benefits engineers to model health coverage eligibility, household FPL affordability thresholds, and statutory subsidies as testable Python packages.

- **[PolicyEngine (`PolicyEngine/policyengine-us`)](https://github.com)**  
  AGPL-3.0 open-source microsimulation engine modeling ACA premium tax credits, Medicaid/CHIP eligibility, federal/state taxes, and healthcare subsidies via Python and REST APIs.

- **[PayrollEngine (`Payroll-Engine/PayrollEngine`)](https://github.com)**  
  MIT-licensed API-first framework for regulation-driven payroll and benefits compliance—evaluating full-time work-hour look-back periods, W-2/Rate-of-Pay affordability safe harbors, and statutory rules.

- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  MIT-licensed high-performance Rust/Node/Python decision-table engine used to evaluate monthly employee eligibility statuses, offer-of-coverage codes (1A–1U), and safe-harbor codes (2A–2I) in real time.

- **[Frappe HR (`frappe/hrms`)](https://github.com)**  
  GPL-3.0 100% open-source HR and payroll suite tracking employee working hours, leave of absence periods, health benefit allocations, and pre-tax payroll deductions with immutable audit logs.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  
  AGPL-3.0 one-stop open-source GRC and compliance platform featuring pre-built HIPAA Security/Privacy Rule, HITRUST, SOC 2, and GDPR control frameworks, risk registers, and audit checklists.

- **[Presidio (`microsoft/presidio`)](https://github.com)**  
  MIT-licensed context-aware PII and Protected Health Information (PHI) detection and anonymization engine safeguarding SSNs, medical IDs, and health benefit records across logs and reporting pipelines.

- **[X12 EDI 834 & 835 Parsers (`topics/edi-834`)](https://github.com)**  
  Open-source Python, Node.js, and Go libraries generating and validating ANSI X12 834 Benefit Enrollment and Maintenance files exchanged with health insurance carriers.

- **[HAPI FHIR (`hapifhir/hapi-fhir`) & Medplum (`medplum/medplum`)](https://github.com)**  
  Apache-2.0 open-source HL7 FHIR R4 servers and clinical data platforms enabling benefits and health compliance systems to exchange standardized Coverage, ExplanationOfBenefit, and Patient resources.

- **[Mirth Connect / NextGen Connect (`nextgenhealthcare/connect`)](https://github.com)**  
  MPL-1.1 / open-source healthcare integration engine routing, transforming, and auditing X12 EDI 834/835, HL7, and CSV carrier eligibility feeds across HRIS and health plans.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  GPL-3.0 open-source Document Management System with Tesseract OCR archiving signed health plan waiver forms, COBRA notices, annual 1095-C statements, and IRS audit packets.

- **[DocuSeal (`docusealco/docuseal`) & Docassemble (`jhpyle/docassemble`)](https://github.com)**  
  AGPL-3.0 / MIT open-source form, document assembly, and e-signature tools automating employee health coverage waivers, Summary of Benefits and Coverage (SBC) notices, and COBRA elections.

- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  
  Apache-2.0 / AGPL-3.0 self-service BI platforms used to build real-time health compliance dashboards tracking variable-hour employee thresholds, affordability ratios, and missing SSN/TIN alerts.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  
  Apache-2.0 data-quality validation framework auditing payroll and benefits extracts for missing dependent SSNs, invalid ZIP codes, or broken coverage dates prior to IRS/carrier submissions.

- **[Kimai (`kimai/kimai`)](https://github.com)**  
  AGPL-3.0 web-based time-tracking and hours-of-service ledger providing accurate monthly employee work-hour totals required for variable-hour health eligibility determinations.

- **[Odoo Community HR & Benefits (`odoo/odoo`)](https://github.com)**  
  LGPL-3.0 modular open-source ERP and HCM platform managing employee contracts, working-time schedules, health benefit plans, and payroll deductions.

### Additional Strong Open-Source Options

- **[Eramba (`eramba/eramba`)](https://github.com)** for an open-source Governance, Risk, and Compliance (GRC) suite managing HIPAA policy reviews, Business Associate Agreements (BAAs), and compliance audits.
- **[USWDS / IRS XML Schema Validators (`topics/xml-schema-validation`)](https://github.com)** for validating generated IRS AIR XML transmissions and carrier EDI batches against official XSD schemas before submission.
