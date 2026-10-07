# G12 Community Health Initiative (G12-CHI)

# Current-State & Process Analysis

**Project:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Document:** Current-State & Process Analysis  
**Version:** 1.0  
**Status:** Approved Working Draft  
**Related Documents:** Organization Profile; Project Charter & Scope; Product Requirements Document

---

## 1. Purpose

This document describes the current manual grant-discovery and application-preparation process that the proposed G12-CHI automation will improve.

It establishes:

- Current process stages.
- Process owners.
- Inputs and outputs.
- Human decisions.
- Manual activities.
- Pain points.
- Automation opportunities.
- Control points.
- Future-state requirements.

The purpose is to ensure that the technical solution automates a clearly defined organizational process rather than creating automation without a corresponding business need.

---

# 2. Process Owner

### Primary Process Owner

**G12-CHI Development / Grants Director**

The Development/Grants Director is responsible for overseeing the grant opportunity identification, assessment, prioritization, and application process.

### Supporting Roles

| Role | Responsibility |
|---|---|
| Development/Grants Director | Owns grant process and final opportunity decisions |
| Program Staff | Provide program-specific information and validate program fit |
| Executive Leadership | Provides strategic approval where required |
| Content Owner | Maintains approved organizational narratives |
| Technical Owner | Maintains automation workflow |
| Human Reviewer | Reviews automated matching and AI-generated drafts |

The automation system itself has **no decision-making ownership**.

---

# 3. Current-State Process Overview

The current grant process can be represented as:

```text
Grant Source Identification
        ↓
Manual Grant Searching
        ↓
Potential Grant Found
        ↓
Grant Announcement Reviewed
        ↓
Eligibility Requirements Identified
        ↓
G12-CHI Profile Compared
        ↓
Potential Fit Assessed
        ↓
Funding & Deadline Reviewed
        ↓
Opportunity Prioritized
        ↓
Organizational Information Retrieved
        ↓
Application Narrative Prepared
        ↓
Human Review
        ↓
Application Submitted
```

The process contains multiple repetitive information-processing activities that are candidates for automation.

---

# 4. Process Stage 1 — Grant Source Discovery

## Objective

Identify grant opportunities potentially relevant to G12-CHI.

### Current Activities

The responsible staff member:

1. Identifies relevant grant databases and foundation websites.
2. Visits configured sources.
3. Searches for new funding opportunities.
4. Reviews available listings.
5. Identifies potentially relevant grants.
6. Records or bookmarks opportunities for further review.

### Input

- Grant websites.
- Grant databases.
- Foundation funding pages.
- Search results.

### Output

A list of potentially relevant grant opportunities.

### Owner

Development/Grants function.

### Current Problem

The process depends on repeated manual checking of multiple sources.

### Automation Opportunity

Scheduled n8n workflow can periodically initiate source collection.

---

# 5. Process Stage 2 — Grant Content Review

## Objective

Understand the purpose and requirements of each potential grant.

### Current Activities

The reviewer reads the grant announcement and identifies:

- Grant purpose.
- Funder.
- Program area.
- Eligible applicants.
- Geographic restrictions.
- Target beneficiaries.
- Funding amount.
- Deadline.
- Application requirements.

### Input

Grant announcement/page.

### Output

Information needed for eligibility assessment.

### Owner

Development/Grants function.

### Current Problem

Important information may be distributed throughout a page or presented using inconsistent terminology.

### Automation Opportunity

AI-assisted extraction can convert relevant information into standardized fields.

---

# 6. Process Stage 3 — Eligibility Assessment

## Objective

Determine whether G12-CHI appears to satisfy the opportunity's stated eligibility requirements.

### Comparison Inputs

The reviewer compares the grant against:

- G12-CHI mission.
- G12-CHI programs.
- Geographic focus.
- Organization type.
- Target beneficiaries.
- Relevant organizational experience.
- Funding profile.

G12-CHI's approved profile identifies its geographic focus as Nigeria, beginning with FCT and selected North-Central communities.

Its target beneficiaries include underserved communities, adolescents and young adults, women and girls, people affected by or at risk of HIV, low-income households, and community health volunteers/local leaders.

### Input

- Structured grant requirements.
- Approved G12-CHI profile.

