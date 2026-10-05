# G12 Community Health Initiative (G12-CHI)

# Grant Eligibility & Scoring Specification

**Project:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Document:** Grant Eligibility & Scoring Specification  
**Version:** 1.0  
**Status:** Approved Working Draft  
**Primary Implementation:** n8n Code Node  
**Process Owner:** Development/Grants Director  
**Technical Owner:** Project Automation Team / n8n Administrator  

---

## 1. Purpose

This document defines the rules used by the G12-CHI grant-matching system to:

1. Determine whether an opportunity contains an explicit eligibility failure.
2. Measure how closely a grant opportunity matches G12-CHI.
3. Calculate a reproducible 0–100 Grant Fit Score.
4. Classify opportunities into defined qualification categories.
5. Identify opportunities requiring human review.
6. Calculate deadline urgency.
7. Provide an explainable score breakdown for each opportunity.

The scoring system is an **internal decision-support mechanism**.

A score does not constitute legal, contractual, or official eligibility confirmation by a funder.

---

# 2. Authoritative Sources

The matching process shall use the following sources of truth.

| Information | Authoritative Source |
|---|---|
| Grant eligibility | Official funder/grant source |
| Grant deadline | Official funder/grant source |
| Grant funding range | Official funder/grant source |
| Grant program requirements | Official funder/grant source |
| G12-CHI mission | Approved Organization Profile |
| G12-CHI programs | Approved Organization Profile |
| G12-CHI geography | Approved Organization Profile |
| G12-CHI beneficiaries | Approved Organization Profile |
| G12-CHI funding profile | Approved Organization Profile |
| G12-CHI previous experience | Approved Organization Profile / approved internal records |

The official grant source takes precedence when third-party grant listings conflict with the funder's own information.

---

# 3. Scoring Philosophy

The system separates three different concepts:

### A. Hard Eligibility

Can an explicit requirement immediately disqualify G12-CHI?

### B. Grant Fit

How closely does the opportunity match G12-CHI's known characteristics?

### C. Deadline Urgency

How much time remains before the application deadline?

These concepts must **not** be combined into a single undifferentiated score.

A grant can have a high fit score but still be disqualified by an explicit eligibility restriction.

A grant can have a high fit score and an urgent deadline without becoming a higher-quality organizational match.

---

# 4. Hard Eligibility Rules

Hard eligibility rules are checked before the weighted score.

## 4.1 Hard Disqualifier Conditions

An opportunity shall receive a hard eligibility failure when the official grant requirements clearly establish that G12-CHI cannot satisfy a mandatory condition.

Examples:

### Organization Type

The grant explicitly excludes nonprofits, NGOs, civil-society organizations, or the relevant organization type applicable to G12-CHI.

### Geography

The grant explicitly excludes Nigeria or the geographic area in which G12-CHI is required to operate for the grant.

### Applicant Location

The grant requires applicants to be legally based in a country or territory that excludes G12-CHI.

### Mandatory Program Restriction

The grant requires an activity or program that clearly falls outside G12-CHI's eligible operating scope.

### Mandatory Applicant Requirement

The grant requires a qualification, status, or condition that G12-CHI's approved profile clearly does not satisfy.

---

# 5. Hard Disqualifier Decision

If a hard disqualifier is confirmed:

```text
hard_disqualifier = true
qualification_status = "NOT_QUALIFIED"
```

The numerical fit score may still be calculated for analytical transparency, but it **cannot override the hard disqualifier**.

Example:

```text
Fit Score: 91/100
Hard Disqualifier: YES
Final Classification: NOT QUALIFIED
Reason: Grant explicitly excludes nonprofit organizations.
```

---

# 6. Unknown Information Rule

The system must distinguish:

- Confirmed Match
- Confirmed Mismatch
- Unknown

Unknown information must never automatically become a positive match.

For example:

```text
Geographic eligibility: UNKNOWN
```

must not be treated as:

```text
Geographic eligibility: MATCH
```

Critical unknown information should trigger human review.

---

# 7. Grant Fit Score

The Grant Fit Score shall range from:

**0 to 100 points**

The score consists of seven criteria.

| Criterion | Maximum Points |
|---|---:|
| Mission / Sector Fit | 25 |
| Geographic Fit | 20 |
| Organization-Type Eligibility | 15 |
| Beneficiary Fit | 10 |
| Program / Intervention Fit | 15 |
| Funding Fit | 10 |
| Relevant Experience Fit | 5 |
| **Total** | **100** |

