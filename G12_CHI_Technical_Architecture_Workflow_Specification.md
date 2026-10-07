# G12 Community Health Initiative (G12-CHI)
# Technical Architecture & Workflow Specification

**Project:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Document:** Technical Architecture & Workflow Specification  
**Version:** 1.0  
**Status:** Working Technical Specification  
**Primary Platform:** n8n  
**Deployment Model:** Local/demo environment  
**Architecture Style:** n8n-centered workflow automation with AI-assisted extraction, matching, retrieval, and drafting

---

## 1. Purpose

This document defines the technical architecture and workflow implementation for the G12-CHI internal Grant-Eligibility Matching & Application Pre-Filler.

The system will automate repetitive grant-management activities while keeping final decisions under human control.

The workflow will:

1. Run on a schedule.
2. Collect newly published grant opportunities from configured sources.
3. Scrape grant pages using Firecrawl.
4. Extract structured eligibility information using an Advanced AI Extract step.
5. Normalize and validate the extracted data.
6. Apply hard eligibility rules against the G12-CHI organizational profile.
7. Calculate a deterministic 0–100 grant-fit score.
8. Classify deadline urgency.
9. Route qualifying opportunities to an AI drafting stage.
10. Retrieve approved organizational narratives from a vector store.
11. Generate draft boilerplate sections.
12. Compile a weekly shortlist.
13. Send the shortlist to the Development/Grants Director.
14. Preserve source evidence and scoring details for human review.

The system is an internal decision-support and drafting tool. It does not independently approve, reject, or submit grant applications.

---

# 2. Architecture Principles

## 2.1 Human-in-the-loop

The workflow may discover, extract, score, prioritize, retrieve, and draft.

A human must:

- verify important eligibility information;
- validate program fit;
- review AI-generated narratives;
- decide whether G12-CHI should pursue an opportunity;
- make any required edits;
- complete and submit the final application.

The workflow must never autonomously submit a grant application.

## 2.2 Deterministic scoring

The grant-fit score must be produced by an n8n Code Node using the approved scoring specification.

AI may extract and normalize information, but it must not independently decide the numerical score.

## 2.3 Traceability

Every important grant decision must be traceable to:

- the source URL;
- the source title/name;
- the extracted eligibility data;
- the evidence supporting the extraction;
- the scoring breakdown;
- the final classification;
- the deadline and urgency calculation.

## 2.4 Separation of concerns

The workflow separates:

- source collection;
- extraction;
- normalization;
- eligibility;
- scoring;
- deadline processing;
- knowledge retrieval;
- drafting;
- reporting.

This makes individual components easier to test and replace.

## 2.5 Approved organizational knowledge only

The AI drafting stage should retrieve information from approved G12-CHI narratives and organizational documents.

The AI must not invent:

- project history;
- funding history;
- impact figures;
- partnerships;
- staff credentials;
- registration details;
- financial figures;
- donor relationships.

Where information is missing, the draft should clearly identify the missing field for human completion.

---

# 3. High-Level Architecture

```text
                         G12-CHI ORGANIZATIONAL DATA
                                   |
                                   v
                         +--------------------+
                         | Organization       |
                         | Profile / Rules    |
                         +--------------------+
                                   |
                                   |
+----------------+        +--------------------+
| Grant Sources  |------->| Schedule Trigger   |
+----------------+        +--------------------+
                                   |
                                   v
                         +--------------------+
                         | Firecrawl          |
                         | Source Collection  |
                         +--------------------+
                                   |
                                   v
                         +--------------------+
                         | AI Extract         |
                         | Structured Grant   |
                         | Data               |
                         +--------------------+
                                   |
                                   v
                         +--------------------+
                         | Normalize +        |
                         | Validate           |
                         +--------------------+
                                   |
                                   v
                         +--------------------+
                         | Deduplication      |
                         +--------------------+
                                   |
                                   v
                         +--------------------+
                         | Hard Eligibility   |
                         | Check              |
                         +--------------------+
                                   |
                                   v
                         +--------------------+
                         | G12-CHI Fit        |
                         | Scoring (0-100)    |
                         +--------------------+
                                   |
                                   v
                         +--------------------+
                         | Deadline +         |
                         | Urgency            |
                         +--------------------+
                                   |
                         +---------+----------+
                         |                    |
                 Qualified / Review       Low / Not Qualified
                         |                    |
                         v                    v
                +----------------+       Archive / Log
                | AI Agent       |
                | + Vector Store |
                +----------------+
                         |
                         v
                +----------------+
                | Draft Grant    |
                | Sections       |
                +----------------+
                         |
                         v
                +----------------+
                | Weekly Loop /  |
                | Shortlist      |
                +----------------+
                         |
                         v
                +----------------+
                | Development /  |
                | Grants Director|
                +----------------+
                         |
                         v
                HUMAN REVIEW + FINAL DECISION
```

---

# 4. Main n8n Workflow

## 4.1 Workflow Name

Recommended workflow name:

`G12-CHI – Grant Discovery, Matching & Application Pre-Filler`

