# G12 Community Health Initiative (G12-CHI)
# Data & AI Specification

**Project:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Document:** Data & AI Specification  
**Version:** 1.0  
**Status:** Working Technical Specification  
**Primary Platform:** n8n  
**Deployment Model:** Local/demo environment  
**AI Role:** Extraction, knowledge retrieval, drafting, and decision-support assistance  
**Decision Authority:** G12-CHI human staff

---

# 1. Purpose

This document defines how data and AI are used within the G12-CHI Grant-Eligibility Matching & Application Pre-Filler.

It establishes:

- the core data structures;
- the organizational profile used for matching;
- grant-opportunity data;
- extraction rules;
- normalization rules;
- AI prompts;
- vector-store knowledge-base structure;
- retrieval rules;
- drafting rules;
- validation;
- confidence and uncertainty handling;
- hallucination controls;
- source traceability;
- AI governance.

The central principle is:

> **AI interprets and drafts; deterministic rules calculate eligibility and scores; humans make final decisions.**

---

# 2. AI Scope

AI is permitted to perform the following tasks:

1. Extract structured information from unstructured grant pages.
2. Identify potential eligibility requirements from source text.
3. Normalize natural-language descriptions into standardized fields.
4. Retrieve relevant approved G12-CHI organizational narratives.
5. Generate first drafts of standard application sections.
6. Summarize grant opportunities for human review.
7. Identify missing information requiring human attention.

AI must not:

- make the final grant pursuit decision;
- override hard eligibility rules;
- calculate the official numerical score;
- invent organizational facts;
- invent grant requirements;
- fabricate evidence;
- submit grant applications;
- represent an AI-generated statement as human-approved.

---

# 3. Source-of-Truth Hierarchy

When information conflicts, the following hierarchy applies.

## 3.1 Grant eligibility

1. Current official funder/grant guidance.
2. Current official grant application page.
3. Current official grant documentation.
4. Trusted listing/database source.
5. AI extraction.

AI extraction is therefore an interpretation of source material, not the authoritative source itself.

## 3.2 G12-CHI organizational information

1. Approved current Organization Profile.
2. Approved organizational records.
3. Approved historical project narratives.
4. Approved funding/project records.
5. AI-generated draft.

AI-generated text is never authoritative organizational evidence.

## 3.3 Scoring

The **Grant Eligibility & Scoring Specification** is authoritative for numerical scoring.

The AI does not determine the score.

---

# 4. Core Data Domains

The system should conceptually manage the following data domains:

```text
Organization
    |
    +-- Mission
    +-- Geography
    +-- Beneficiaries
    +-- Programs
    +-- Experience
    +-- Funding Profile
    +-- Approved Narratives

Grant Opportunity
    |
    +-- Funder
    +-- Eligibility
    +-- Geography
    +-- Funding
    +-- Deadline
    +-- Evidence
    +-- Source

Matching Result
    |
    +-- Hard Eligibility
    +-- Score
    +-- Score Breakdown
    +-- Classification
    +-- Review Flags

AI Draft
    |
    +-- Requested Section
    +-- Retrieved Sources
    +-- Draft Text
    +-- Missing Information
    +-- Review Status
```

---

# 5. G12-CHI Organizational Profile Data

The matching engine requires a structured representation of the approved organization profile.

## 5.1 Core organization record

```json
{
  "organization_name": "G12 Community Health Initiative",
  "short_name": "G12-CHI",
  "organization_type": "nonprofit",
  "legal_structure": "Incorporated Trustees",
  "country": "Nigeria",
  "primary_location": "Abuja, Nigeria",
  "geographic_focus": [
    "Nigeria",
    "Federal Capital Territory",
    "North-Central Nigeria"
  ]
}
```

## 5.2 Mission data

```json
{
  "mission_areas": [
    "health education",
    "prevention",
    "community health",
    "access to care",
    "community-based support",
    "referral pathways"
  ]
}
```

## 5.3 Program data

```json
{
  "programs": [
    {
      "name": "Community HIV Prevention & Support",
      "sector": "HIV/community health"
    },
    {
      "name": "Community Health Education",
      "sector": "health education"
    },
    {
      "name": "Youth Health & Wellbeing",
      "sector": "youth health"
    },
    {
      "name": "Maternal & Reproductive Health Education",
      "sector": "maternal/reproductive health"
    },
    {
      "name": "Digital Community Health",
      "sector": "digital/community health"
    }
  ]
}
```

