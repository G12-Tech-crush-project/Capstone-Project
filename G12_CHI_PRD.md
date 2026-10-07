# G12 Community Health Initiative (G12-CHI)

# Product Requirements Document (PRD)

**Product:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Project Type:** Internal Nonprofit AI & Automation System  
**Primary Platform:** n8n  
**Deployment:** Local / Demonstration Environment  
**Document Version:** 1.0  
**Status:** Approved Working Draft  

---

## 1. Product Overview

The G12-CHI Grant-Eligibility Matching & Application Pre-Filler is an internal AI-assisted workflow designed to help G12-CHI discover relevant grant opportunities, extract grant requirements, evaluate opportunities against the organization's profile, prioritize qualifying opportunities, and prepare reusable sections of grant applications for human review.

The product exists to improve G12-CHI's own nonprofit grant-management operations. It is **not** a commercial automation service and does not change G12-CHI's identity as a nonprofit organization.

The system will automate repetitive information-processing activities while keeping eligibility confirmation, strategic decisions, application approval, and final submission under human control.

---

## 2. Product Problem

Grant opportunities can be published across multiple databases, foundation websites, and funding portals. Their eligibility requirements may appear in inconsistent formats and use different terminology.

A grants/development staff member may need to:

- Search multiple grant sources.
- Identify newly published opportunities.
- Read grant announcements.
- Extract eligibility requirements.
- Compare opportunities against G12-CHI's mission, programs, geography, beneficiaries, and experience.
- Check funding ranges.
- Track deadlines.
- Retrieve organizational narratives.
- Rework repetitive application sections.
- Prepare a shortlist for organizational review.

This creates repetitive administrative work and can make consistent opportunity assessment difficult.

---

## 3. Product Goal

Build an internal workflow that transforms newly discovered grant opportunities into:

**Discovered → Structured → Matched → Scored → Prioritized → Draft-supported opportunities**

for review by an authorized G12-CHI staff member.

---

## 4. Product Objectives

The product shall:

1. Discover newly published grant opportunities on configured sources.
2. Extract relevant grant information from source pages.
3. Convert inconsistent grant information into structured records.
4. Compare grant requirements against G12-CHI's approved organizational profile.
5. Apply deterministic eligibility/fit scoring.
6. Identify opportunities requiring human review.
7. Prioritize qualified opportunities by fit and deadline urgency.
8. Retrieve approved organizational information from the knowledge base.
9. Generate draft responses for defined reusable application sections.
10. Compile qualifying opportunities into a weekly shortlist.
11. Deliver the shortlist to the designated reviewer.
12. Preserve human approval before any external application is submitted.

---

## 5. Target Users and Ownership

### 5.1 Primary User

**Development / Grants Director**

Responsibilities:

- Review discovered opportunities.
- Confirm eligibility.
- Review fit scores.
- Decide which opportunities should be pursued.
- Review AI-generated drafts.
- Approve final application content.
- Authorize submission.

### 5.2 Secondary Users

- Executive leadership
- Program managers
- Grant development staff
- Authorized project administrators

### 5.3 System Ownership

**Business Owner:** G12-CHI Development/Grants function

**Process Owner:** Development/Grants Director

**Technical Owner:** Project automation team / designated n8n administrator

**Content Owner:** Authorized G12-CHI staff responsible for organizational narratives

**Final Decision Owner:** Authorized G12-CHI human reviewer

The automation system must not be treated as the owner of eligibility or grant-submission decisions.

---

# 6. User Needs

## UN-01 — Discover Opportunities

The user needs to identify newly published opportunities without manually checking every configured source.

## UN-02 — Understand Eligibility

The user needs important eligibility requirements extracted into a consistent structure.

## UN-03 — Assess Fit

The user needs opportunities compared against G12-CHI's actual organizational characteristics.

## UN-04 — Prioritize Work

The user needs qualified and urgent opportunities clearly identified.

## UN-05 — Reduce Repetitive Writing

The user needs approved organizational information retrieved and reused as application drafts.

## UN-06 — Maintain Human Control

The user needs to review and approve information before it is used in an actual application.