## 4.2 Main workflow sequence

```text
Schedule Trigger
      ↓
Grant Source Discovery
      ↓
Firecrawl – Scrape Grant Source
      ↓
AI Extract – Grant Eligibility
      ↓
Normalize Grant Data
      ↓
Validate Required Fields
      ↓
Duplicate Detection
      ↓
Hard Eligibility Check
      ↓
G12-CHI Fit Scoring
      ↓
Deadline Calculation
      ↓
Urgency Classification
      ↓
Qualification Decision
      ↓
       ┌───────────────────────────────┐
       │                               │
 Qualified / Potential Match       Low / Not Qualified
       │                               │
       ↓                               ↓
Knowledge Retrieval              Archive / Log
       ↓
AI Agent – Draft Sections
       ↓
Draft Validation
       ↓
Weekly Shortlist Loop
       ↓
Email Development Director
       ↓
Human Review
```

---

# 5. Workflow Components

## 5.1 Schedule Trigger

### Purpose

Starts the grant discovery workflow automatically.

### Recommended schedule

For the demonstration system:

- Primary discovery: daily.
- Weekly shortlist compilation: once per week.
- Urgency is calculated every time a grant is processed.

The exact schedule can be adjusted during deployment.

### Input

No external input is required.

### Output

A workflow execution timestamp and run identifier.

Example:

```json
{
  "run_id": "2026-09-30T08:00:00Z",
  "workflow_name": "G12-CHI – Grant Discovery, Matching & Application Pre-Filler",
  "triggered_at": "2026-09-30T08:00:00Z"
}
```

### Owner

Technical Owner.

---

# 6. Grant Source Discovery

## 6.1 Purpose

Defines and supplies the grant-listing sources to be scanned.

Sources may include:

- grant-listing databases;
- foundation websites;
- nonprofit funding directories;
- relevant public grant pages.

The source list should be configurable rather than hard-coded throughout the workflow.

## 6.2 Source configuration

Recommended structure:

```json
{
  "source_id": "source_001",
  "source_name": "Example Grant Database",
  "source_url": "https://example.org/grants",
  "source_type": "grant_database",
  "active": true,
  "crawl_frequency": "daily"
}
```

## 6.3 Output

A collection of active grant sources.

```json
{
  "source_id": "source_001",
  "source_name": "Example Grant Database",
  "source_url": "https://example.org/grants"
}
```

---

# 7. Firecrawl Source Collection

## 7.1 Purpose

Firecrawl is used to retrieve the relevant grant-page content from configured public sources.

The objective is to obtain usable source text for structured extraction.

## 7.2 Firecrawl input

The Firecrawl step receives:

- source URL;
- source identifier;
- source name;
- crawl context where required.

## 7.3 Firecrawl output

The downstream workflow should retain:

- source URL;
- page title;
- extracted page content;
- crawl timestamp;
- source identifier.

Example:

```json
{
  "source_id": "source_001",
  "source_url": "https://example.org/grant/abc",
  "page_title": "Community Health Grant 2026",
  "page_content": "...grant page text...",
  "crawled_at": "2026-09-30T08:05:00Z"
}
```

## 7.4 Source traceability rule

The original source URL must travel with the grant record through the entire workflow.

The workflow must not create a grant record without a traceable source where source information is available.

---

# 8. Advanced AI Extract – Structured Grant Extraction

## 8.1 Purpose

Grant pages often use inconsistent language and formatting.

The Advanced AI Extract stage converts unstructured grant content into a standard grant-opportunity schema.

## 8.2 Required extraction fields

The extraction stage should attempt to identify:

```json
{
  "grant_title": "",
  "funder_name": "",
  "grant_description": "",
  "eligible_organization_types": [],
  "eligible_sectors": [],
  "eligible_geographies": [],
  "eligible_beneficiaries": [],
  "eligible_programs": [],
  "funding_min": null,
  "funding_max": null,
  "currency": "",
  "deadline": null,
  "deadline_timezone": null,
  "application_url": "",
  "eligibility_requirements": [],
  "ineligible_conditions": [],
  "required_documents": [],
  "source_url": "",
  "source_evidence": []
}
```

## 8.3 Extraction rules

The AI extractor should:

1. Extract only information supported by the source.
2. Preserve unknown values as `null` or an empty array.
3. Avoid guessing missing deadlines.
4. Avoid converting vague statements into definitive eligibility rules.
5. Preserve relevant evidence.
6. Keep monetary values separate from currency.
7. Preserve geographic restrictions.
8. Preserve organization-type restrictions.
9. Preserve explicit exclusions.

## 8.4 Extraction prompt

Recommended prompt:

```text
You are extracting structured grant eligibility information for G12 Community Health Initiative (G12-CHI).

Read only the supplied grant source content.

Extract the grant information into the required schema.

Rules:
1. Do not invent information.
2. If a field is not stated or cannot be reliably determined, return null or an empty array.
3. Preserve explicit eligibility restrictions and exclusions.
4. Preserve the exact source URL.
5. Extract funding minimum and maximum separately when available.
6. Extract the application deadline exactly as stated and identify the timezone when available.
7. Distinguish general program descriptions from actual eligibility requirements.
8. Provide short source evidence snippets for important eligibility fields.
9. Do not decide whether G12-CHI qualifies. Extraction and organizational matching are separate steps.

Return only the requested structured object.
```

