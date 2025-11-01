# Evidence Portal for the Croatian Cybersecurity Act and Regulation (web app)

**Overview**

The Croatian Cybersecurity Act (Zakon o kibernetičkoj sigurnosti) and its Regulation (Uredba o kibernetičkoj sigurnosti) define obligations for operators of essential services and key entities, in line with the EU NIS2 Directive. Organizations must implement governance, risk management, incident response, and reporting measures, and **demonstrate compliance with audits and inspections**.

In this project, students will build a lightweight web application that maps the obligations of the law and regulation into a structured catalog. The system will allow organizations to attach evidence (documents, screenshots, links, notes) for each requirement, track coverage and freshness, and export auditor-ready packages.

# Objectives

- Digitize requirements of the Croatian Cybersecurity Act and Regulation.
- Provide structured categories (e.g., Governance, Risk Management, Incident Reporting, Business Continuity, Supply Chain Security, Awareness & Training).
- Enable organizations to attach different evidence types (policies, logs, screenshots, links, attestation notes).
- Provide guidance on what kind of evidence is typically acceptable for each obligation.
- Track coverage and evidence freshness.
- Generate export packages for inspections and audits.

# Team Roles (4 students)

- **Framework Engineer** - extracts and structures legal/regulatory obligations into catalog form.
- **Backend Developer** - implements evidence data model, APIs, and export function.
- **Frontend Developer** - builds catalog interface, upload forms, dashboard with freshness indicators.
- **Governance Specialist** - drafts the evidence suggestion library with practical tips for each obligation.

# Practical Tasks

- **Requirement Catalog**

- Break down law/regulation into **categories & obligations**, e.g.:
  - **Governance & Management** - management accountability, security policy, responsibilities.
  - **Risk Management** - risk assessment, supply chain risks, mitigation
  - measures.
  - **Technical & Organizational Measures** - access control, monitoring, encryption, patching.
  - **Incident Handling** - detection, reporting (within 24h/72h), response plan.
  - **Business Continuity** - backup, disaster recovery, resilience testing.
  - **Awareness & Training** - regular staff education, awareness campaigns.
  - **Vendor Oversight** - supplier risk assessments, contractual clauses.

- **Evidence Collection**

• For each obligation, allow:

- **Document upload** (policy, plan, audit logs, reports).
- **Screenshot/photo** (system settings, CCTV, dashboards).
- **Configuration snippets** (firewall rules, log retention).
- **Link** (ticketing system, monitoring dashboards).
- **Attestation note** (responsible person, description of implementation, review dates).

- **Evidence Suggestions (examples):**

- **Incident Reporting** → incident response plan, notification template, screenshots from SIEM, incident log extract.
- **Management Accountability** → meeting minutes, RACI matrix, signed responsibility acceptance.
- **Risk Management** → risk assessment document, risk treatment plan, supplier evaluation report.
- **Business Continuity** → backup policy, DR test report, recovery time logs.
- **Awareness & Training** → training completion export, awareness posters/screenshots, phishing simulation results.
- **Supply Chain Security** → vendor questionnaire, security clauses in contracts, supplier audit report.

- **Coverage & Freshness**

- Define cadences for review:
  - Risk assessments: 12-24 months.
  - Awareness training: 12 months.
  - Incident response testing: annually.
  - Business continuity tests: annually.
- Dashboard indicators: Green (valid), Amber (near expiry), Red (expired/missing).

- Audit Package Export

- Allow selection of obligations → generate ZIP containing:
  - Evidence files.
  - manifest.json with metadata (obligation ID, evidence type, date,owner).
  - index.html with overview per obligation.

# Deliverables

- **Web app** with:
  - Catalog of obligations from Croatian cybersecurity law and regulation.
  - Evidence upload/management.
  - Suggestions per obligation.
  - Dashboard with coverage & freshness indicators.
  - Export function for audit packages.
- **Documentation**: setup guide, schema description, and demo dataset.
- **Demo workspace** prefilled with example obligations and fake evidence (for at least 10 obligations).
- **Final report & presentation** with functionality demo and reflection on regulatory alignment.

# Extensions (Optional, Bonus)

- Add **mapping view** to show overlap with ISO 27001 or NIS2 Annex obligations.
- Support **Statement of Applicability (SOA)-like view** where obligations can be marked as "not applicable" with justification.
- Add **workflow** (approval, comments, reminders for expiring evidence).
- Multi-language support (Croatian for local staff, English for international auditors).