---

# 8. Mission / Sector Fit — 25 Points

This criterion measures alignment between the grant's funding sector and G12-CHI's mission and program areas.

G12-CHI's approved profile focuses on improving health and wellbeing in underserved communities and includes community HIV prevention and support, community health education, youth health and wellbeing, maternal/reproductive health education, and digital community health.

## Scoring

| Match Level | Points |
|---|---:|
| Direct alignment with a core G12-CHI health/program area | 25 |
| Strongly related health/community-development area | 18 |
| Indirectly related area | 10 |
| Weak relationship | 5 |
| No identifiable relationship | 0 |

---

# 9. Geographic Fit — 20 Points

G12-CHI's approved geographic focus is Nigeria, beginning with FCT and selected North-Central communities.

## Scoring

| Match Level | Points |
|---|---:|
| Explicitly accepts G12-CHI's target geography | 20 |
| Accepts applicants nationally within Nigeria | 18 |
| Eligible region includes Nigeria | 12 |
| Geography unclear | 5 |
| Geography explicitly excludes G12-CHI's operating area | 0 + Hard Disqualifier |

---

# 10. Organization-Type Eligibility — 15 Points

This criterion measures whether the grant accepts G12-CHI's organization type.

## Scoring

| Match Level | Points |
|---|---:|
| Explicitly eligible nonprofit/NGO/civil-society organization | 15 |
| Appears compatible but requires confirmation | 8 |
| Organization type unclear | 3 |
| Explicitly excludes G12-CHI's organization type | 0 + Hard Disqualifier |

---

# 11. Beneficiary Fit — 10 Points

G12-CHI's approved beneficiary groups include:

- Underserved communities.
- Adolescents and young adults.
- Women and girls.
- People affected by or at risk of HIV.
- Low-income households.
- Community health volunteers and local leaders.

## Scoring

| Match Level | Points |
|---|---:|
| Directly targets one or more major G12-CHI beneficiary groups | 10 |
| Strongly related beneficiary population | 7 |
| General community population | 5 |
| Weak or unclear alignment | 2 |
| Explicit beneficiary mismatch | 0 |

---

# 12. Program / Intervention Fit — 15 Points

This criterion measures whether the activities funded by the grant align with G12-CHI's programs.

## Scoring

| Match Level | Points |
|---|---:|
| Directly supports one or more G12-CHI core programs | 15 |
| Closely related intervention | 10 |
| General health/community intervention | 6 |
| Weak relationship | 3 |
| No relevant alignment | 0 |

---

# 13. Funding Fit — 10 Points

The approved G12-CHI profile identifies:

- Typical project budget: USD 25,000–100,000.
- Preferred grant size: USD 25,000–150,000.

## Scoring

| Match Level | Points |
|---|---:|
| Directly fits preferred funding/project range | 10 |
| Reasonably compatible but requires adjustment | 7 |
| Substantially outside normal range but potentially usable | 4 |
| Funding information unavailable | 2 |
| Clearly incompatible funding requirement | 0 |

Funding fit is a matching criterion and does not determine whether the funder formally considers G12-CHI eligible.

---

# 14. Relevant Experience Fit — 5 Points

The criterion measures whether G12-CHI has demonstrated experience relevant to the grant.

The approved profile documents previous work including HIV prevention, youth health information, maternal health community dialogue, and integrated community health outreach.

## Scoring

| Match Level | Points |
|---|---:|
| Directly relevant previous experience | 5 |
| Related experience | 3 |
| Limited relevant evidence | 1 |
| No relevant experience identified | 0 |

---

# 15. Qualification Thresholds

After calculating the weighted score and checking for hard disqualifiers, the opportunity shall be classified as follows.

| Score | Classification | Automated Action |
|---:|---|---|
| 80–100 | Qualified | Send to AI drafting stage |
| 65–79 | Potential Match — Human Review | Send to human review |
| 50–64 | Low Fit | Do not automatically draft |
| 0–49 | Not Qualified | Exclude from active shortlist |

## Important Rule

A score of 80 or above means:

> The opportunity meets G12-CHI's internal matching criteria.

It does **not** mean:

> The funder has officially confirmed G12-CHI's eligibility.

---

# 16. Critical Review Override

A grant classified as **Qualified** shall still be routed through human review before an application is submitted.