---

# 9. Normalization and Validation

## 9.1 Purpose

AI extraction may return inconsistent representations.

The normalization stage converts extracted values into formats that downstream n8n nodes can reliably process.

## 9.2 Normalization examples

### Geography

Potential inputs:

- Nigeria
- Nigerian organizations
- FCT
- Abuja
- West Africa

These should be represented consistently.

### Funding

Convert:

```text
"$25,000 - $100,000"
```

into:

```json
{
  "funding_min": 25000,
  "funding_max": 100000,
  "currency": "USD"
}
```

### Deadline

Convert the source value into a normalized date/time where reliable.

If timezone is unavailable, preserve the original text and flag the deadline for review.

## 9.3 Validation

Required minimum fields for a usable grant record:

- grant title;
- funder;
- source URL;
- source content/evidence.

Critical eligibility fields may be unknown.

Unknown critical information must not automatically be treated as eligible.

---

# 10. Duplicate Detection

## 10.1 Purpose

Prevent the same opportunity from appearing multiple times because it was discovered from:

- multiple sources;
- repeated daily crawls;
- updated versions of the same listing.

## 10.2 Duplicate key

Recommended matching hierarchy:

1. application URL;
2. source URL;
3. funder + grant title + deadline;
4. normalized grant title + funder.

## 10.3 Duplicate behavior

If a matching record already exists:

- update the existing opportunity where appropriate;
- retain the latest crawl timestamp;
- retain the original source;
- do not create a duplicate shortlist entry.

---

# 11. Hard Eligibility Check

## 11.1 Purpose

Hard eligibility rules identify opportunities where an explicit requirement makes G12-CHI ineligible.

Hard eligibility takes precedence over the numerical score.

## 11.2 Core hard checks

The workflow should evaluate:

- organization type;
- geography;
- explicit beneficiary restrictions;
- explicit sector/program exclusions;
- deadline status;
- other mandatory requirements that can be reliably assessed.

## 11.3 Example logic

```text
IF grant explicitly excludes nonprofit organizations
    → HARD INELIGIBLE

IF grant requires a geography outside G12-CHI's permitted geography
    → HARD INELIGIBLE

IF grant explicitly excludes G12-CHI's organization type
    → HARD INELIGIBLE

IF deadline has passed
    → EXPIRED

IF critical eligibility information is unknown
    → HUMAN REVIEW
```

## 11.4 Important rule

A high numerical score must never override an explicit hard eligibility failure.

---

# 12. G12-CHI Fit Scoring

## 12.1 Purpose

The n8n Code Node calculates a reproducible 0–100 fit score.

## 12.2 Approved scoring criteria (6-Component Authoritative Architecture)

| Component | Weight | Maximum Points |
|---|:---:|---:|
| 1. Mission / Program Alignment | 30% | 30 |
| 2. Geographic Eligibility | 20% | 20 |
| 3. Organization Eligibility (CAMA 2020) | 20% | 20 |
| 4. Grant-Size Compatibility | 15% | 15 |
| 5. Relevant Experience | 10% | 10 |
| 6. Deadline Feasibility | 5% | 5 |
| **Total** | **100%** | **100** |

## 12.3 Score categories & Decision Tiers

| Score Range | Classification | Workflow Decision & Action |
|:---:|---|---|
| 80–100 | Strong Match | Shortlisted for Executive Digest; generates AI proposal pre-fill in Google Docs |
| 60–79 | Review Required | Shortlisted for Executive Digest; routed to Development Director for human review |
| < 60 | Low Match | Filtered out at n8n Filter Node (`score >= 60`); logged to telemetry |
| Hard Fail | Disqualified | Score forced to 0; tagged with disqualification reason; excluded immediately |

Hard eligibility failures override these score classifications.

## 12.4 Code Node requirements

The scoring Code Node (`Score Against Org Profile`) must:

- use the approved 6-component point allocations (30/20/20/15/10/5);
- produce the same result deterministically for identical inputs;
- expose a canonical `score_breakdown` object;
- record telemetry flags for missing/unknown information;
- execute purely deterministic JavaScript (no non-deterministic LLM calculations).

## 12.5 Example output

```json
{
  "score": 95,
  "fit_rating": "Strong Match",
  "eligibility_status": "Eligible",
  "priority": "High",
  "flags": [],
  "score_breakdown": {
    "mission": 30,
    "geography": 20,
    "organization": 18,
    "grant_size": 15,
    "experience": 10,
    "deadline": 2
  },
  "reason": "Strong Match (95/100): Excellent programmatic alignment with G12-CHI health priorities, eligible Nigerian geography, and compatible budget.",
  "hard_eligibility": "pass",
  "urgency_flag": true
}
```

---

# 13. Deadline and Urgency Processing