### Output

Preliminary eligibility assessment.

### Owner

Development/Grants Director.

### Control

The automated system may perform preliminary matching, but the human reviewer remains responsible for final eligibility confirmation.

---

# 7. Process Stage 4 — Grant Fit Assessment

## Objective

Determine how closely the opportunity aligns with G12-CHI.

### Current Assessment Factors

- Mission/sector.
- Geography.
- Organization type.
- Beneficiary alignment.
- Program alignment.
- Funding compatibility.
- Relevant experience.

### Current Problem

Without a standardized scoring model, assessment can depend heavily on individual reviewer judgment.

### Future Automation

The proposed system will calculate a deterministic **0–100 Grant Fit Score**.

The scoring methodology will be formally documented in the **Grant Eligibility & Scoring Specification**.

---

# 8. Process Stage 5 — Deadline Assessment

## Objective

Determine how much time is available to prepare an application.

### Current Activities

The reviewer:

1. Identifies the deadline.
2. Calculates remaining time.
3. Determines whether the opportunity requires urgent attention.
4. Tracks the deadline manually.

### Current Problem

Multiple opportunities with different deadlines create an ongoing monitoring burden.

### Future Automation

The system will calculate:

```text
Days Remaining = Grant Deadline − Current Date
```

and classify the opportunity:

| Days Remaining | Status |
|---:|---|
| 0 or negative | Expired |
| 1–7 | Critical |
| 8–14 | Urgent |
| 15–30 | Upcoming |
| 31+ | Normal |
| Unknown | Deadline Unknown |

The system shall not invent a deadline when the source does not provide one.

---

# 9. Process Stage 6 — Opportunity Prioritization

## Objective

Determine which opportunities should receive further attention.

### Current Factors

The reviewer considers:

- Eligibility.
- Fit.
- Funding.
- Program relevance.
- Deadline.
- Organizational capacity.
- Strategic importance.

### Human Decision

The Development/Grants Director decides whether an opportunity should be pursued.

### Future Automation

The system will provide decision-support information:

- Fit score.
- Qualification classification.
- Score breakdown.
- Deadline.
- Urgency status.
- Source link.
- Extracted eligibility information.

The system will **not make the final pursue/do-not-pursue decision**.

---

# 10. Process Stage 7 — Organizational Information Retrieval

## Objective

Gather approved G12-CHI information needed for application preparation.

### Information Commonly Required

- Organization history.
- Mission.
- Vision.
- Program descriptions.
- Previous project experience.
- Impact information.
- Funding history.

The approved G12-CHI profile already contains organizational history, mission, programs, and previous project/funding information.

### Current Problem

Staff may repeatedly locate and adapt information already used in previous applications.

### Future Automation

A controlled knowledge base and vector-store retrieval system will provide relevant approved information to the AI Agent.

---

# 11. Process Stage 8 — Application Draft Preparation

## Objective

Prepare reusable sections of the grant application.

### Initial Draft Sections

- Organization history.
- Mission statement.

### Current Process

Staff manually retrieve, copy, adapt, and rewrite organizational information.

### Future Process

```text
Qualified Opportunity
        ↓
Retrieve Relevant Approved Content
        ↓
AI Agent
        ↓
Draft Application Section
        ↓
Human Review
        ↓
Edit / Approve
```

The AI must not invent organizational facts.

---

# 12. Process Stage 9 — Final Human Review

The human reviewer verifies:

- Grant eligibility.
- Grant requirements.
- Organizational fit.
- Funding requirements.
- Deadline.
- AI-generated content.
- Accuracy of organizational information.
- Strategic suitability.

### Decision

The reviewer determines whether to:

**Pursue**

or

**Do Not Pursue**

The final application remains a human-controlled process.

---

# 13. Current-State Pain Points

| Process Area | Pain Point | Impact |
|---|---|---|
| Discovery | Multiple sources checked manually | High time requirement |
| Extraction | Grant information is inconsistent | Difficult comparison |
| Eligibility | Manual organization-to-grant comparison | Repetitive effort |
| Scoring | No standardized assessment without a defined model | Inconsistent prioritization |
| Deadline tracking | Multiple deadlines monitored manually | Risk of missed deadlines |
| Narrative retrieval | Repeated search for existing content | Repetitive work |
| Drafting | Boilerplate content repeatedly adapted | Administrative burden |
| Shortlisting | Opportunities manually compiled | Additional effort |
| Review | Information may be spread across multiple documents | Slower decision-making |