---

# 7. Product Scope

## 7.1 In Scope

- Scheduled grant discovery.
- Selected grant-source scraping.
- Grant content extraction.
- Eligibility extraction.
- Data normalization.
- G12-CHI profile matching.
- Deterministic fit scoring.
- Qualification classification.
- Deadline calculation.
- 14-day urgency detection.
- AI-assisted application drafting.
- Historical grant narrative retrieval.
- Weekly shortlist generation.
- Draft-status tracking.
- Email/output delivery.
- Local demonstration and testing.

## 7.2 Out of Scope

The product will not:

- Automatically submit applications.
- Sign applications.
- Accept grant agreements.
- Make final grant decisions.
- Guarantee legal or formal grant eligibility.
- Communicate autonomously with funders.
- Generate final applications without human review.
- Replace grant-development staff.
- Provide automation services to external nonprofits.

---

# 8. Core User Journey

```text
Grant opportunity is published
        ↓
Scheduled workflow runs
        ↓
Configured grant sources are collected
        ↓
Grant pages are scraped
        ↓
AI extracts structured grant information
        ↓
Grant data is normalized
        ↓
Hard eligibility checks are performed
        ↓
G12-CHI fit score is calculated
        ↓
Opportunity is classified
        ↓
Deadline urgency is calculated
        ↓
Qualified opportunity enters drafting stage
        ↓
Approved G12-CHI narratives are retrieved
        ↓
AI Agent generates draft sections
        ↓
Weekly shortlist is compiled
        ↓
Development/Grants Director reviews
        ↓
Human decision: pursue / do not pursue
        ↓
Human reviews final application
        ↓
Human submits application
```

---

# 9. Functional Requirements

## FR-001 — Scheduled Grant Discovery

The system shall execute grant-discovery workflows according to a configured schedule.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-002 — Grant Source Collection

The system shall retrieve grant opportunities from selected grant databases and foundation websites.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-003 — Grant Content Extraction

The system shall extract relevant content from grant opportunity pages.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-004 — Structured Grant Data

The system shall convert extracted information into structured grant records.

Required fields should include, where available:

- Grant title
- Funder
- Description
- Program/sector
- Eligible organization types
- Eligible geographies
- Beneficiary requirements
- Funding amount/range
- Application deadline
- Application requirements
- Source URL

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-005 — Eligibility Extraction

The system shall identify eligibility criteria from grant descriptions and application pages where available.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-006 — G12-CHI Profile Matching

The system shall compare extracted grant requirements against the approved G12-CHI profile.

Matching inputs may include:

- Mission
- Program areas
- Geographic focus
- Target beneficiaries
- Organization type
- Previous funding/program experience
- Funding profile

**Priority:** Must Have  
**Owner:** Technical Owner + Process Owner

## FR-007 — Hard Eligibility Checks

The system shall check for explicit disqualifying requirements before applying the weighted fit score.

Examples:

- Geography explicitly excludes Nigeria/G12-CHI's operating area.
- Applicant type explicitly excludes nonprofits.
- A mandatory requirement is clearly not satisfied.

A hard disqualifier shall override a high numerical fit score.

**Priority:** Must Have  
**Owner:** Technical Owner + Process Owner

## FR-008 — Grant Fit Score

The system shall calculate a 0–100 Grant Fit Score using deterministic rules.

### Scoring Model (6-Component Authoritative Architecture)

| Criterion | Weight | Max Pts |
|---|:---:|---:|
| 1. Mission / Program Alignment | 30% | 30 |
| 2. Geographic Eligibility | 20% | 20 |
| 3. Organization Eligibility (CAMA 2020) | 20% | 20 |
| 4. Grant-Size Compatibility | 15% | 15 |
| 5. Relevant Experience | 10% | 10 |
| 6. Deadline Feasibility | 5% | 5 |
| **Total** | **100%** | **100** |

The detailed scoring rules will be maintained in the Grant Eligibility & Scoring Specification.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-009 — Qualification Classification

The system shall classify opportunities using these thresholds:

| Score | Classification | Action |
|:---:|---|---|
| 80–100 | Strong Match | Shortlisted for Executive Digest; eligible for AI proposal drafting stage |
| 60–79 | Review Required | Shortlisted for Executive Digest; requires human eligibility review before drafting |
| < 60 | Low Match | Filtered out at n8n Filter Node (`score >= 60`); excluded from active shortlist |
| Hard Fail | Disqualified | Score forced to 0; tagged with disqualification reason; excluded immediately |

A hard eligibility failure overrides the numerical classification.

**Priority:** Must Have  
**Owner:** Technical Owner + Process Owner

## FR-010 — Unknown Information Handling

The system shall distinguish between confirmed match, confirmed mismatch, and unknown/insufficient information.

Missing information shall not automatically be treated as a positive match.

Critical unknown eligibility information shall result in human review rather than an automatic eligibility confirmation.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-011 — Deadline Calculation

The system shall calculate days remaining until the application deadline where a valid deadline is available.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-012 — Urgency Flag

The system shall flag opportunities with deadlines within 14 days.

| Days Remaining | Status |
|---:|---|
| 0 or negative | Expired |
| 1–7 | Critical |
| 8–14 | Urgent |
| 15–30 | Upcoming |
| 31+ | Normal |
| Unknown | Deadline Unknown |

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-013 — Historical Narrative Retrieval

The system shall retrieve relevant approved G12-CHI organizational narratives from the designated knowledge base.

**Priority:** Must Have  
**Owner:** Technical Owner + Content Owner

## FR-014 — AI Application Drafting

The AI Agent shall generate draft responses for defined reusable application sections.

Initial sections:

- Organization history
- Mission statement

Draft content must be based on approved G12-CHI source material.

**Priority:** Must Have  
**Owner:** Technical Owner + Content Owner

## FR-015 — Human Review

The system shall clearly identify AI-generated content as requiring human review.

**Priority:** Must Have  
**Owner:** Process Owner

## FR-016 — Weekly Shortlist

The system shall compile qualifying opportunities into a weekly shortlist.

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-017 — Shortlist Information

Each shortlist entry should include, where available:

- Grant name
- Funder
- Fit score
- Score breakdown
- Qualification status
- Key eligibility factors
- Funding amount
- Deadline
- Days remaining
- Urgency status
- Source URL
- Draft status
- Review status

**Priority:** Must Have  
**Owner:** Technical Owner

## FR-018 — Shortlist Delivery

The system shall deliver the weekly shortlist to the designated organizational reviewer.

**Priority:** Must Have  
**Owner:** Technical Owner

---

# 10. Grant Fit Scoring Rules (6-Component Architecture)

The system shall use a deterministic scoring model matching G12-CHI's authoritative specification.

## 10.1 Mission / Program Alignment — 30 Points

| Match Level | Points | Criteria & Keyword Matches |
|---|:---:|---|
| Direct Core Health Priority Match | 30 | Matches $\ge 2$ core keywords OR high-priority health domains (HIV, maternal health, youth health, immunisation, vaccine equity, primary care). |
| Single Core Health Priority Match | 24 | Matches exactly 1 core health domain with direct programmatic relevance to G12-CHI. |
| Broader Community Health / WASH | 15 | Covers related public health, sanitation, hygiene, or community health worker capacity-building. |
| Youth Development / General Education | 8 | Focuses on general youth empowerment or education without primary healthcare activities. |
| Unrelated Sector | 0 | Agriculture, pure commerce, heavy infrastructure, or cultural arts without health components. |

## 10.2 Geographic Eligibility — 20 Points

| Match Level | Points | Criteria & Geographic Scope |
|---|:---:|---|
| Target Nigerian State / FCT Priority | 20 | Explicitly mentions Nigeria, FCT Abuja, North-Central, or focus states (Bayelsa, Sokoto, Zamfara). |
| Regional West Africa / Sub-Saharan Africa | 17 | Open regionally to West Africa, ECOWAS, or Sub-Saharan Africa including Nigeria. |
| Global / LMIC / Commonwealth | 15 | Open to Low- and Middle-Income Countries (LMICs), Commonwealth members, or worldwide CSOs. |
| Unspecified Geography | 10 | Geographical restrictions not published on public landing page (`missing_geography` flag). |
| Outside Permitted Territory | 0 | Explicitly restricts funding to regions outside Africa (+ Hard Disqualifier). |