## 13.1 Purpose

Deadline urgency is separate from grant-fit scoring.

## 13.2 Urgency rules

| Days Remaining | Urgency |
|---:|---|
| 0 or negative | Expired |
| 1–7 | Critical |
| 8–14 | Urgent |
| 15–30 | Upcoming |
| 31+ | Normal |
| Unknown | Deadline Unknown |

## 13.3 Urgency flag

```text
IF days_remaining <= 14
    urgency_flag = true
ELSE
    urgency_flag = false
```

Expired opportunities should not be treated as actionable even if their historical fit score is high.

---

# 14. Qualification Decision

The workflow combines:

- hard eligibility;
- numerical score;
- unknown critical information;
- deadline status.

Recommended decision values:

```text
QUALIFIED
POTENTIAL_MATCH_HUMAN_REVIEW
LOW_FIT
NOT_QUALIFIED
HARD_INELIGIBLE
EXPIRED
```

## 14.1 Routing logic

```text
Hard eligibility failure
        ↓
HARD_INELIGIBLE

Expired
        ↓
EXPIRED

Critical eligibility unknown
        ↓
POTENTIAL_MATCH_HUMAN_REVIEW

Score 80–100
        ↓
QUALIFIED

Score 65–79
        ↓
POTENTIAL_MATCH_HUMAN_REVIEW

Score 50–64
        ↓
LOW_FIT

Score 0–49
        ↓
NOT_QUALIFIED
```

---

# 15. AI Agent + Vector Store

## 15.1 Purpose

The AI Agent creates first drafts of standard grant-application sections using approved G12-CHI historical narratives.

The AI Agent is not the source of truth for organizational facts.

## 15.2 Knowledge base content

The vector store may contain approved:

- organization history;
- mission and vision;
- program descriptions;
- past project narratives;
- approved funding history;
- beneficiary descriptions;
- impact narratives;
- approved boilerplate language.

## 15.3 Retrieval principle

Retrieve the smallest relevant set of approved content needed for the draft.

Do not retrieve or expose unnecessary sensitive information.

## 15.4 Recommended query structure

```text
Grant:
{grant_title}

Funder:
{funder_name}

Program:
{grant_description}

Requested sections:
- Organization History
- Mission Statement
- Relevant Experience

Find approved G12-CHI narrative content relevant to these sections.
Return only content supported by the knowledge base.
```

---

# 16. AI Drafting Prompt

Recommended AI Agent system instruction:

```text
You are an internal grant-writing assistant for G12 Community Health Initiative (G12-CHI).

Your task is to prepare first drafts of standard grant application sections.

Use only:
1. approved G12-CHI knowledge retrieved from the vector store; and
2. verified grant information supplied in the workflow.

Rules:
- Do not invent organizational facts.
- Do not invent outcomes, statistics, funders, partnerships, budgets, staff credentials, or project history.
- Do not claim that G12-CHI is eligible unless the workflow's eligibility result supports that statement.
- Do not submit applications.
- Do not make final funding decisions.
- Preserve factual meaning when adapting approved narratives.
- Adapt wording to the grant context without fabricating information.
- If required information is missing, insert a clear [HUMAN INPUT REQUIRED] marker.
- Return concise, professional draft text.
- Include a source/reference field identifying the retrieved knowledge used where possible.

The output is a draft for human review, not a final submission.
```

---

# 17. Draft Output Contract

Example:

```json
{
  "grant_title": "Example Community Health Grant",
  "draft_status": "draft_for_human_review",
  "sections": {
    "organization_history": {
      "text": "...",
      "knowledge_sources": ["org_history_001", "project_2024_002"]
    },
    "mission_statement": {
      "text": "...",
      "knowledge_sources": ["mission_001"]
    },
    "relevant_experience": {
      "text": "...",
      "knowledge_sources": ["project_2024_002"]
    }
  },
  "missing_information": [],
  "human_review_required": true
}
```

---

# 18. Draft Validation

Before a draft enters the weekly shortlist, validate:

- draft exists;
- requested sections exist;
- source knowledge references exist;
- no required section is empty without a missing-information flag;
- human review status is present;
- grant source remains traceable.

A draft with unsupported factual claims should be routed to human review rather than treated as ready for submission.

---

# 19. Weekly Shortlist Loop

## 19.1 Purpose

The Loop stage compiles actionable grant opportunities into a weekly review package.

## 19.2 Shortlist priority

The shortlist should prioritize:

1. Qualified opportunities;
2. Potential Matches requiring human review;
3. opportunities with Critical/Urgent deadlines;
4. opportunities with higher scores;
5. opportunities with complete evidence.

No hidden AI ranking should replace the defined score and urgency rules.

## 19.3 Suggested shortlist fields

| Field | Purpose |
|---|---|
| Grant title | Opportunity name |
| Funder | Funding organization |
| Score | 0–100 fit score |
| Classification | Qualification result |
| Deadline | Application deadline |
| Days remaining | Time available |
| Urgency | Deadline category |
| Funding range | Potential funding |
| Key eligibility | Main eligibility factors |
| Source URL | Verification |
| Draft status | Whether boilerplate draft exists |
| Review status | Human review state |