## 5.4 Beneficiary data

```json
{
  "beneficiaries": [
    "underserved communities",
    "adolescents and young adults",
    "women and girls",
    "people affected by or at risk of HIV",
    "low-income households",
    "community health volunteers",
    "local leaders"
  ]
}
```

## 5.5 Funding profile

```json
{
  "annual_operating_budget_usd": 180000,
  "typical_project_budget_usd": {
    "min": 25000,
    "max": 100000
  },
  "preferred_grant_size_usd": {
    "min": 25000,
    "max": 150000
  }
}
```

These values should be sourced from the approved Organization Profile and updated only through the appropriate organizational content-control process.

---

# 6. Grant Opportunity Schema

Each grant opportunity should be represented using a normalized structure.

```json
{
  "opportunity_id": "",
  "grant_title": "",
  "funder_name": "",
  "description": "",

  "source": {
    "source_id": "",
    "source_name": "",
    "source_url": "",
    "application_url": "",
    "crawled_at": ""
  },

  "eligibility": {
    "organization_types": [],
    "sectors": [],
    "geographies": [],
    "beneficiaries": [],
    "programs": [],
    "requirements": [],
    "exclusions": []
  },

  "funding": {
    "minimum": null,
    "maximum": null,
    "currency": null
  },

  "deadline": {
    "raw_value": "",
    "normalized_date": null,
    "timezone": null,
    "status": ""
  },

  "evidence": [],

  "matching": {
    "hard_eligibility": null,
    "total_score": null,
    "classification": null,
    "review_required": false
  },

  "drafting": {
    "status": "not_started",
    "human_review_required": true
  }
}
```

---

# 7. Extraction Data Model

The AI extraction stage should return structured information rather than prose.

## 7.1 Required fields

| Field | Type | Required |
|---|---|---|
| grant_title | string | Yes |
| funder_name | string | Yes where available |
| grant_description | string | Recommended |
| organization_types | array | Yes if stated |
| sectors | array | Yes if stated |
| geographies | array | Yes if stated |
| beneficiaries | array | If stated |
| programs | array | If stated |
| funding_min | number/null | If stated |
| funding_max | number/null | If stated |
| currency | string/null | If stated |
| deadline | string/null | If stated |
| application_url | string/null | If available |
| eligibility_requirements | array | Recommended |
| exclusions | array | If stated |
| source_evidence | array | Yes |
| source_url | string | Yes |

---

# 8. AI Extraction Rules

The extraction AI must follow these rules.

## Rule 1 — No invention

If the source does not state something, do not create it.

Bad:

```text
Nigeria is eligible.
```

when the source only says:

```text
Organizations in selected African countries may apply.
```

Correct:

```text
eligible_geography = "selected African countries"
```

and flag for verification.

## Rule 2 — Preserve ambiguity

If the source says:

```text
Priority may be given to...
```

the AI must not convert this into:

```text
Required eligibility:
```

The distinction between eligibility and preference must be preserved.

## Rule 3 — Preserve exclusions

Statements such as:

- for-profit organizations are not eligible;
- individuals are not eligible;
- projects outside specified countries are not eligible;

must be captured explicitly.

## Rule 4 — Preserve source evidence

Important extracted fields should have supporting source evidence.

---

# 9. AI Extraction Prompt

Recommended extraction prompt:

```text
ROLE

You are a structured grant-information extraction assistant for G12 Community Health Initiative (G12-CHI).

TASK

Read the supplied grant source content and extract the opportunity into the required JSON schema.

SOURCE DISCIPLINE

Use only the supplied source content.

Do not use general knowledge to fill missing information.

RULES

1. Do not invent facts.
2. Use null when a single-value field is not stated.
3. Use an empty array when a list field is not stated.
4. Preserve explicit exclusions.
5. Distinguish eligibility requirements from preferences or priorities.
6. Preserve geographic restrictions exactly enough to support later human verification.
7. Preserve organization-type restrictions.
8. Extract funding minimum, maximum, and currency separately.
9. Extract the deadline exactly as stated before normalization.
10. Do not decide whether G12-CHI qualifies.
11. Do not calculate a score.
12. Provide evidence for important extracted eligibility fields.
13. Preserve the source URL.

OUTPUT

Return only the defined structured JSON object.
```