Human review is mandatory when:

- A critical eligibility field is unknown.
- The grant contains complex eligibility conditions.
- The grant requires information not contained in the G12-CHI profile.
- The source information conflicts.
- The reviewer identifies a possible hard disqualifier.
- The grant deadline or requirements are ambiguous.

---

# 17. Deadline Urgency

Deadline urgency is calculated separately from the fit score.

## Formula

```text
Days Remaining = Grant Deadline - Current Date
```

## Classification

| Days Remaining | Urgency Status |
|---:|---|
| 0 or negative | Expired |
| 1–7 | Critical |
| 8–14 | Urgent |
| 15–30 | Upcoming |
| 31+ | Normal |
| Unknown | Deadline Unknown |

## 14-Day Rule

If:

```text
Days Remaining <= 14
```

then:

```text
urgency_flag = true
```

If:

```text
Days Remaining > 14
```

then:

```text
urgency_flag = false
```

Expired grants are never treated as active opportunities.

---

# 18. Overall Decision Logic

The n8n Code Node shall follow this sequence:

```text
START
  ↓
Extract grant criteria
  ↓
Validate required fields
  ↓
Check hard eligibility failures
  ↓
Hard failure?
  ├── YES → NOT QUALIFIED
  └── NO
       ↓
Calculate seven weighted criteria
       ↓
Calculate 0–100 Fit Score
       ↓
Apply qualification threshold
       ↓
Calculate deadline urgency
       ↓
Generate explanation
       ↓
OUTPUT
```

---

# 19. Decision Table

| Hard Disqualifier | Score | Final Classification | Drafting |
|---|---:|---|---|
| Yes | Any | Not Qualified | No |
| No | 80–100 | Qualified | Yes, after human review |
| No | 65–79 | Potential Match — Human Review | No automatic drafting |
| No | 50–64 | Low Fit | No |
| No | 0–49 | Not Qualified | No |
| Unknown critical eligibility | Any | Human Review | No automatic drafting |

---

# 20. Score Breakdown Requirement

Every processed opportunity should retain the individual criterion scores.

Example:

```text
Grant Fit Score: 86/100

Mission/Sector Fit:          25/25
Geographic Fit:              20/20
Organization Type:           15/15
Beneficiary Fit:              7/10
Program Fit:                 10/15
Funding Fit:                  7/10
Experience Fit:               2/5
                              -----
Total:                       86/100
```

The system should also provide short reasons for each criterion.

---

# 21. Evidence Requirement

Where practical, each major eligibility conclusion should retain supporting evidence from the source grant.

Example:

```text
Criterion: Geographic Fit
Result: Match
Evidence: Grant accepts organizations operating in Nigeria.
Source URL: [official grant source]
```

The system should distinguish source-derived facts from automated interpretation.

---

# 22. Example 1 — Qualified Grant

```text
Grant: Community Health Innovation Grant

Mission/Sector:       25/25
Geography:            20/20
Organization Type:    15/15
Beneficiary Fit:       10/10
Program Fit:           15/15
Funding Fit:            7/10
Experience Fit:         5/5
                      -------
Total:                97/100

Hard Disqualifier: NO
Classification: QUALIFIED
Drafting: YES
```

---

# 23. Example 2 — Human Review

```text
Grant: Youth Community Health Fund

Mission/Sector:       18/25
Geography:            20/20
Organization Type:    15/15
Beneficiary Fit:       7/10
Program Fit:           10/15
Funding Fit:            7/10
Experience Fit:         3/5
                      -------
Total:                80/100

Geographic detail: Confirmed
Applicant status: Confirmed
Additional eligibility condition: UNKNOWN

Classification: HUMAN REVIEW
Drafting: HOLD
```

Even though the score is 80, the unresolved critical condition prevents automatic progression.

---

# 24. Example 3 — Hard Disqualifier

```text
Grant: Example Commercial Innovation Grant

Fit Score: 92/100

Hard Disqualifier: YES

Reason:
"Applicants must be for-profit commercial entities."

G12-CHI:
Nonprofit / civil-society organization

Final Classification:
NOT QUALIFIED

Drafting:
NO
```

The 92/100 score does not override the explicit eligibility failure.

---

# 25. Example 4 — Urgent Qualified Grant