---

# 20. Email Output

## 20.1 Recipient

Primary recipient:

**Development/Grants Director**

## 20.2 Email purpose

The email is a decision-support summary, not an automatic application submission.

## 20.3 Suggested subject

```text
G12-CHI Weekly Grant Shortlist – {{week}} – {{urgent_count}} Urgent
```

## 20.4 Suggested structure

```text
G12-CHI WEEKLY GRANT SHORTLIST

Reporting period:
{{date_range}}

SUMMARY
- Opportunities scanned:
- New opportunities:
- Qualified:
- Potential matches:
- Urgent/Critical:
- Drafts prepared:

URGENT / CRITICAL

1. {{Grant Title}}
   Funder: {{Funder}}
   Score: {{Score}}/100
   Deadline: {{Deadline}}
   Days remaining: {{Days}}
   Funding: {{Funding}}
   Review: {{Review Link}}

QUALIFIED OPPORTUNITIES

...

POTENTIAL MATCHES REQUIRING REVIEW

...

IMPORTANT
All automated classifications are decision-support outputs.
Verify eligibility against the funder's current official guidance before submission.
AI-generated text must be reviewed and approved by G12-CHI staff.
```

---

# 21. End-to-End Data Contract

A normalized grant opportunity should approximately follow:

```json
{
  "opportunity_id": "grant_2026_001",
  "grant_title": "Example Community Health Grant",
  "funder_name": "Example Foundation",
  "description": "Community health funding opportunity",
  "source_url": "https://example.org/grants/example",
  "application_url": "https://example.org/apply/example",

  "eligibility": {
    "organization_types": ["nonprofit"],
    "sectors": ["health"],
    "geographies": ["Nigeria"],
    "beneficiaries": ["underserved communities"],
    "programs": ["community health"],
    "exclusions": []
  },

  "funding": {
    "min": 25000,
    "max": 100000,
    "currency": "USD"
  },

  "deadline": {
    "date": "2026-11-30",
    "timezone": null,
    "days_remaining": 61,
    "urgency": "Normal",
    "urgency_flag": false
  },

  "matching": {
    "hard_eligibility": "pass",
    "total_score": 86,
    "classification": "qualified",
    "score_breakdown": {
      "mission_sector_fit": 23,
      "geographic_fit": 20,
      "organization_type": 15,
      "beneficiary_fit": 9,
      "program_fit": 12,
      "funding_fit": 5,
      "experience_fit": 2
    }
  },

  "drafting": {
    "status": "drafted",
    "human_review_required": true
  },

  "traceability": {
    "source_evidence": [],
    "crawled_at": "2026-09-30T08:05:00Z"
  }
}
```

---

# 22. Organization Profile Interface

The workflow should use the approved G12-CHI profile as the organizational matching reference.

Important matching attributes include:

```json
{
  "organization_name": "G12 Community Health Initiative",
  "organization_type": "nonprofit",
  "geography": ["Nigeria", "FCT", "North-Central"],
  "mission_areas": [
    "community health",
    "health education",
    "prevention",
    "access to care"
  ],
  "beneficiaries": [
    "underserved communities",
    "adolescents and young adults",
    "women and girls",
    "people affected by or at risk of HIV",
    "low-income households",
    "community health volunteers"
  ],
  "program_areas": [
    "HIV prevention and support",
    "community health education",
    "youth health and wellbeing",
    "maternal and reproductive health education",
    "digital community health"
  ],
  "typical_project_budget_min": 25000,
  "typical_project_budget_max": 100000,
  "preferred_grant_size_min": 25000,
  "preferred_grant_size_max": 150000
}
```

The exact organizational profile remains the authoritative source for organization-specific values.

---

# 23. Node Ownership

| Workflow Component | Primary Owner | Human Decision? |
|---|---|---|
| Schedule Trigger | Technical Owner | No |
| Source Configuration | Technical Owner | Yes, for source approval |
| Firecrawl Collection | Technical Owner | No |
| AI Extraction | Technical Owner | No |
| Normalization | Technical Owner | No |
| Deduplication | Technical Owner | No |
| Hard Eligibility | Workflow rules + Grants staff review | Yes when uncertain |
| Scoring | Workflow rules | No |
| Deadline/Urgency | Workflow rules | No |
| Knowledge Retrieval | Content Owner + Technical Owner | No |
| AI Drafting | AI workflow | No |
| Draft Validation | Workflow + Content Owner | Yes |
| Weekly Shortlist | Workflow | No |
| Final Pursue/Do Not Pursue | Development/Grants Director | Yes |
| Final Application Submission | Authorized G12-CHI staff | Yes |

---

# 24. Error Handling

## 24.1 Source unavailable

If a grant source cannot be accessed:

- record the source failure;
- retain the URL;
- continue with other configured sources;
- include failure information in workflow logs.

Do not create an apparently complete grant record from missing source content.

## 24.2 Extraction failure