---

# 10. Evidence Object

Evidence should be stored in a structured form.

```json
{
  "field": "eligibility.geographies",
  "evidence_text": "Eligible applicants must operate in Nigeria.",
  "source_url": "https://example.org/grant",
  "confidence": "high"
}
```

## 10.1 Evidence confidence

Confidence describes the extraction quality, not whether the grant is actually suitable.

Recommended values:

```text
high
medium
low
unknown
```

## 10.2 Confidence rules

### High

The requirement is explicit and unambiguous.

### Medium

The information is reasonably clear but requires contextual interpretation.

### Low

The wording is vague or incomplete.

### Unknown

The information cannot be reliably determined.

A high extraction confidence does not replace human verification of critical eligibility.

---

# 11. Normalization Rules

Normalization makes extracted information usable by deterministic workflow nodes.

## 11.1 Organization types

Possible variants:

```text
nonprofit
non-profit
NGO
charity
civil society organization
CSO
```

The normalized representation should preserve the original value while mapping it to an internal category.

Example:

```json
{
  "raw": "registered non-governmental organization",
  "normalized": "nonprofit"
}
```

## 11.2 Geography

Do not automatically assume geographic equivalence when the distinction affects eligibility.

For example:

```text
Nigeria
West Africa
Africa
Sub-Saharan Africa
```

should remain distinguishable.

## 11.3 Funding

Normalize numeric values while retaining the original text.

```json
{
  "raw": "$25,000 to $100,000",
  "minimum": 25000,
  "maximum": 100000,
  "currency": "USD"
}
```

## 11.4 Deadline

Store both:

- original deadline text;
- normalized deadline.

Example:

```json
{
  "raw": "Applications close November 30, 2026 at 5:00 PM WAT",
  "normalized_date": "2026-11-30T17:00:00+01:00"
}
```

If timezone is not clear, preserve the raw value and flag for human review.

---

# 12. Deterministic Matching Data

The scoring engine should consume normalized data rather than raw AI output.

Example:

```json
{
  "organization_profile": {
    "type": "nonprofit",
    "geographies": ["Nigeria", "FCT", "North-Central"],
    "mission_areas": ["community health", "prevention", "health education"],
    "beneficiaries": ["underserved communities", "youth", "women and girls"],
    "programs": ["HIV prevention", "community health education"]
  },

  "grant_profile": {
    "organization_types": ["nonprofit"],
    "geographies": ["Nigeria"],
    "sectors": ["community health"],
    "beneficiaries": ["underserved communities"],
    "programs": ["health education"]
  }
}
```

The Code Node then applies the approved scoring rules.

---

# 13. Scoring Data Contract

The AI must not return the official score.

The scoring Code Node produces:

```json
{
  "score": 86,
  "score_breakdown": {
    "mission_sector_fit": 23,
    "geographic_fit": 20,
    "organization_type_fit": 15,
    "beneficiary_fit": 9,
    "program_intervention_fit": 12,
    "funding_fit": 5,
    "relevant_experience_fit": 2
  },
  "classification": "qualified"
}
```

The exact point logic is defined in the **Grant Eligibility & Scoring Specification**.

---

# 14. Unknown Information

Unknown information must be explicitly represented.

Recommended representation:

```json
{
  "value": null,
  "status": "unknown",
  "review_required": true
}
```

Do not convert:

```text
unknown
```

into:

```text
false
```

or:

```text
eligible
```

unless a separate deterministic rule explicitly permits that interpretation.

---

# 15. Critical Unknowns

Certain unknowns can materially affect the decision.

Examples:

- organization-type requirement;
- geographic eligibility;
- mandatory beneficiary restriction;
- deadline;
- required registration status;
- mandatory program requirement.

If a critical eligibility field is unknown:

```text
human_review_required = true
```

The opportunity should not automatically proceed as fully qualified solely because its numerical fit score is high.

---

# 16. Vector-Store Knowledge Base

## 16.1 Purpose

The vector store contains approved G12-CHI content used to help the AI draft grant application sections.

It is a retrieval source, not the organizational master database.

## 16.2 Recommended document categories

