# G12 Community Health Initiative (G12-CHI)

## Project Charter & Scope

**Project:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Project Type:** Internal Nonprofit Automation / AI-Assisted Grant Management  
**Implementation Platform:** n8n  
**Implementation Environment:** Local/Demonstration Environment  
**Document Status:** Project Foundation  
**Version:** 1.0

---

## 1. Project Overview

G12 Community Health Initiative (G12-CHI) is a nonprofit/civil-society organization focused on improving the health and wellbeing of underserved communities in Nigeria through health education, prevention services, community-based support, and referral pathways.

The organization operates programs including community HIV prevention and support, community health education, youth health and wellbeing, maternal and reproductive health education, and digital community health. 
The **Nonprofit Grant-Eligibility Matching & Application Pre-Filler** project will develop an internal AI-assisted automation workflow that helps G12-CHI discover relevant grant opportunities, extract important eligibility requirements, assess their fit against the organization's profile, and prepare reusable sections of grant applications for human review.

The system is intended to reduce repetitive manual work and help the organization's development/grants function identify relevant opportunities more efficiently.

---

## 2. Problem Statement

Grant discovery and application preparation can require significant manual effort.

Relevant grant opportunities may be published across multiple websites and grant-listing sources, often using inconsistent formats and terminology. A staff member may need to:

- Search multiple grant sources.
- Read individual grant announcements.
- Identify eligibility requirements.
- Determine whether the organization meets geographic and program requirements.
- Review funding amounts and deadlines.
- Compare opportunities against the organization's programs and experience.
- Reuse organizational information when preparing applications.
- Track approaching deadlines.

This project addresses this operational problem by creating an automated workflow that can collect, structure, evaluate, and organize grant opportunities for G12-CHI.

---

## 3. Project Goal

To build an internal AI-assisted grant-management workflow that automatically discovers newly published grant opportunities, evaluates their potential eligibility and fit with G12-CHI, and prepares reusable application content for qualified opportunities.

---

## 4. Project Objectives

### Primary Objective

Build and demonstrate a functional n8n-based grant-discovery and eligibility-matching workflow for G12-CHI.

### Specific Objectives

1. Automatically search selected grant-listing databases and foundation websites on a scheduled basis.
2. Extract structured grant information from inconsistent web content.
3. Identify key eligibility criteria such as:
   - Sector/program area
   - Geography
   - Organization type
   - Funding range
   - Application deadline
4. Compare grant requirements against the G12-CHI organizational profile.
5. Calculate an eligibility/fit score using an n8n Code Node.
6. Identify qualifying opportunities for further review.
7. Use an AI Agent with access to G12-CHI's approved historical grant narratives to prepare draft application sections.
8. Compile qualifying opportunities into a weekly shortlist.
9. Flag opportunities with deadlines within 14 days.
10. Deliver the shortlist to the appropriate organizational user for human review.

---

## 5. Project Scope

### 5.1 In Scope

The project will include:

- Scheduled grant opportunity discovery.
- Web scraping of selected grant sources.
- Grant information extraction.
- Eligibility criteria extraction.
- Grant data normalization.
- G12-CHI profile matching.
- Eligibility/fit scoring.
- Qualification filtering.
- AI-assisted drafting of reusable organizational sections.
- Use of historical grant narratives as an AI knowledge source.
- Deadline monitoring.
- 14-day urgency flagging.
- Weekly grant shortlist generation.
- Email/output delivery for human review.
- Local demonstration and testing using n8n.

---

### 5.2 Out of Scope

The initial demonstration will **not** include:

- Automatic submission of grant applications.
- Automatic signing of applications.
- Automatic acceptance of grant terms.
- Autonomous communication with funders.
- Financial transactions.
- Automatic creation of legally binding documents.
- Fully autonomous grant writing without human review.
- Guaranteed determination of legal eligibility.
- Replacement of the organization's development/grants staff.

The system will support decision-making and preparation; final grant decisions and application submissions remain human responsibilities.

---

## 6. Target Users

### Primary User

**Development/Grants Director**

Responsible for reviewing identified opportunities, deciding which opportunities to pursue, and approving AI-generated draft content.

### Secondary Users

- Executive/organizational leadership
- Program staff
- Grant development staff
- Authorized project team members

---

## 7. Proposed High-Level Workflow

The proposed workflow is:

```text
Schedule Trigger
       ↓
Grant Source Discovery
       ↓
Firecrawl Web Scraping
       ↓
AI Grant Information Extraction
       ↓
Structured Grant Data
       ↓
Eligibility & Profile Matching
       ↓
n8n Code-Based Scoring
       ↓
Qualification Filter
       ↓
AI Agent
       ↓
G12-CHI Grant Narrative Knowledge Base
(Vector Store)
       ↓
Draft Application Sections
       ↓
Deadline / Urgency Check
       ↓
Weekly Shortlist
       ↓
Development Director Review
```

---

## 8. Core System Capabilities

The completed demonstration should provide the following capabilities.

### 8.1 Grant Discovery

The workflow should periodically retrieve newly published grant opportunities from selected sources.

### 8.2 Grant Extraction

The system should identify and structure relevant information from grant listings, including:

- Grant title
- Funder
- Description
- Eligibility requirements
- Geographic restrictions
- Program/sector requirements
- Funding amount/range
- Deadline
- Application information
- Source URL

### 8.3 Eligibility Matching

The system should compare extracted grant requirements with G12-CHI's organizational characteristics.

Relevant organizational information includes G12-CHI's mission, geographic focus, beneficiaries, programs, and previous funding experience. 
### 8.4 Grant Scoring