## 10.3 Organization Eligibility (CAMA 2020) — 20 Points

| Match Level | Points | Criteria & Registration Verification |
|---|:---:|---|
| Explicit Nigerian CSO / Incorporated Trustees | 20 | Explicitly eligible for registered Nigerian CSOs, NGOs, CBOs, or Incorporated Trustees under CAMA 2020. |
| Non-Profit with International Equivalence | 18 | Mandates non-profit status but explicitly includes an "or international equivalent" or "local NGO registration" clause. |
| Unspecified Eligibility Criteria | 10 | Funder has not specified legal registration constraints on landing page (`missing_eligibility_criteria` flag). |
| Generic Non-Profit Text | 8 | Mentions generic "charity" or "community group" without explicit legal qualification requirements. |
| Incompatible Registration (CAMA Trap) | 0 | Mandates US 501(c)(3) or UK Charity Commission registration with no international equivalent clause (**Hard Disqualification**). |

## 10.4 Grant-Size Compatibility — 15 Points

| Match Level | Points | Criteria & Financial Fit |
|---|:---:|---|
| Target Range Overlap (\$25k–\$150k) | 15 | Grant funding window directly overlaps G12-CHI's preferred project range of \$25,000–\$150,000. |
| Accommodates Institutional Ceilings (Up to \$280k) | 12 | Budget ceiling falls between \$150,001 and \$280,000 (accommodates Gavi CSO allocations of \$262,000). |
| Unspecified Budget | 8 | Grant funding amount is not stated on landing page (`unspecified_budget` flag). |
| Micro-Grant (< \$15k) | 5 | Maximum ceiling is below \$15,000 (`small_grant_size` flag). |
| Mega-Grant (> \$1,000,000) | 3 | Institutional call requiring multi-million dollar annual absorption (`large_grant_size` flag). |

## 10.5 Relevant Experience — 10 Points

| Match Level | Points | Criteria & Past Performance Evidence |
|---|:---:|---|
| Direct Institutional Track Record | 10 | Direct match for community outreach, HIV prevention/support, maternal health, youth health, or immunisation. |
| Related Community Health Work | 7 | Documented experience in community health education, clinical referral pathways, public health campaigns, or digital health tools. |
| General Non-Profit Operational Capacity | 4 | General NGO project management, stakeholder engagement, or community mobilization. |
| Zero Relevant Experience | 0 | Outside health and human services, or Component 1 (Mission) scored 0. |

## 10.6 Deadline Feasibility — 5 Points

| Operational Runway | Points | Telemetry Flag & Operational Action |
|---|:---:|---|
| $\ge$ 30 Days Remaining | 5 | Ample preparation window. Normal scheduling. |
| 14–29 Days Remaining | 4 | Standard preparation runway. |
| 0–13 Days Remaining | 2 | `urgent` flag attached. High-priority triage in executive email digest and Slack. |
| Rolling / Unspecified Deadline | 5 | `rolling_or_unparsed_deadline` flag. Assumed open on a rolling basis. |
| Expired (< 0 Days Remaining) | 0 | `expired` flag attached. Archived or excluded from active queue. |

---

# 11. Product Data Model

Each grant opportunity shall be represented as a structured record.

```json
{
  "grant_id": "",
  "grant_title": "",
  "funder": "",
  "description": "",
  "sector": [],
  "eligible_organization_types": [],
  "eligible_geographies": [],
  "beneficiaries": [],
  "eligibility_requirements": [],
  "funding_min": null,
  "funding_max": null,
  "deadline": "",
  "source_url": "",
  "date_discovered": "",
  "hard_disqualifier": false,
  "disqualifier_reason": "",
  "fit_score": 0,
  "score_breakdown": {},
  "qualification_status": "",
  "days_remaining": null,
  "urgency_status": "",
  "urgency_flag": false,
  "draft_status": "",
  "human_review_status": ""
}
```