```text
organization_profile
mission
vision
program_description
beneficiary_profile
project_history
funding_history
impact_narrative
approved_boilerplate
organizational_capacity
```

---

# 17. Knowledge-Base Metadata

Every knowledge document/chunk should carry metadata.

Example:

```json
{
  "document_id": "mission_001",
  "document_type": "mission",
  "title": "G12-CHI Mission",
  "version": "1.0",
  "status": "approved",
  "owner": "Content Owner",
  "effective_date": "2026-09-01",
  "source": "G12-CHI Organization Profile"
}
```

## 17.1 Required status

Only content marked:

```text
approved
```

should normally be available for grant drafting.

Possible statuses:

```text
draft
approved
archived
superseded
```

---

# 18. Knowledge Chunking

Large documents should be broken into meaningful chunks rather than arbitrary fragments.

Recommended chunk boundaries:

- mission;
- vision;
- individual program;
- individual project;
- funding example;
- beneficiary description;
- organizational history;
- impact statement.

Each chunk should preserve enough context to remain meaningful when retrieved independently.

---

# 19. Retrieval Strategy

The AI Agent should retrieve content based on the grant and requested application section.

Example:

```text
Grant sector:
community health

Grant beneficiary:
underserved communities

Requested section:
Relevant Organizational Experience
```

Retrieval query:

```text
Find approved G12-CHI project and organizational experience narratives
related to community health, underserved communities, prevention,
health education, and access to care.
```

---

# 20. Retrieval Rules

## Rule 1

Retrieve only approved content.

## Rule 2

Prefer directly relevant program/project narratives.

## Rule 3

Do not retrieve unrelated organizational information simply because it is available.

## Rule 4

If retrieval returns insufficient evidence, do not invent content.

## Rule 5

Record the knowledge-document IDs used to produce the draft.

---

# 21. Drafting Inputs

The AI drafting stage receives:

```text
Grant opportunity
+
Verified eligibility/matching context
+
Requested application section
+
Retrieved approved G12-CHI knowledge
```

It should not rely on hidden assumptions.

---

# 22. Drafting Output Schema

```json
{
  "opportunity_id": "",
  "section": "organization_history",
  "draft_text": "",
  "knowledge_sources": [],
  "grant_context_used": [],
  "missing_information": [],
  "unsupported_claims_detected": [],
  "human_review_required": true,
  "status": "draft"
}
```

---

# 23. AI Drafting Prompt

Recommended system instruction:

```text
ROLE

You are an internal grant-writing assistant for G12 Community Health Initiative (G12-CHI).

OBJECTIVE

Prepare a first draft of the requested grant-application section using only approved G12-CHI knowledge and verified grant information.

SOURCE RULE

The retrieved G12-CHI knowledge is the authoritative source for organizational facts.

Do not invent information that is not supported by the retrieved content.

RULES

1. Use only approved retrieved organizational content for organizational claims.
2. Use only verified grant information for grant-specific claims.
3. Do not invent statistics.
4. Do not invent project outcomes.
5. Do not invent funders.
6. Do not invent partnerships.
7. Do not invent staff qualifications.
8. Do not invent registration details.
9. Do not invent budgets.
10. Do not claim an opportunity is eligible unless the workflow provides that result.
11. If information is missing, write [HUMAN INPUT REQUIRED].
12. Preserve the factual meaning of approved narratives.
13. Adapt language to the grant context without creating unsupported claims.
14. Keep the output professional and concise.
15. Mark the result as a draft for human review.

OUTPUT

Return:
- draft text;
- source IDs;
- missing information;
- review status.
```

---

# 24. Section-Specific Drafting

The same knowledge base can support different application sections.

## Organization History

Retrieve:

- organizational history;
- founding information;
- geographic focus;
- development milestones.

## Mission Statement

Retrieve:

- approved mission;
- vision;
- core purpose.

## Relevant Experience

Retrieve:

- past projects;
- related program areas;
- relevant funding/project experience.

## Program Description

Retrieve:

- approved program descriptions;
- target beneficiaries;
- intervention model.

The AI should not combine unrelated historical information merely to make a draft appear stronger.

---

# 25. Hallucination Controls

The following controls should be implemented.

## Control 1 — Retrieval grounding

Drafts must use retrieved approved content.

## Control 2 — Source IDs

Every generated section should retain the IDs of the knowledge chunks used.