---

# 14. Root Causes

The main causes of the operational burden are:

### 14.1 Distributed Information

Grant opportunities exist across multiple external sources.

### 14.2 Unstructured Grant Content

Grant pages may use different structures and terminology.

### 14.3 Repeated Comparison

The same G12-CHI organizational characteristics are repeatedly compared against new grants.

### 14.4 Repetitive Content Retrieval

Approved organizational information must be repeatedly located.

### 14.5 Manual Deadline Monitoring

Each opportunity creates another deadline to monitor.

### 14.6 Lack of a Consistent First-Level Scoring Mechanism

Without deterministic scoring, opportunities may be assessed differently.

---

# 15. Automation Candidate Matrix

| Activity | Automation Level | Reason |
|---|---|---|
| Scheduled source checking | High | Repetitive and rule-based |
| Web content collection | High | Repetitive |
| Grant information extraction | High | Structured AI task |
| Data normalization | High | Rule-based |
| Preliminary eligibility matching | High | Defined criteria |
| Fit scoring | High | Deterministic rules |
| Deadline calculation | High | Deterministic |
| Urgency flagging | High | Deterministic |
| Knowledge retrieval | High | Search/retrieval task |
| Draft generation | Medium | AI-assisted but requires review |
| Strategic grant decision | Human | Requires organizational judgment |
| Final eligibility confirmation | Human | Requires source verification |
| Final application approval | Human | Organizational responsibility |
| Application submission | Human | External commitment |

---

# 16. Future-State Process

The proposed future-state process is:

```text
                 SCHEDULE TRIGGER
                       ↓
              GRANT SOURCE COLLECTION
                       ↓
                 FIRECRAWL SCRAPE
                       ↓
               AI DATA EXTRACTION
                       ↓
                DATA NORMALIZATION
                       ↓
             HARD ELIGIBILITY CHECK
                       ↓
              G12-CHI PROFILE MATCH
                       ↓
              DETERMINISTIC SCORING
                       ↓
             QUALIFICATION DECISION
                       ↓
              DEADLINE CALCULATION
                       ↓
               URGENCY CLASSIFICATION
                       ↓
          ┌────────────┴────────────┐
          ↓                         ↓
     Qualified                 Review / Low Fit
          ↓
     AI KNOWLEDGE RETRIEVAL
          ↓
       AI DRAFTING
          ↓
     WEEKLY SHORTLIST
          ↓
     HUMAN REVIEW
          ↓
   PURSUE / DO NOT PURSUE
```

---

# 17. Process Rules

## Rule 1 — Source Authority

The original funder/grant source is the authoritative source for grant requirements.

## Rule 2 — Organization Authority

The approved G12-CHI organizational profile and approved internal documents are authoritative for organizational facts.

## Rule 3 — Hard Disqualifier

An explicit eligibility exclusion overrides the numerical fit score.

## Rule 4 — Unknown Information

Unknown information must remain unknown and must not be automatically treated as a positive match.

## Rule 5 — Score Thresholds

| Score | Classification |
|---:|---|
| 80–100 | Qualified |
| 65–79 | Potential Match — Human Review |
| 50–64 | Low Fit |
| 0–49 | Not Qualified |

## Rule 6 — Urgency

A deadline of 14 days or less receives an urgency flag.

## Rule 7 — AI Drafts

AI-generated application content is always a draft until approved by a human.

## Rule 8 — Final Eligibility

Automated matching is preliminary. Final eligibility must be confirmed against the funder's official requirements.

## Rule 9 — Final Submission

The system cannot submit a grant application autonomously.

---

# 18. Process Inputs

### External Inputs

- Grant listings.
- Grant descriptions.
- Eligibility requirements.
- Funding information.
- Application deadlines.
- Application instructions.

### Internal Inputs

- G12-CHI Organization Profile.
- Approved program information.
- Approved historical grant narratives.
- Approved organizational history.
- Mission and vision.
- Relevant funding/project experience.