```text
Grant Fit Score: 84/100
Classification: QUALIFIED

Deadline: 12 days
Urgency: URGENT
Urgency Flag: TRUE

Drafting:
Eligible for AI-assisted drafting

Human Review:
Required
```

Urgency does not change the fit score.

---

# 26. Data Output Contract

The scoring component should produce structured output similar to:

```json
{
  "grant_id": "GRANT-001",
  "fit_score": 84,
  "classification": "QUALIFIED",
  "hard_disqualifier": false,
  "hard_disqualifier_reason": null,
  "score_breakdown": {
    "mission_sector": 25,
    "geography": 20,
    "organization_type": 15,
    "beneficiary_fit": 7,
    "program_fit": 10,
    "funding_fit": 5,
    "experience_fit": 2
  },
  "deadline": "YYYY-MM-DD",
  "days_remaining": 12,
  "urgency_status": "URGENT",
  "urgency_flag": true,
  "human_review_required": true,
  "drafting_eligible": true,
  "evidence": []
}
```

---

# 27. Validation Rules

Before a score is accepted:

1. All seven scoring categories must have valid numeric values.
2. No category may exceed its maximum weight.
3. The total must equal the sum of the seven categories.
4. Total score must be between 0 and 100.
5. A hard disqualifier must override the final classification.
6. Negative days may only represent expired deadlines.
7. Unknown critical eligibility information must trigger review.
8. The system must not create unsupported eligibility claims.

---

# 28. Scoring Governance

The scoring model should not be changed directly inside an operational workflow without review.

Any change to:

- Criterion weights.
- Thresholds.
- Hard disqualifier rules.
- Urgency rules.
- G12-CHI profile inputs.

should be documented and approved by the Process Owner.

The Technical Owner is responsible for implementing approved changes in n8n.

---

# 29. Review and Calibration

After testing the workflow with sample opportunities, G12-CHI should review whether:

- Scores are consistent.
- Criteria are understandable.
- Thresholds produce useful shortlists.
- Hard disqualifiers are correctly detected.
- Human reviewers receive enough evidence.

The scoring model may be refined after testing, but changes should be versioned and documented.

---

# 30. Ownership

| Responsibility | Owner |
|---|---|
| Define organizational eligibility priorities | Development/Grants Director |
| Approve scoring criteria | Development/Grants Director |
| Maintain organization profile | Content Owner |
| Implement scoring logic | Technical Owner |
| Validate workflow outputs | Development/Grants Director |
| Review ambiguous opportunities | Development/Grants Director |
| Approve final grant pursuit | Authorized G12-CHI leadership |
| Submit final application | Authorized human user |

---

# 31. Success Criteria

The scoring component is successful when:

- Every processed grant receives a reproducible score.
- Scores range from 0–100.
- Every score contains a criterion-level breakdown.
- Hard eligibility failures override numerical scores.
- Unknown critical information triggers human review.
- 80–100 opportunities are classified as Qualified unless a hard disqualifier exists.
- 65–79 opportunities are classified as Potential Match — Human Review.
- 50–64 opportunities are classified as Low Fit.
- 0–49 opportunities are classified as Not Qualified.
- Deadlines within 14 days are flagged.
- Expired opportunities are identified.
- The same input produces the same deterministic score.

---

# 32. Relationship to the n8n Workflow

This specification will later be translated into the n8n workflow approximately as:

```text
AI Grant Extraction
        ↓
Normalize Grant Data
        ↓
Hard Eligibility Check
        ↓
Code Node:
Calculate 7 Criteria
        ↓
Code Node:
Calculate Total Score
        ↓
Code Node:
Apply Threshold
        ↓
Code Node:
Calculate Deadline Urgency
        ↓
IF / Switch Node:
Classification
        ↓
Qualified → AI Drafting
Review → Human Review
Low/Not Qualified → Store / Exclude
```

---

# 33. Document Control

| Field | Value |
|---|---|
| Organization | G12 Community Health Initiative (G12-CHI) |
| Project | Grant-Eligibility Matching & Application Pre-Filler |
| Document | Grant Eligibility & Scoring Specification |
| Version | 1.0 |
| Status | Approved Working Draft |
| Primary Implementation | n8n Code Node |
| Process Owner | Development/Grants Director |
| Technical Owner | Project Automation Team / n8n Administrator |
| Previous Document | Current-State & Process Analysis |
| Next Document | Technical Architecture & Workflow Specification |

---

**End of Document**