## Control 3 — Missing-information markers

Unknown information should become:

```text
[HUMAN INPUT REQUIRED]
```

rather than invented text.

## Control 4 — Human review

Every AI-generated draft remains:

```text
draft_for_human_review
```

until explicitly approved.

## Control 5 — Evidence comparison

Where practical, the workflow should compare generated claims against retrieved source content before presenting the draft.

---

# 26. Unsupported Claim Detection

A validation step should identify suspicious statements.

Examples:

```text
"served 10,000 beneficiaries"
"raised $500,000"
"partnered with UNICEF"
"achieved a 95% retention rate"
```

If these facts are not supported by retrieved knowledge, they should be flagged.

Suggested output:

```json
{
  "unsupported_claims_detected": [
    "The organization served 10,000 beneficiaries."
  ],
  "human_review_required": true
}
```

The system should not silently remove evidence or replace it with fabricated information.

---

# 27. AI Output Validation

Before a draft is included in the shortlist:

### Validate that:

- required section exists;
- draft is not empty;
- source IDs are present;
- missing information is identified;
- unsupported claims are not unresolved;
- human-review flag is present.

Example:

```json
{
  "valid": true,
  "draft_status": "draft_for_human_review",
  "human_review_required": true
}
```

---

# 28. Grant Summary Generation

AI may generate a concise human-readable grant summary.

Example:

```text
Grant:
Community Health Grant

Why it may fit:
The opportunity supports community health initiatives in Nigeria,
which overlaps with G12-CHI's health education and prevention programs.

Important verification:
Confirm whether Incorporated Trustees are accepted under the
organization-type requirement.
```

The summary should distinguish:

- source-stated requirements;
- workflow-derived matching;
- human verification requirements.

---

# 29. AI Summary Prompt

```text
Summarize this grant opportunity for a G12-CHI grants reviewer.

Include:
1. Grant purpose.
2. Eligible organization types.
3. Geographic eligibility.
4. Relevant program areas.
5. Funding range.
6. Deadline.
7. Important exclusions.
8. Why the workflow identified a potential fit.
9. Items requiring human verification.

Do not invent information.

Clearly distinguish source-stated requirements from workflow analysis.
```

---

# 30. Prompt Versioning

Prompts should be version-controlled.

Example:

```text
grant_extraction_v1
grant_drafting_v1
grant_summary_v1
unsupported_claim_check_v1
```

When a prompt changes materially:

1. increment its version;
2. record the change;
3. test against known examples;
4. compare outputs where necessary.

---

# 31. AI Configuration Record

For reproducibility, record:

```json
{
  "prompt_version": "grant_extraction_v1",
  "model": "configured_ai_model",
  "temperature": "configured_value",
  "workflow_version": "1.0",
  "executed_at": "",
  "source_id": ""
}
```

The exact model/provider can be configured for the local demonstration environment.

---

# 32. Data Quality Rules

The workflow should detect:

- missing grant title;
- missing source URL;
- malformed funding values;
- impossible dates;
- duplicate records;
- conflicting deadline values;
- unsupported eligibility interpretations;
- empty AI outputs;
- missing knowledge sources.

Records failing essential validation should be flagged rather than silently passed downstream.

---

# 33. Data Lineage

Each final shortlist item should be traceable through:

```text
Shortlist Item
      ↓
Matching Result
      ↓
Normalized Grant Record
      ↓
AI Extraction
      ↓
Firecrawl Content
      ↓
Original Source URL
```

For drafted content:

```text
Draft
  ↓
Retrieved Knowledge Chunks
  ↓
Approved G12-CHI Documents
```

This creates two distinct evidence chains.

---

# 34. Data Retention Concept

For the demonstration:

Retain enough information to reproduce:

- what was discovered;
- where it came from;
- what was extracted;
- how it was scored;
- what was drafted;
- which knowledge sources were used.

The exact production retention period is outside the current capstone scope and should be defined before a real deployment.

---

# 35. AI Failure Modes