---

# 19. Process Outputs

The future workflow should produce:

1. Structured grant records.
2. Eligibility findings.
3. Fit scores.
4. Qualification classifications.
5. Deadline calculations.
6. Urgency flags.
7. AI-generated draft sections.
8. Weekly grant shortlist.
9. Human-review status.

---

# 20. Exception Handling

The process must define what happens when information or automation fails.

| Exception | Required Action |
|---|---|
| Grant source unavailable | Log failure and continue with available sources |
| Page cannot be scraped | Record source failure |
| Required field missing | Mark field as Unknown |
| Deadline ambiguous | Flag for human verification |
| AI extraction fails | Retry or route for review |
| Invalid structured output | Reject and reprocess |
| Duplicate grant | Flag/deduplicate |
| No G12-CHI match evidence | Route to Human Review |
| Knowledge-base retrieval fails | Do not generate unsupported draft |
| AI draft fails | Mark Draft Unavailable |
| Conflicting grant information | Prefer official funder source and flag conflict |

---

# 21. Process Controls

The system should maintain the following controls:

### Control 1 — Source Traceability

Every grant record should retain its source URL.

### Control 2 — Scoring Transparency

Every score should include a criterion-level breakdown.

### Control 3 — Eligibility Traceability

Potential disqualifiers and unknown requirements should be recorded.

### Control 4 — Content Traceability

AI-generated organizational drafts should be based on approved source documents.

### Control 5 — Human Approval

Final grant decisions and application submissions require human approval.

---

# 22. Roles and Responsibilities — RACI

| Activity | Development/Grants Director | Program Staff | Content Owner | Technical Owner | AI Workflow |
|---|---|---|---|---|---|
| Grant source selection | A | C | I | R | I |
| Grant discovery | A | I | I | R | R |
| Grant extraction | I | I | I | A/R | R |
| Eligibility review | A/R | C | I | C | R |
| Fit scoring | A | C | I | R | R |
| Program-fit validation | A | R | I | C | I |
| Narrative maintenance | C | C | A/R | I | I |
| AI drafting | A | C | C | R | R |
| Draft review | A/R | C | C | I | I |
| Final pursue/do-not-pursue | A/R | C | I | I | I |
| Application submission | A/R | C | C | I | I |
| Workflow maintenance | I | I | I | A/R | R |

**RACI:**

- **R = Responsible**
- **A = Accountable**
- **C = Consulted**
- **I = Informed**

---

# 23. Key Performance Indicators

The future-state process should track:

### Discovery KPI

**Opportunities discovered per run**

### Processing KPI

**Percentage of discovered grants successfully structured**

### Matching KPI

**Percentage of processed grants receiving a fit classification**

### Qualification KPI

**Number of opportunities classified as Qualified**

### Urgency KPI

**Number of opportunities with deadlines within 14 days**

### Drafting KPI

**Number of qualified opportunities receiving AI drafts**

### Review KPI

**Percentage of AI drafts reviewed by an authorized user**

### Efficiency KPI

**Estimated manual processing time saved**

For the demonstration, baseline manual time and automated processing time may be recorded for a sample of opportunities.

---

# 24. Future-State Success Definition

The process will be considered successfully improved when the system can demonstrate that it:

- Finds configured grant opportunities automatically.
- Extracts relevant grant information.
- Matches opportunities against G12-CHI.
- Applies consistent scoring.
- Identifies explicit eligibility failures.
- Handles unknown information safely.
- Flags approaching deadlines.
- Retrieves approved organizational information.
- Produces draft application sections.
- Produces a usable weekly shortlist.
- Preserves human control over final decisions.

---

# 25. Process Boundaries

The process begins when the scheduled workflow searches configured grant sources.

The automated process ends when the weekly shortlist and draft-support materials are delivered for human review.

The following remain outside autonomous automation:

- Final eligibility confirmation.
- Strategic grant selection.
- Final application editing.
- Grant submission.
- Funder communication.

---

# 26. Relationship to Technical Design

This process analysis provides the business-process foundation for the technical workflow.

The next technical documentation will translate these process stages into specific n8n components:

```text
Process Requirement
        ↓
n8n Workflow Component
        ↓
Node Configuration
        ↓
Input
        ↓
Processing
        ↓
Output
        ↓
Validation
```

The technical architecture should therefore be derived from this process rather than designed independently of it.

---

# 27. Architectural Evolution: Observations from Web Scraping & The Decision for an Advanced Pipeline

During live development and real-world testing of automated web scraping against donor portals and African aggregators, the project team identified critical operational failure modes that required evolving from a naive scraping approach to the advanced, production-grade architecture delivered in `G12_CHI_Multi_Grant_Workflow.json`:

1. **The PDF Guidelines Blindspot (e.g., Gavi, Global Fund):**
   - *Observation:* Multilateral grantmakers rarely publish binding eligibility requirements, state allocations, or financial limits on their announcement HTML landing pages; instead, they embed them inside attached 20+ page RFP guideline PDFs.
   - *Impact on Manual/Naive Process:* A standard scraper only ingests the superficial teaser, missing critical geographic limitations (e.g. Bayelsa, Sokoto, Zamfara) and exact budget caps ($262,000).
   - *Optimization Decision:* Engineered an autonomous two-stage scraping branch (`IF: Has Guidance PDF?` → `Firecrawl Scrape PDF Guidance` → `Merge PDF Deep Content`) that deep-parses RFP PDFs and enriches the opportunity before scoring.

2. **Aggregator SEO Relics & Stale Historical Grants (FundsforNGOs, Opportunity Desk):**
   - *Observation:* Aggregators keep closed calls from past years (2016, 2020, 2023) live for web traffic and search engine optimization.
   - *Impact on Manual/Naive Process:* Expired calls matching thematic health keywords leaked into weekly shortlists, causing wasted reviewer effort.
   - *Optimization Decision:* Implemented dual-layer temporal gatekeeping using regex year detection (`/\b(201\d|202[0-3])\b/`) and calendar date mathematics to hard-disqualify archival records.

3. **Multi-Grant Density on Single Aggregator URLs:**
   - *Observation:* Category feeds (e.g., `/category/health/`, `/tag/nigeria/`) group 5 to 20 distinct opportunities on a single webpage.
   - *Impact on Manual/Naive Process:* Naive 1-to-1 scrapers capture only the first listing or merge disparate grants into an unusable text block.
   - *Optimization Decision:* Structured the LangChain extractor to return an array of distinct grant objects (`grants[]`), followed by item unrolling so each opportunity is evaluated, scored, and pre-filled independently.

4. **Login-Walled GMS Portals & Dead Links (Grantelope, Submittable):**
   - *Observation:* Direct links often route to dead-end `/login` pages that lack applicant registration links or support guidance.
   - *Optimization Decision:* Integrated a GMS normalizer that identifies Grantelope, Submittable, and Fluxx portals, rewrites login URLs to open registration endpoints (`/registration`), and captures funder support emails (`gavi-cso@manniondaniels.com`).

---

# 28. Summary

The existing grant process contains substantial repetitive work in grant discovery, information extraction, eligibility comparison, scoring, deadline monitoring, information retrieval, and initial application drafting.

The proposed G12-CHI system automates these repetitive activities while preserving human responsibility for final decisions.

The intended transformation is:

**Manual Search → Manual Review → Manual Comparison → Manual Tracking → Manual Drafting**

to:

**Automated Multi-Source Discovery → PDF Deep Scraping → Rule-Based CAMA Matching → Automated Prioritization → AI-Assisted Drafting → Human Approval**

---

# 29. Document Control

| Field | Value |
|---|---|
| Organization | G12 Community Health Initiative (G12-CHI) |
| Project | Grant-Eligibility Matching & Application Pre-Filler |
| Document | Current-State & Process Analysis |
| Version | 2.0 (Final Delivery Standard) |
| Status | Verified & Production Approved |
| Primary Pipeline | `G12_CHI_Multi_Grant_Workflow.json` |
| Process Owner | Development/Grants Director |
| Business Owner | G12-CHI Development/Grants Function |
| Technical Owner | Project Automation Team / n8n Administrator |
| Previous Document | Product Requirements Document |
| Next Document | Grant Eligibility & Scoring Specification |

---

**End of Document**