If AI extraction fails:

- mark extraction status as failed;
- retain the raw source content where appropriate;
- retry according to workflow configuration;
- route unresolved records to technical review.

## 24.3 Invalid deadline

If the deadline cannot be reliably parsed:

```text
deadline_status = unknown
urgency = Deadline Unknown
human_review_required = true
```

Do not guess.

## 24.4 Missing eligibility information

Unknown information should remain unknown.

Example:

```json
{
  "geography": null,
  "review_required": true
}
```

Unknown is not equivalent to eligible.

## 24.5 AI drafting failure

If vector retrieval or drafting fails:

- retain the qualified grant;
- mark draft status as failed;
- do not discard the opportunity;
- include the opportunity in the shortlist with a drafting exception.

---

# 25. Retry Strategy

Retries should be limited to transient failures.

Recommended approach:

- network/source timeout → retry;
- temporary API failure → retry;
- rate-limit response → wait/retry according to service guidance;
- malformed AI output → retry with validation;
- persistent failure → log and route to exception handling.

Avoid unlimited retries because they can create:

- duplicate records;
- unnecessary API usage;
- rate limiting;
- repeated emails.

---

# 26. Logging and Observability

Each workflow execution should capture:

- run ID;
- execution timestamp;
- source processed;
- number of grants discovered;
- number successfully extracted;
- number rejected by validation;
- duplicate count;
- hard-ineligible count;
- qualified count;
- potential-match count;
- low-fit count;
- expired count;
- drafts created;
- drafting failures;
- email delivery status.

## 26.1 Recommended audit fields

```json
{
  "run_id": "",
  "processed_at": "",
  "workflow_version": "1.0",
  "source_id": "",
  "opportunity_id": "",
  "decision": "",
  "score": 0,
  "human_review_required": false
}
```

---

# 27. Security and Privacy

## 27.1 Secrets

API credentials must not be hard-coded into:

- Code Nodes;
- prompts;
- grant records;
- GitHub repositories;
- screenshots;
- documentation examples containing real secrets.

Use n8n credential management/environment configuration.

## 27.2 Sensitive organizational information

Only approved information should be placed into the AI knowledge base.

If future versions contain confidential donor, beneficiary, employee, or financial information, access controls and data-minimization requirements must be applied.

## 27.3 External transmission

Only the information necessary for grant extraction or drafting should be sent to external AI services.

The demonstration system should preferably use fictional/demo data where possible.

---

# 28. Local/Demo Deployment

The project is designed for a local/demo environment.

Recommended conceptual stack:

```text
Docker
  |
  +-- n8n
  |
  +-- supporting database/storage as required
  |
  +-- vector store as selected
  |
  +-- AI/API credentials
```

The exact infrastructure can remain lightweight for the capstone demonstration.

The architecture should avoid introducing unnecessary services where n8n can perform the required orchestration.

---

# 29. Cost-Control Principles

Because this is a demonstration/internal nonprofit workflow:

- crawl only configured relevant sources;
- avoid repeated processing of unchanged pages;
- deduplicate before expensive AI processing where possible;
- use deterministic Code Nodes for scoring;
- use AI primarily where unstructured interpretation is required;
- retrieve only relevant knowledge for drafting;
- avoid generating drafts for clearly ineligible opportunities;
- batch weekly reporting rather than sending individual emails for every grant.

---

# 30. Human Approval Gates

## Gate 1 – Eligibility Verification

Human verifies uncertain or important eligibility conditions.

## Gate 2 – Program Fit

Program staff confirm that the grant aligns with an actual G12-CHI program.

## Gate 3 – Narrative Review

Content Owner or authorized staff reviews AI-generated text.

## Gate 4 – Pursuit Decision

Development/Grants Director decides whether to pursue the opportunity.

## Gate 5 – Final Submission

Authorized human completes and submits the final application.

---

# 31. Workflow States

Recommended opportunity states:

```text
DISCOVERED
EXTRACTED
VALIDATED
DUPLICATE
HARD_INELIGIBLE
EXPIRED
QUALIFIED
POTENTIAL_MATCH
LOW_FIT
NOT_QUALIFIED
DRAFTING
DRAFTED
DRAFT_FAILED
HUMAN_REVIEW
PURSUING
NOT_PURSUING
SUBMITTED
CLOSED
```

The automation should not move a grant to `SUBMITTED` because application submission remains outside the automated workflow.

---

# 32. Testing Hooks

Each major component should be independently testable.

## Test cases

### Test 1 – Fully qualified grant

Expected:

```text
Hard eligibility: PASS
Score: 80–100
Classification: QUALIFIED
Drafting: TRIGGERED
```

### Test 2 – Explicit organization-type exclusion

Expected:

```text
Hard eligibility: FAIL
Decision: HARD_INELIGIBLE
Drafting: NOT TRIGGERED
```

### Test 3 – Unknown geography

Expected:

```text
Geography: UNKNOWN
Human review: TRUE
```

### Test 4 – Urgent qualified grant

Expected:

```text
Score: >= 80
Days remaining: <= 14
Urgency flag: TRUE
Shortlist priority: HIGH
```

### Test 5 – Expired grant

Expected:

```text
Deadline: past
Decision: EXPIRED
Drafting: NOT TRIGGERED
```

### Test 6 – Duplicate listing

Expected:

```text
Duplicate: TRUE
New duplicate record: NOT CREATED
```

### Test 7 – AI drafting with missing information

Expected:

```text
Draft status: DRAFTED
Missing information: populated
Human review: TRUE
```

---

# 33. Acceptance Criteria

The technical architecture is considered implemented when:

1. The workflow can run from a Schedule Trigger.
2. Configured grant sources can be processed.
3. Firecrawl can supply source content.
4. The extraction stage produces structured grant data.
5. Required source evidence is retained.
6. Grant records are normalized.
7. Duplicate opportunities are identified.
8. Hard eligibility rules are applied.
9. The approved 0–100 scoring model is implemented in a Code Node.
10. Score breakdowns are visible.
11. Deadline urgency is calculated correctly.
12. Qualified and potential-match grants are routed correctly.
13. The AI Agent can retrieve approved organizational knowledge.
14. The AI Agent can create draft boilerplate sections.
15. Drafts are explicitly marked for human review.
16. Weekly shortlist output contains the required fields.
17. The Development/Grants Director receives the shortlist.
18. Workflow errors are logged.
19. API credentials are not exposed in workflow code or documentation.
20. No automated step submits a final grant application.

---

# 34. Technical Boundaries

The workflow does not:

- guarantee funding;
- guarantee funder eligibility;
- replace official funder instructions;
- make legal determinations;
- make final organizational decisions;
- submit applications autonomously;
- fabricate missing organizational information;
- replace human program review;
- replace final application proofreading.

The workflow is an internal automation and decision-support system.

---

# 35. Future Technical Enhancements

Potential future improvements include:

- persistent grant database;
- change detection on previously scanned grant pages;
- richer source monitoring;
- grant-status tracking;
- application deadline calendar integration;
- reviewer approval interface;
- versioned narrative knowledge base;
- application-specific form mapping;
- human feedback loops for score calibration;
- reporting dashboards;
- additional validation against official funder pages.

These are outside the minimum capstone implementation unless explicitly added to scope.

---

# 36. Relationship to Other Project Documents

This document should be used together with:

1. **Organization Profile** – defines G12-CHI's organizational identity and matching profile.
2. **Project Charter & Scope** – defines project boundaries and objectives.
3. **Product Requirements Document (PRD)** – defines functional and nonfunctional product requirements.
4. **Current-State & Process Analysis** – defines the business process being automated.
5. **Grant Eligibility & Scoring Specification** – defines the authoritative scoring and decision rules.
6. **Data & AI Specification** – defines detailed data, AI, retrieval, and prompt behavior.
7. **Testing, Validation & Deployment Plan** – defines implementation verification and release readiness.

The scoring specification is authoritative for numerical scoring. The PRD is authoritative for product requirements. This document is authoritative for the technical workflow design.

---

# 37. Document Control

| Field | Value |
|---|---|
| Organization | G12 Community Health Initiative |
| Project | Nonprofit Grant-Eligibility Matching & Application Pre-Filler |
| Document | Technical Architecture & Workflow Specification |
| Version | 1.0 |
| Status | Working Technical Specification |
| Primary Platform | n8n |
| Architecture | n8n-centered AI-assisted workflow |
| Owner | Technical Owner |
| Business Owner | Development/Grants Director |
| Reviewers | Program Staff, Content Owner |
| Approval Authority | Project/Organization Leadership |
| Next Document | Data & AI Specification |

---

# 38. Summary

The G12-CHI grant automation system uses n8n as the central orchestration layer.

The workflow separates automated extraction and scoring from human judgment:

```text
DISCOVER
   ↓
EXTRACT
   ↓
NORMALIZE
   ↓
VALIDATE
   ↓
DEDUPLICATE
   ↓
CHECK ELIGIBILITY
   ↓
SCORE
   ↓
CALCULATE URGENCY
   ↓
QUALIFY
   ↓
RETRIEVE APPROVED KNOWLEDGE
   ↓
DRAFT
   ↓
COMPILE SHORTLIST
   ↓
HUMAN REVIEW
   ↓
PURSUIT / FINAL APPLICATION
```

The central technical principle is:

**Automate the repetitive work, preserve evidence, make scoring deterministic, and keep final grant decisions and submissions with G12-CHI staff.**

---

# 39. Production Realized Node Architecture (36-Node Implementation)

The production system is delivered via `G12_CHI_Multi_Grant_Workflow.json`. The table below documents each operational node, its exact n8n node type, and its role across the 6 pipeline phases:

| Phase | Node Name | n8n Node Type | Version | Operational Function |
| :--- | :--- | :--- | :---: | :--- |
| **P1** | `Weekly Schedule Trigger` | `n8n-nodes-base.scheduleTrigger` | 1 | Triggers weekly Monday at 6:00 AM WAT. |
| **P1** | `Source List` | `n8n-nodes-base.set` | 3.4 | Stores 20 curated URLs (multilateral, foundation, PDF RFPs). |
| **P1** | `Split Out Sources` | `n8n-nodes-base.splitOut` | 1 | Unrolls sources array into individual stream items. |
| **P1** | `Firecrawl Scrape` | `n8n-nodes-base.httpRequest` | 4.2 | Primary crawl of seed portals and RFP landing pages into structured markdown. |
| **P1** | `Detect & Extract PDF URL` | `n8n-nodes-base.code` | 2 | Scans scraped markdown across all items for embedded `.pdf` guidelines URLs. |
| **P1** | `IF: Has Guidance PDF?` | `n8n-nodes-base.if` | 2.2 | Routes items with discovered guidance PDFs to targeted secondary PDF scraping. |
| **P1** | `Firecrawl Scrape PDF Guidance` | `n8n-nodes-base.httpRequest` | 4.2 | Calls Firecrawl (`POST /v1/scrape`) to deep scrape 20+ page PDF RFP markdown. |
| **P1** | `Merge PDF Deep Content` | `n8n-nodes-base.code` | 2 | Combines HTML portal context with PDF content; enriches target states and budget. |
| **P1** | `Resolve Portal & PDF Links` | `n8n-nodes-base.code` | 2 | Normalizes GMS links (Grantelope, Submittable) and captures support emails. |
| **P1** | `Normalize Scrape Fields` | `n8n-nodes-base.set` | 3.5 | Normalizes `source_url` and markdown payload on the HTML branch. |
| **P1** | `Remove Duplicates` | `n8n-nodes-base.removeDuplicates` | 2 | Deduplicates discovery stream by `source_url`. |
| **P1** | `Merge` | `n8n-nodes-base.merge` | 3.2 | Consolidates PDF and web scraped streams into a single continuous pipeline. |
| **P2** | `Extract Grant Fields` | `@n8n/n8n-nodes-langchain.informationExtractor` | 1.2 | Extracts 9 canonical fields without hallucination (temp: 0). |
| **P2** | `Google Gemini Chat Model` | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | 1.1 | Provides language model intelligence for deterministic extraction. |
| **P3** | `Score Against Org Profile` | `n8n-nodes-base.code` | 2 | Evaluates 30/20/20/15/10/5 weights and executes CAMA legal-status check. |
| **P3** | `Filter Score >= 60` | `n8n-nodes-base.if` | 2.2 | Gatekeeper filtering grants meeting the Review floor ($\ge 60$ pts). |
| **P4** | `Draft Application Boilerplate` | `@n8n/n8n-nodes-langchain.agent` | 1.7 | AI Agent drafting 6 standardized proposal sections (`[DRAFT — verify before use]`). |
| **P4** | `Google Gemini Chat Model1` | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | 1.1 | Powers the proposal drafting agent. |
| **P4** | `Postgres PGVector Store` | `@n8n/n8n-nodes-langchain.vectorStorePGVector` | 1.3 | RAG vector store tool exposing G12-CHI approved historical narratives. |
| **P4** | `Embeddings Google Gemini` | `@n8n/n8n-nodes-langchain.embeddingsGoogleGemini` | 1 | Generates semantic embeddings for vector retrieval. |
| **P4** | `Consolidate Weekly Drafts` | `n8n-nodes-base.code` | 2 | Resolves grant metadata by index to prevent header repetition. |
| **P4** | `Create Weekly Pre-Fill Doc` | `n8n-nodes-base.googleDocs` | 2 | Creates Google Doc in designated folder for the weekly run. |
| **P4** | `Insert Pre-Fill Content` | `n8n-nodes-base.googleDocs` | 2 | Updates the created Google Doc with complete boilerplate proposals. |
| **P5** | `Loop Node` | `n8n-nodes-base.splitInBatches` | 3 | True SplitInBatches loop (`batchSize: 1`) iterating through qualifying grants. |
| **P5** | `Format Digest Row` | `n8n-nodes-base.set` | 3.4 | Formats each opportunity into the 9 canonical weekly shortlist fields. |
| **P5** | `Aggregate Into Digest` | `n8n-nodes-base.aggregate` | 1 | Aggregates all formatted shortlist items once loop signals `done`. |
| **P5** | `Email Shortlist to Grants Contact` | `n8n-nodes-base.emailSend` | 2.1 | Dispatches responsive HTML executive digest via SMTP with custom sender name (`G12 CHI Grant Agent`). |
| **P6** | `Log Run Monitoring Stats` | `n8n-nodes-base.code` | 2 | Computes run execution statistics (scraped, scored, shortlisted, urgent). |
| **P6** | `Send Run Report to Slack (OAuth)` | `n8n-nodes-base.slack` | 2.2 | Pushes executive execution telemetry to `#grant-report-channel`. |
| **Meta** | `Sticky Notes (x7)` | `n8n-nodes-base.stickyNote` | 1 | Visual architecture documentation for Phases 1–6 on the canvas. |

---

**End of Document**