| Failure | Example | Required Response |
|---|---|---|
| Hallucination | Invented eligibility | Flag/reject |
| Missing extraction | Deadline omitted | Human review |
| Wrong normalization | Africa → Nigeria | Preserve uncertainty |
| Overinterpretation | Preference treated as requirement | Flag |
| Unsupported draft claim | Invented impact figure | Reject/flag |
| Retrieval failure | No relevant narrative | Human input required |
| Prompt failure | Invalid JSON | Retry/exception |
| Outdated knowledge | Superseded narrative | Use approved current version |
| Conflicting sources | Different deadlines | Human verification |

---

# 36. Human Review Flags

Recommended flags:

```json
{
  "eligibility_review": false,
  "deadline_review": false,
  "program_fit_review": false,
  "draft_review": true,
  "missing_information": false,
  "source_conflict": false
}
```

The workflow can use these flags to determine whether a grant requires additional attention.

---

# 37. AI Decision Boundaries

The following boundary must remain explicit:

```text
AI EXTRACTION
      |
      v
STRUCTURED DATA
      |
      v
DETERMINISTIC RULES
      |
      v
MATCH / SCORE
      |
      v
AI RETRIEVAL + DRAFTING
      |
      v
HUMAN DECISION
```

AI should not be placed between the scoring rules and the final decision as an autonomous decision-maker.

---

# 38. Knowledge Base Governance

The Content Owner is responsible for ensuring that approved organizational narratives are:

- accurate;
- current;
- relevant;
- appropriately versioned;
- clearly marked as approved or archived.

When an organizational fact changes:

1. update the authoritative organizational source;
2. update the corresponding knowledge-base content;
3. archive/supersede outdated content;
4. test future retrieval.

---

# 39. Data Governance Roles

| Data/AI Area | Owner |
|---|---|
| Organization profile | Organization/Content Owner |
| Grant source configuration | Technical Owner |
| Extracted grant data | Workflow |
| Eligibility rules | Grants/Program leadership |
| Scoring rules | Project/Grants leadership |
| Approved narratives | Content Owner |
| Vector store | Technical + Content Owner |
| AI prompts | Technical Owner |
| Final draft approval | Development/Grants Director |
| Final application | Authorized human staff |

---

# 40. Example End-to-End AI/Data Flow

```text
GRANT PAGE
    |
    v
Firecrawl
    |
    v
RAW SOURCE CONTENT
    |
    v
AI EXTRACTION
    |
    +--> grant title
    +--> funder
    +--> geography
    +--> sector
    +--> organization type
    +--> funding
    +--> deadline
    +--> evidence
    |
    v
NORMALIZED GRANT DATA
    |
    v
DETERMINISTIC MATCHING
    |
    +--> hard eligibility
    +--> 0-100 score
    +--> urgency
    |
    v
QUALIFIED / REVIEW
    |
    v
VECTOR STORE RETRIEVAL
    |
    +--> mission
    +--> history
    +--> programs
    +--> relevant projects
    |
    v
AI DRAFT
    |
    v
VALIDATION
    |
    v
HUMAN REVIEW
```

---

# 41. Example Qualified Opportunity

Input:

```json
{
  "organization_types": ["nonprofit"],
  "geographies": ["Nigeria"],
  "sectors": ["community health"],
  "beneficiaries": ["underserved communities"],
  "funding_max": 100000
}
```

G12-CHI profile:

```json
{
  "type": "nonprofit",
  "geographies": ["Nigeria"],
  "mission": ["community health"],
  "beneficiaries": ["underserved communities"],
  "preferred_grant_max": 150000
}
```

Result:

```text
Hard eligibility: PASS
Fit score: calculated by Code Node
Deadline: calculated separately
Drafting: eligible to proceed if classification is Qualified
Human review: REQUIRED
```

The example demonstrates the data flow without replacing the approved scoring specification.

---

# 42. Example Unknown Eligibility

Input:

```json
{
  "organization_types": null,
  "geographies": ["Africa"],
  "deadline": "2026-11-30"
}
```

Result:

```text
Organization type: UNKNOWN
Geography: BROAD / REQUIRES VERIFICATION
Human review: TRUE
```

The system must not infer that G12-CHI qualifies simply because Africa includes Nigeria.

---

# 43. Example AI Draft

Retrieved approved content:

```text
G12-CHI works to improve health and wellbeing in underserved
communities through health education, prevention services,
community-based support and referral pathways.
```

Grant context:

```text
The funder supports community health education.
```

Acceptable draft:

```text
G12 Community Health Initiative works to improve health and
wellbeing in underserved communities through health education,
prevention services, community-based support and referral
pathways. These areas align with the organization's focus on
community-based health education and prevention.
```

The AI should not add unsupported claims such as:

```text
G12-CHI has successfully reached 50,000 people.
```

unless that fact exists in approved source material.

---

# 44. Security Controls for AI Data

The system should:

- keep API keys in credentials/environment configuration;
- avoid putting secrets in prompts;
- avoid placing confidential data into public grant records;
- minimize data sent to external AI services;
- avoid using real beneficiary-level information for the demonstration;
- restrict knowledge-base editing to authorized users.

---

# 45. Testing Requirements

AI/data testing should include:

## Extraction tests

- clear eligibility;
- ambiguous eligibility;
- missing deadline;
- multiple deadlines;
- explicit exclusions;
- funding range;
- no funding range.

## Retrieval tests

- exact relevant narrative;
- multiple relevant narratives;
- irrelevant narratives;
- outdated/superseded narrative;
- no matching narrative.

## Drafting tests

- supported facts;
- missing facts;
- conflicting information;
- unsupported numerical claims;
- grant-specific adaptation.

## Validation tests

- malformed JSON;
- empty response;
- missing evidence;
- missing source IDs;
- unsupported claims.

---

# 46. AI Evaluation Metrics

The demonstration should track qualitative and quantitative AI quality indicators where practical.

Recommended metrics:

### Extraction completeness

Percentage of required fields successfully extracted.

### Evidence coverage

Percentage of important extracted fields with source evidence.

### Unsupported-claim rate

Percentage of generated draft claims not supported by retrieved knowledge.

### Draft review rate

Percentage of drafts requiring human correction.

### Retrieval relevance

Percentage of retrieved knowledge chunks judged relevant by a reviewer.

### JSON validity

Percentage of AI extraction responses that conform to the expected schema without repair.

These metrics are evaluation measures, not grant-selection scores.

---

# 47. Acceptance Criteria

The Data & AI layer is acceptable when:

1. Grant pages can be transformed into the defined structured schema.
2. Missing information remains explicitly unknown.
3. Source evidence is retained.
4. Eligibility extraction distinguishes requirements from preferences.
5. Normalized data can be consumed by deterministic matching logic.
6. AI does not calculate the official score.
7. Approved organizational knowledge can be retrieved.
8. Drafts contain source references.
9. Missing organizational information is clearly flagged.
10. Unsupported claims can be detected or routed for review.
11. AI-generated content is always marked for human review.
12. Prompt versions can be identified.
13. Superseded organizational content can be excluded.
14. The system preserves data lineage from source to shortlist.
15. No AI component can submit a grant application.

---

# 48. Document Control

| Field | Value |
|---|---|
| Organization | G12 Community Health Initiative |
| Project | Nonprofit Grant-Eligibility Matching & Application Pre-Filler |
| Document | Data & AI Specification |
| Version | 2.0 (Final Delivery Standard) |
| Status | Verified & Production Approved |
| Primary Platform | n8n |
| AI Role | Extraction, retrieval, drafting |
| Decision Authority | G12-CHI human staff |
| Technical Owner | Project Technical Owner |
| Content Owner | G12-CHI Content Owner |
| Business Owner | Development/Grants Director |
| Next Document | Testing, Validation & Deployment Plan |

---

# 49. Summary

The G12-CHI system uses AI selectively.

AI is responsible for understanding unstructured grant information and helping prepare draft content from approved organizational knowledge.

Deterministic workflow rules remain responsible for:

- hard eligibility;
- numerical scoring;
- deadline calculations;
- urgency classification;
- routing.

Humans remain responsible for:

- verification;
- program-fit judgment;
- approving narratives;
- deciding whether to pursue a grant;
- final application submission.

The resulting operating model is:

```text
SOURCE
  ↓
AI EXTRACTION
  ↓
NORMALIZED DATA
  ↓
DETERMINISTIC ELIGIBILITY + SCORING
  ↓
AI KNOWLEDGE RETRIEVAL
  ↓
AI DRAFTING
  ↓
VALIDATION
  ↓
HUMAN REVIEW
  ↓
FINAL HUMAN DECISION
```

**The AI system supports G12-CHI staff; it does not replace their accountability for grant decisions or application submissions.**