An n8n Code Node will calculate a structured eligibility/fit score based on defined matching criteria.

The exact scoring methodology will be documented separately in the **Grant Eligibility & Scoring Specification**.

### 8.5 Application Pre-Filling

For opportunities that meet the defined qualification threshold, an AI Agent will retrieve relevant organizational information from the approved grant narrative knowledge base and prepare draft responses for reusable application sections.

### 8.6 Deadline Prioritization

The workflow will identify opportunities approaching their deadlines.

Opportunities with **14 days or less remaining** will receive an urgency flag.

### 8.7 Weekly Shortlist

The workflow will compile qualifying opportunities into a weekly shortlist containing relevant grant information, match results, urgency status, and draft-status information.

---

## 9. Human-in-the-Loop Principle

The system will operate as an **AI-assisted internal tool**, not an autonomous grant-submission system.

Human review will remain necessary for:

- Confirming grant eligibility.
- Assessing strategic relevance.
- Approving whether G12-CHI should apply.
- Reviewing AI-generated application content.
- Editing or correcting drafts.
- Approving final application responses.
- Submitting applications.

AI-generated information should therefore be treated as a draft or recommendation until reviewed by an authorized G12-CHI representative.

---

## 10. Project Deliverables

The project is expected to produce:

1. A documented G12-CHI organizational profile.
2. A documented project charter and scope.
3. A product requirements document.
4. A current-state and process analysis.
5. A grant eligibility and scoring specification.
6. A technical architecture and workflow specification.
7. A data and AI specification.
8. A functional n8n workflow demonstrating the proposed automation.
9. A testing and validation record.
10. A local demonstration of the completed workflow.

---

## 11. Technology Approach

The primary automation/orchestration platform will be **n8n**.

The proposed architecture will use:

- **n8n Schedule Trigger** — scheduled execution.
- **Firecrawl** — grant webpage discovery/scraping.
- **AI extraction capability** — conversion of unstructured grant information into structured fields.
- **n8n Code Node** — eligibility and scoring logic.
- **AI Agent** — application-content drafting.
- **Vector Store** — retrieval of approved G12-CHI historical grant narratives.
- **Loop processing** — compilation and processing of multiple opportunities.
- **Email/output mechanism** — weekly shortlist delivery.

The initial implementation will prioritize a **local/demo environment** and minimize unnecessary infrastructure and operating costs.

---

## 12. Data Sources

The system will use three primary categories of information:

### A. External Grant Data

Information retrieved from selected grant databases and foundation websites.

### B. G12-CHI Organizational Data

Information from the approved organizational profile, including:

- Mission
- Vision
- Programs
- Geographic focus
- Target beneficiaries
- Funding history
- Organizational experience
- Relevant financial information

### C. Historical Grant Narratives

Previously prepared and approved organizational narratives that can be used by the AI Agent as reference material when preparing draft application sections.

---

## 13. Key Assumptions

The project assumes that:

1. Grant websites provide publicly accessible information that can be retrieved by the selected scraping method.
2. Extracted grant information may vary in quality and completeness.
3. AI extraction may require validation.
4. Grant eligibility cannot always be determined solely from automated criteria.
5. G12-CHI organizational information provided to the system is accurate and approved for use.
6. Historical grant narratives used by the AI Agent are approved organizational materials.
7. Human review remains part of the grant-selection and application process.
8. The demonstration environment may use sample or fictional grant data where live sources cannot reliably support testing.

---

## 14. Key Constraints

### Technical

- The primary workflow must be implemented using n8n.
- The project is initially designed as a local/demo implementation.
- External API or service costs should be minimized.
- Web sources may have inconsistent structures.
- Some websites may restrict automated access.

### Operational

- Automated matching does not constitute final eligibility determination.
- Grant deadlines and requirements may change.
- Human review is required before application submission.

### Data

- Only approved organizational information should be used for application drafting.
- Sensitive or confidential information should not be unnecessarily exposed to external AI services.

---

## 15. Success Criteria

The demonstration will be considered successful if it can:

- Discover grant opportunities from selected sources.
- Extract relevant grant information into structured fields.
- Compare opportunities against the G12-CHI profile.
- Produce a consistent eligibility/fit score.
- Filter opportunities based on defined qualification criteria.
- Identify deadlines approaching within 14 days.
- Retrieve relevant G12-CHI information from the grant narrative knowledge base.
- Generate draft organizational sections for qualifying opportunities.
- Compile a weekly shortlist.
- Deliver the shortlist for human review.
- Run successfully in the intended local/demo environment.

---

## 16. Project Boundaries

The project is intended to demonstrate how **AI and automation can improve the internal operations of a nonprofit organization**.

The project is **not** intended to establish G12-CHI as an AI or automation service provider.

AI and automation are implementation tools used by G12-CHI to improve its own grant-management workflow, reduce repetitive administrative work, and support its nonprofit mission.

---

## 17. Project Outcome

At completion, G12-CHI should have a demonstrable internal workflow capable of turning:

**Scattered grant opportunities**

into:

**Structured → matched → scored → prioritized → draft-supported grant opportunities**

while keeping the final decision-making and application approval process under human control.

---

## 18. Document Control

| Field | Value |
|---|---|
| Organization | G12 Community Health Initiative (G12-CHI) |
| Project | Nonprofit Grant-Eligibility Matching & Application Pre-Filler |
| Document | Project Charter & Scope |
| Version | 1.0 |
| Status | Draft / Project Foundation |
| Implementation | n8n-based local demonstration |
| Related Document | G12-CHI Organization Profile |
| Next Document | Product Requirements Document (PRD) |

---

**End of Document**