---

# 12. Data Ownership and Source of Truth

| Data | Source of Truth | Owner |
|---|---|---|
| Mission | Approved G12-CHI Organization Profile | Content Owner |
| Vision | Approved G12-CHI Organization Profile | Content Owner |
| Programs | Approved G12-CHI Organization Profile | Content Owner |
| Geography | Approved G12-CHI Organization Profile | Process Owner |
| Beneficiaries | Approved G12-CHI Organization Profile | Process Owner |
| Funding profile | Approved G12-CHI Organization Profile | Process Owner |
| Historical narratives | Approved grant narrative repository | Content Owner |
| Grant requirements | Original funder/source page | Technical Owner / Reviewer |
| Fit score | n8n scoring logic | Technical Owner |
| Final eligibility decision | Human reviewer | Process Owner |
| Final application | Approved application | Development/Grants function |

---

# 13. AI Requirements

AI shall be used for:

1. Grant information extraction.
2. Semantic interpretation of eligibility criteria where appropriate.
3. Retrieval-assisted application drafting.

AI shall not independently:

- Declare legal eligibility as final.
- Override explicit eligibility rules.
- Submit applications.
- Invent organizational facts.
- Invent grant requirements.
- Invent deadlines.
- Create unsupported claims about G12-CHI.

When information is unavailable, the system should return **Unknown**, rather than fabricate an answer.

---

# 14. Knowledge Base Requirements

The AI Agent's knowledge base shall contain approved G12-CHI materials.

Initial sources:

- G12-CHI Organization Profile
- Approved organizational history
- Mission and vision
- Program descriptions
- Previous successful grant narratives
- Approved impact statements

Only approved material shall be used as authoritative organizational content.

---

# 15. Prompt / Query Requirements

The system shall use structured instructions for AI extraction and drafting.

## 15.1 Grant Extraction Query

The extraction instruction should request:

- Grant title
- Funder
- Purpose
- Sector
- Eligible organization types
- Eligible geography
- Beneficiaries
- Funding range
- Deadline
- Eligibility requirements
- Application requirements
- Source URL
- Unknown fields where information cannot be confirmed

The extraction process must not infer unsupported eligibility requirements.

## 15.2 Eligibility Analysis Query

The eligibility-analysis instruction should ask the system to compare the extracted grant requirements with the approved G12-CHI profile and return:

- Confirmed matches
- Confirmed mismatches
- Unknown requirements
- Potential hard disqualifiers
- Evidence/reason for each conclusion

The final numerical score must still be calculated by deterministic n8n logic.

## 15.3 Application Drafting Query

The drafting instruction should require the AI Agent to:

- Use only retrieved approved organizational material.
- Preserve factual accuracy.
- Avoid inventing figures, funders, projects, outcomes, or organizational claims.
- Draft only the requested application section.
- Clearly identify information requiring human confirmation.
- Produce editable draft content rather than final submission-ready claims.

---

# 16. Human-in-the-Loop Rules

The following decisions require human involvement:

### Before Pursuit

A qualified score does not automatically mean G12-CHI will apply.

### Before Draft Approval

AI-generated content must be reviewed.

### Before Submission

The complete application must be reviewed and approved by an authorized G12-CHI representative.

### Final Eligibility

The funder's official requirements remain the authoritative basis for final eligibility.

---

# 17. Weekly Shortlist Requirements

The weekly shortlist should prioritize:

1. Qualified opportunities.
2. Urgent deadlines.
3. Higher fit scores.
4. Opportunities with sufficient information for human review.

Example:

```text
G12-CHI WEEKLY GRANT SHORTLIST

Grant: Community Health Innovation Grant
Funder: Example Foundation
Fit Score: 86/100
Classification: Qualified
Deadline: 12 days
Urgency: URGENT
Draft: Available
Review: Pending
Source: [Grant URL]
```

---

# 18. Error and Exception Handling

The workflow shall account for:

- Source unavailable.
- Page cannot be scraped.
- Grant content incomplete.
- Deadline missing.
- Ambiguous deadline.
- Duplicate grant.
- AI extraction failure.
- Invalid structured output.
- Missing organizational information.
- Vector-store retrieval failure.
- AI drafting failure.

The workflow should route exceptions for review rather than silently producing unreliable output.

---

# 19. Duplicate Detection

The system should attempt to prevent the same opportunity from appearing repeatedly.

Potential duplicate identifiers include:

- Grant title
- Funder
- Source URL
- Application deadline

Where duplicate status cannot be confidently determined, the system should flag the record for review.

---

# 20. Non-Functional Requirements

### NFR-001 Reliability

Scheduled workflows should execute consistently.

### NFR-002 Maintainability

Workflow components should be modular and understandable.

### NFR-003 Transparency

The system should show why an opportunity received its classification.

### NFR-004 Reproducibility

The same input should produce the same deterministic score.

### NFR-005 Data Quality

Unknown information should remain explicitly unknown.

### NFR-006 Security

Only approved organizational information should be provided to AI components.

### NFR-007 Local Demonstration

The system should run in the intended local development environment.

### NFR-008 Cost Awareness

The initial demonstration should minimize paid infrastructure.

---

# 21. Success Metrics

The demonstration should measure:

### Discovery

- Opportunities discovered per run.
- Newly identified opportunities.

### Extraction

- Percentage of required fields successfully extracted.

### Matching

- Qualified opportunities.
- Potential matches.
- Low-fit opportunities.
- Not-qualified opportunities.

### Urgency

- Opportunities within 14 days.
- Expired opportunities identified.

### Drafting

- Qualified opportunities receiving drafts.
- Drafts successfully retrieved from the knowledge base.

### Efficiency

Demonstrate reduction in repetitive manual searching, comparison, information retrieval, and initial drafting.

---

# 22. Acceptance Criteria

The product is considered functionally demonstrated when:

- At least one configured grant source is processed.
- Grant information is extracted into structured fields.
- G12-CHI matching is performed.
- A deterministic 0–100 score is generated.
- Score thresholds classify opportunities correctly.
- Hard eligibility failures override numerical scores.
- Unknown critical information triggers review rather than false eligibility.
- Deadlines are calculated where available.
- Deadlines within 14 days are flagged.
- Approved organizational content can be retrieved.
- Organization history and mission drafts can be generated.
- A weekly shortlist can be compiled.
- The shortlist can be delivered to the intended reviewer.
- Human review is clearly required before final application submission.

---

# 23. Project Boundaries

The product is an internal operational support system for G12-CHI.

AI and automation are tools used by the nonprofit to improve its own grant-management operations.

The system is not:

- A grant consultancy.
- An automation agency.
- An autonomous grant writer.
- An autonomous application submitter.
- A legal eligibility authority.

---

# 24. Future Enhancements

Potential future versions may include:

- Additional grant sources.
- Advanced duplicate detection.
- Application status tracking.
- Grant portfolio management.
- Historical grant analytics.
- Grant calendar/dashboard.
- Additional application sections.
- Human feedback incorporated into matching.
- More advanced semantic matching.

These are outside the initial demonstration scope.

---

# 25. Related Documents

1. G12-CHI Organization Profile
2. Project Charter & Scope
3. Product Requirements Document
4. Current-State & Process Analysis
5. Grant Eligibility & Scoring Specification
6. Technical Architecture & Workflow Specification
7. Data & AI Specification
8. Testing, Validation & Deployment Plan

---

# 26. Document Control

| Field | Value |
|---|---|
| Organization | G12 Community Health Initiative (G12-CHI) |
| Product | Grant-Eligibility Matching & Application Pre-Filler |
| Document | Product Requirements Document |
| Version | 2.0 (Final Delivery Standard) |
| Status | Verified & Production Approved |
| Primary Platform | n8n |
| Deployment | Production / Local / Demonstration |
| Business Owner | G12-CHI Development/Grants Function |
| Process Owner | Development/Grants Director |
| Technical Owner | Project Automation Team / n8n Administrator |
| Previous Document | Project Charter & Scope |
| Next Document | Current-State & Process Analysis |

---

**End of Document**
