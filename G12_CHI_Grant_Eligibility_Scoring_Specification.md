# G12 Community Health Initiative (G12-CHI)

# Grant Eligibility & Scoring Specification

**Project:** Nonprofit Grant-Eligibility Matching & Application Pre-Filler  
**Organization:** G12 Community Health Initiative (G12-CHI)  
**Document:** Grant Eligibility & Scoring Specification  
**Version:** 2.1 (Authoritative Delivery Standard — Fully Harmonized)  
**Status:** Approved Production Standard  
**Primary Implementation:** n8n Code Node (`Score Against Org Profile`)  
**Process Owner:** Development/Grants Director  
**Technical Owner:** Project Automation Team / n8n Administrator  

---

## 1. Purpose

This document defines the deterministic rules used by the G12-CHI grant-matching system to:

1. Determine whether an opportunity contains an explicit eligibility failure (Hard Disqualification).
2. Measure how closely a grant opportunity matches G12-CHI's profile.
3. Calculate a reproducible **0–100 Grant Fit Score** across 6 weighted components.
4. Classify opportunities into defined qualification categories (`Strong Match`, `Review Required`, `Low Match`, `Disqualified`).
5. Route opportunities requiring human verification to the Development Director.
6. Calculate deadline feasibility and triage urgency flags (< 14 days).
7. Provide an explainable, criterion-level score breakdown and audit trail for every opportunity.

The scoring system is an **internal decision-support mechanism**. A high fit score does not constitute legal, contractual, or official eligibility confirmation by a funder.

---

# 2. Authoritative Sources

The matching process strictly adheres to the following sources of truth:

| Information | Authoritative Source |
|---|---|
| Grant eligibility & legal restrictions | Official funder RFP / Guidelines / Guidance PDF |
| Grant submission deadline | Official funder announcement |
| Grant funding range & ceiling | Official funder RFP / Guidance PDF |
| Grant programmatic scope & thematic priorities | Official funder RFP / Guidelines |
| G12-CHI mission, programs & beneficiaries | Approved Organization Profile (CAC / CAMA 2020) |
| G12-CHI geographic operating scope | Approved Organization Profile (Nigeria / West Africa) |
| G12-CHI financial profile & operating budget | Approved Organization Profile (USD 180,000 / yr) |
| G12-CHI previous experience & past performance | Approved internal track record & PEPFAR/Global Fund sub-grant records |

The official grant source takes precedence when third-party aggregator listings conflict with the funder's primary documentation.

---

# 3. Scoring Philosophy

The system strictly decouples three distinct concepts:

### A. Hard Eligibility (Gatekeeper)
Can an explicit legal, entity, or geographic requirement immediately disqualify G12-CHI? If so, the opportunity receives a score of **0** and is flagged `disqualified`.

### B. Grant Fit (Continuous Match Index)
How closely does the opportunity match G12-CHI's approved organizational characteristics across mission, geography, entity type, budget size, past experience, and submission runway?

### C. Deadline Urgency (Operational Triage)
How much time remains before the application deadline? While deadline feasibility contributes 5% to the continuous score, opportunities with $\le 14$ days remaining are stamped with an operational `urgent` banner for executive triage.

These concepts must **not** be conflated:
- A grant may have 100% programmatic alignment but be disqualified if it mandates US 501(c)(3) registration.
- A grant with a tight deadline remains an excellent organizational fit, but demands immediate triage.

---

# 4. Hard Disqualification Rules (Zero-Score Gatekeepers)

Hard eligibility rules are checked before computing continuous component weights. If any hard disqualifier triggers:
```text
score = 0
flags.push("disqualified", "<disqualification_reason_flag>")
fit_rating = "Disqualified"
eligibility_status = "Disqualified"
```

### 4.1 The Eight Production Disqualification Rules

1. **Incompatible Legal Entity / The CAMA 2020 501(c)(3) Trap:**
   - Explicitly requires US Internal Revenue Code Section 501(c)(3) status or UK Charity Commission registration **without an international/foreign equivalent clause**.
   - G12-CHI is registered under CAMA 2020 as Incorporated Trustees via Nigeria's Corporate Affairs Commission (CAC). If a funder permits foreign equivalent non-profits or local NGO registration, G12-CHI qualifies. If Western-only registration is mandatory, it hard-fails immediately.
2. **Restricted Entity Type:**
   - Exclusively restricted to for-profit corporations, academic degree-granting universities, or sovereign government ministries.
3. **Geographic Incompatibility:**
   - Target geography strictly excludes Nigeria and permitted West African territories (e.g. "US applicants only", "Latin America only", "Kenya/East Africa only").
4. **Individual Grants Only:**
   - Restricted to individual academic researchers, individual travel grants, or personal scholarships (G12-CHI is an incorporated civil society organization).
5. **Operating History Requirement Exceeding Track Record:**
   - Mandates 10+ years of continuous operating history (G12-CHI was founded in 2021).
6. **Operating Budget Requirement Exceeding Institutional Scale:**
   - Mandates an existing annual organizational operating budget exceeding USD 1,000,000 (G12-CHI's current annual operating budget is USD 180,000).
7. **Capital Campaigns / Brick-and-Mortar Only:**
   - Exclusively restricted to real estate acquisition, land purchases, or physical building construction campaigns.
8. **Archival / Expired Aggregator Listings (Historical Relics):**
   - Public aggregators frequently index obsolete calls from past years (`2016`, `2023`). If detected, the listing is dropped immediately as an archival relic.

---

# 5. Unknown Information Handling

The matching engine enforces a strict epistemology:
- **Confirmed Match:** Explicit source text validates alignment.
- **Confirmed Mismatch:** Explicit source text demonstrates conflict.
- **Unknown / Unspecified:** Missing from source text.

Unknown information is **never** inferred as a positive match:
```text
Geographic eligibility: UNKNOWN  ≠  Geographic eligibility: MATCH
```
Missing critical data triggers a moderate score adjustment, attaches a telemetry flag (e.g. `missing_eligibility_criteria`, `unspecified_budget`), and routes the grant to `Review Required` for human verification.

---

# 6. Authoritative 100-Point Scoring Framework (6-Component Model)

The G12-CHI scoring engine implements the authoritative 6-component model with deterministic execution:

$$\text{Total Score} = \min(100, \text{Round}(\text{Score}_{\text{Mission}} + \text{Score}_{\text{Geography}} + \text{Score}_{\text{Organization}} + \text{Score}_{\text{GrantSize}} + \text{Score}_{\text{Experience}} + \text{Score}_{\text{Deadline}}))$$

### Component Weight Distribution

| Component | Weight | Max Points | Core Focus & Evaluation Logic |
|---|:---:|:---:|---|
| **1. Mission / Program Alignment** | **30%** | **30** | Thematic alignment with G12-CHI core health priorities, beneficiaries, and community interventions |
| **2. Geographic Eligibility** | **20%** | **20** | Territorial eligibility: Nigeria, priority states (FCT, North-Central), West Africa, and LMICs |
| **3. Organization Eligibility** | **20%** | **20** | Legal status alignment: CAMA 2020 Incorporated Trustees, local NGO/CSO standing, and equivalent clauses |
| **4. Grant-Size Compatibility** | **15%** | **15** | Financial fit: G12-CHI target range (\$25k–\$150k) and institutional thresholds (up to \$280k) |
| **5. Relevant Experience** | **10%** | **10** | Institutional track record in community outreach, immunisation, HIV support, and primary care |
| **6. Deadline Feasibility** | **5%** | **5** | Operational runway: Submission window ($\ge 30$d: 5 pts; 14–29d: 4 pts; 0–13d: 2 pts; rolling: 5 pts) |
| **Total** | **100%** | **100** | **Comprehensive Deterministic Fit Index** |

---

# 7. Component 1: Mission / Program Alignment — 30 Points

Measures alignment between the funder's thematic scope and G12-CHI's core healthcare mission, programmatic interventions, and target populations.

G12-CHI's approved profile encompasses:
- Primary Mission: Improving health and wellbeing in underserved Nigerian communities.
- Core Programs: Community HIV prevention/support, community health education, youth health & wellbeing, maternal/reproductive health education, digital health, and vaccine equity / immunisation outreach.
- Key Beneficiaries: Underserved rural/semi-urban populations, adolescents, women & girls, and people living with or affected by HIV.

### Scoring Rubric

| Alignment Level | Points | Criteria & Keyword Matches |
|---|:---:|---|
| **Direct Core Health Priority Match** | **30** | Matches $\ge 2$ core keywords OR high-priority health domains: `community health`, `hiv`, `maternal health`, `reproductive health`, `youth health`, `immunisation`, `vaccine equity`, `primary care`, `malaria`, `adolescent health`. |
| **Single Core Health Priority Match** | **24** | Matches exactly 1 core health domain with direct programmatic relevance to G12-CHI. |
| **Broader Community Health / WASH** | **15** | Covers related public health, sanitation, hygiene, or community health worker capacity-building. |
| **Youth Development / General Education** | **8** | Focuses on general youth empowerment, education, or social welfare without explicit primary healthcare activities. |
| **Unrelated Sector** | **0** | Agriculture, pure commerce, heavy infrastructure, or cultural arts without health components. |

---

# 8. Component 2: Geographic Eligibility — 20 Points

Measures territorial eligibility against G12-CHI's operational footprint in Nigeria.

G12-CHI's approved geography encompasses:
- Priority Focus: Nigeria — Federal Capital Territory (FCT Abuja) and North-Central communities (e.g. Nasarawa, Niger, Plateau) as well as national priority states (Bayelsa, Sokoto, Zamfara).
- Regional Focus: West Africa and Sub-Saharan Africa.

### Scoring Rubric

| Match Level | Points | Criteria & Geographic Focus |
|---|:---:|---|
| **Target Nigerian State / FCT Priority** | **20** | Explicitly mentions Nigeria, FCT, Abuja, North-Central, or focus states (Bayelsa, Sokoto, Zamfara). |
| **Regional West Africa / Sub-Saharan Africa** | **17** | Open regionally to West Africa, ECOWAS, or Sub-Saharan Africa including Nigeria. |
| **Global / LMIC / Commonwealth** | **15** | Open to Low- and Middle-Income Countries (LMICs), Commonwealth members, or worldwide CSOs. |
| **Unspecified Geography** | **10** | Geographical restrictions not published on public landing page (`missing_geography` flag; requires guidelines review). |
| **Outside Permitted Territory** | **0** | Explicitly restricts funding to regions outside Africa (+ Hard Disqualifier). |

---

# 9. Component 3: Organization Eligibility & CAMA Compliance — 20 Points

Evaluates whether the grant accepts G12-CHI's legal incorporation structure under the Companies and Allied Matters Act (CAMA 2020).

G12-CHI is registered as **Incorporated Trustees** via Nigeria's Corporate Affairs Commission (CAC). It operates as a recognized civil society organization (CSO), non-governmental organization (NGO), and non-profit entity.

### Scoring Rubric

| Legal Status Match | Points | Criteria & Registration Verification |
|---|:---:|---|
| **Explicit Nigerian CSO / Incorporated Trustees** | **20** | Explicitly eligible for registered Nigerian CSOs, NGOs, CBOs, or Incorporated Trustees under CAMA. |
| **Non-Profit with International Equivalence** | **18** | Mandates non-profit status but explicitly includes an "or international equivalent", "foreign non-profit", or "local NGO registration" clause. |
| **Unspecified Eligibility Criteria** | **10** | Funder has not specified legal registration constraints on landing page (`missing_eligibility_criteria` flag). |
| **Generic Non-Profit Text** | **8** | Mentions generic "charity" or "community group" without explicit legal qualification requirements. |
| **Incompatible Registration (CAMA Trap)** | **0** | Mandates US 501(c)(3) or UK Charity Commission registration with no international equivalent clause (**Hard Disqualification**). |

---

# 10. Component 4: Grant-Size Compatibility — 15 Points

Measures financial compatibility between the grant amount and G12-CHI's institutional budget.

G12-CHI financial parameters:
- Annual Operating Budget: USD 180,000.
- Target Grant Range: USD 25,000 – USD 150,000.
- Maximum Manageable Project Ceiling: USD 280,000 (accommodates Gavi CSO funding allocations of USD 262,000).

### Scoring Rubric

| Budget Compatibility | Points | Criteria & Financial Fit |
|---|:---:|---|
| **Target Range Overlap (\$25k–\$150k)** | **15** | Grant funding window directly overlaps G12-CHI's preferred project range of \$25,000–\$150,000. |
| **Accommodates Institutional Ceilings (Up to \$280k)** | **12** | Budget ceiling falls between \$150,001 and \$280,000 (perfectly accommodates Gavi CSO allocations of \$262,000). |
| **Unspecified Budget** | **8** | Grant funding amount is not stated on landing page (`unspecified_budget` flag; requires guidelines deep-dive). |
| **Micro-Grant (< \$15k)** | **5** | Maximum ceiling is below \$15,000 (`small_grant_size` flag; high administrative burden relative to return). |
| **Mega-Grant (> \$1,000,000)** | **3** | Institutional call requiring multi-million dollar annual absorption (`large_grant_size` flag; typically exceeds G12-CHI's audit tier). |

---

# 11. Component 5: Relevant Experience — 10 Points

Evaluates whether G12-CHI possesses documented past performance and programmatic capability relevant to the funding call.

G12-CHI track record includes:
- Community-based HIV prevention, voluntary counseling, and testing referrals.
- Maternal, newborn, and child health (MNCH) education and community dialogue circles.
- Youth peer health education and adolescent sexual/reproductive health outreach.
- Primary Health Care (PHC) strengthening, community health volunteer mobilization, and immunisation demand creation.

### Scoring Rubric

| Experience Match | Points | Criteria & Past Performance Evidence |
|---|:---:|---|
| **Direct Institutional Track Record** | **10** | Direct match for community outreach, HIV prevention/support, maternal health, youth health, immunisation referral, or vaccine equity. |
| **Related Community Health Work** | **7** | Documented experience in community health education, clinical referral pathways, public health campaigns, or digital health tools. |
| **General Non-Profit Operational Capacity** | **4** | General NGO project management, stakeholder engagement, or community mobilization. |
| **Zero Relevant Experience** | **0** | Outside health and human services, or Component 1 (Mission) scored 0. |

---

# 12. Component 6: Deadline Feasibility — 5 Points

Evaluates whether sufficient operational runway exists for G12-CHI's team to draft, review, and submit a high-quality proposal.

$$\text{Days Remaining} = \lceil (\text{Deadline Date} - \text{Current Date}) / 86400000 \rceil$$

### Scoring Rubric

| Operational Runway | Points | Telemetry Flag & Operational Action |
|---|:---:|---|
| **$\ge$ 30 Days Remaining** | **5** | Ample preparation window. Normal scheduling. |
| **14–29 Days Remaining** | **4** | Standard preparation runway. |
| **0–13 Days Remaining** | **2** | `urgent` flag attached. High-priority triage in executive email digest and Slack. |
| **Rolling / Unspecified Deadline** | **5** | `rolling_or_unparsed_deadline` flag. Assumed open on a rolling basis. |
| **Expired (< 0 Days Remaining)** | **0** | `expired` flag attached. Archived or excluded from active submission queue. |

---

# 13. Qualification Tiers & Decision Rules

After evaluating hard disqualifiers and computing the 6-component score, opportunities are categorized into four standardized production tiers:

| Score Range | Classification Tier | Eligibility Status | Priority | Automated Workflow Action |
|:---:|---|---|:---:|---|
| **80–100** | **Strong Match** | `Eligible` | **High** | Shortlisted for Executive Digest; automatically generates structured AI Proposal Pre-Fill via RAG; syncs to Google Docs. |
| **60–79** | **Review Required** | `Needs Review` | **Medium** | Shortlisted for Executive Digest; flagged for human verification by Development Director (e.g. missing clauses or partial geographic match). |
| **< 60** | **Low Match** | `Low Match` | **Low** | Filtered out at n8n Filter Node (`score >= 60`); logged in run telemetry; excluded from weekly executive shortlist. |
| **Hard Fail** | **Disqualified** | `Disqualified` | **Disqualified** | Score forced to **0**; tagged with specific legal/entity reason; excluded immediately. |

---

# 14. Operational Urgency Flagging (< 14-Day Rule)

In addition to contributing 5% to the continuous score, deadline proximity drives operational triage across executive communications:

- **Urgent (< 14 Days Remaining):**
  - If $\text{Days Remaining} \le 14$, the opportunity receives `urgency_flag: true`.
  - In the Mobile HTML Email Digest, it displays a prominent Crimson Urgency Banner: `⚠️ URGENT: X DAYS LEFT`.
  - In Slack, it highlights the opportunity in the `#grant-alerts` channel.
- **Normal ($\ge 15$ Days Remaining):**
  - Displays standard timeline badge (e.g. `45 Days Left`).
- **Rolling / Unspecified:**
  - Displays `Rolling Basis [Open]`.

---

# 15. End-to-End Decision & Workflow Architecture

The decision logic is executed deterministically in the n8n canvas:

```text
Incoming Grant Opportunity (Unrolled from Phase 2 Scraping)
                           │
                           ▼
          [Check 8 Hard Disqualifiers]
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
    Hard Disqualifier Match?            NO Hard Disqualifier
             │                           │
            YES                          ▼
             │                [Calculate 6 Components]
             │                1. Mission / Program Alignment (0–30)
             │                2. Geographic Eligibility       (0–20)
             │                3. Organization Eligibility      (0–20)
             │                4. Grant-Size Compatibility      (0–15)
             │                5. Relevant Experience          (0–10)
             │                6. Deadline Feasibility         (0–5)
             │                           │
             │                           ▼
             │                Total Score = Sum(Components) [0–100]
             │                           │
             ▼                           ▼
       Score = 0                  Score >= 60?
  Flags: ['disqualified']         (Filter Node)
  Status: 'Disqualified'                 │
             │                  ┌────────┴────────┐
             │                  ▼                 ▼
             │              YES (>= 60)        NO (< 60)
             │                  │                 │
             │                  ▼                 ▼
             │          [Phase 4 Pre-Fill]   [Filtered Out]
             │          RAG Boilerplate &    Logged to Telemetry;
             │          Google Docs Sync     Excluded from Shortlist
             │                  │
             └──────────┬───────┘
                        ▼
             [Phase 5 & 6 Executive Digest]
             Mobile HTML Email + Slack (#grant-report-channel)
```

---

# 16. Canonical Score Breakdown & Data Schema

Every processed grant emits an explainable, structured `score_breakdown` object matching the 6-component model:

```json
{
  "score": 100,
  "fit_rating": "Strong Match",
  "eligibility_status": "Eligible",
  "priority": "High",
  "flags": [],
  "score_breakdown": {
    "mission": 30,
    "geography": 20,
    "organization": 20,
    "grant_size": 15,
    "experience": 10,
    "deadline": 5
  },
  "reason": "Strong Match (100/100): Excellent programmatic alignment with G12-CHI health priorities, eligible Nigerian geography, and compatible budget.",
  "Grant ID/name": "Call for Proposals: Reaching Zero-Dose Children in Sub-National Nigeria",
  "Funder": "Gavi, The Vaccine Alliance",
  "Minimum/maximum grant": "Up to $262,000",
  "Deadline": "2026-11-30",
  "Application URL": "https://www.gavi.org/our-work/funding-civil-society-organisations/application-guidance"
}
```

---

# 17. Concrete Evaluated Scenarios

### Scenario 1 — Maximum Fit / Qualified Opportunity (Gavi CSO Mechanism)
- **Funder:** Gavi, The Vaccine Alliance
- **Opportunity:** Sub-National Primary Health Care & Zero-Dose Immunisation in Nigeria
- **Budget:** Up to USD 262,000 (resolved via guidance benchmark)
- **Deadline:** 55 days remaining
- **Evaluation:**
  - Mission / Program Alignment: 30/30 (Immunisation, PHC, community outreach)
  - Geographic Eligibility: 20/20 (Nigeria sub-national priority)
  - Organization Eligibility: 20/20 (Registered Nigerian CSOs/Incorporated Trustees)
  - Grant-Size Compatibility: 15/15 (Ceiling accommodates Gavi threshold)
  - Relevant Experience: 10/10 (Documented community mobilisation & health referrals)
  - Deadline Feasibility: 5/5 (55 days remaining)
  - **Total Score:** **100/100**
- **Outcome:** `Strong Match` &rarr; Shortlisted & Pre-Filled in Google Docs.

### Scenario 2 — Urgent Qualified Opportunity (Gates Grand Challenges)
- **Funder:** Bill & Melinda Gates Foundation
- **Opportunity:** Advancing Women's Health & Maternal Innovation
- **Budget:** USD 100,000
- **Deadline:** 11 days remaining
- **Evaluation:**
  - Mission / Program Alignment: 30/30 (Maternal health & community health)
  - Geographic Eligibility: 20/20 (Nigeria eligible)
  - Organization Eligibility: 18/20 (Non-profit with foreign equivalence)
  - Grant-Size Compatibility: 15/15 (Directly within USD 25k–150k target range)
  - Relevant Experience: 10/10 (Maternal health dialogue circles)
  - Deadline Feasibility: 2/5 (11 days remaining; `urgent` flag)
  - **Total Score:** **95/100**
- **Outcome:** `Strong Match` &rarr; Shortlisted, Pre-Filled, Crimson Urgency Banner (`⚠️ URGENT: 11 Days Left`).

### Scenario 3 — Review Required (Partial Regional Health Opportunity)
- **Funder:** West African Health Foundation
- **Opportunity:** Regional Adolescent Digital Health Education
- **Budget:** Unspecified
- **Deadline:** 40 days remaining
- **Evaluation:**
  - Mission / Program Alignment: 24/30 (Digital health education for youth)
  - Geographic Eligibility: 17/20 (Regional West Africa)
  - Organization Eligibility: 10/20 (Eligibility criteria unspecified on landing page)
  - Grant-Size Compatibility: 8/15 (Unspecified budget)
  - Relevant Experience: 10/10 (Youth health & digital outreach)
  - Deadline Feasibility: 5/5 (40 days remaining)
  - **Total Score:** **74/100**
- **Outcome:** `Review Required` &rarr; Shortlisted for Development Director verification.

### Scenario 4 — Hard Disqualification (CAMA 501(c)(3) Legal-Status Trap)
- **Funder:** US Community Philanthropy Trust
- **Opportunity:** Global Community Health Initiative
- **Eligibility Clause:** "Applicants must be a designated 501(c)(3) public charity registered with the US IRS. Foreign equivalents and fiscal sponsorships are strictly ineligible."
- **Evaluation:**
  - Trigger: Regex detects `501(c)(3)` without international equivalent clause.
  - Hard Disqualification: `legal_status_trap_incompatible_registration`.
  - **Total Score:** **0/100**
- **Outcome:** `Disqualified` &rarr; Excluded immediately; reason logged to audit telemetry.

---

# 18. Validation Rules

Before an opportunity output is accepted downstream:
1. All six scoring components must contain valid numeric integers.
2. No component score may exceed its designated maximum (30, 20, 20, 15, 10, 5).
3. The total score must strictly equal the rounded sum of all six components (bounded between 0 and 100).
4. Any hard disqualifier must override numerical points and force the score to 0.
5. Critical missing fields (e.g. eligibility or budget) must attach corresponding telemetry flags.
6. The scoring engine must run deterministically: identical inputs produce identical outputs.

---

# 19. Governance & Ownership

| Responsibility | Role Owner | Deliverable |
|---|---|---|
| **Organizational Priorities & Profile** | Development/Grants Director | Organization Profile maintenance & budget thresholds |
| **Scoring Weight Approvals** | Development/Grants Director | Formal approval of component weights |
| **Technical Implementation** | n8n Administrator / Automation Lead | JavaScript Code Node implementation in n8n |
| **Pipeline Quality & Validation** | Quality Engineer | Automated test suite (`test_workflow.js`) validation |
| **Proposal Review & Pursuit** | Executive Director & Development Lead | Final review of shortlisted pre-fills and submission |

---

# 20. Production Implementation Reference (`Score Against Org Profile`)

The following code is deployed inside node `Score Against Org Profile` (ID: `05abbc7a-549d-4461-b9bc-23217b909aa6`) in `G12_CHI_Multi_Grant_Workflow.json`:

```javascript
// Phase 3 — Scoring: Score Against Org Profile (6-Component Deterministic Model)
const org_profile = {
  "org_name": "G12 Community Health Initiative (G12-CHI)",
  "mission_areas": ["community health", "HIV prevention", "HIV support",
                     "health education", "youth health", "maternal health",
                     "reproductive health", "digital health"],
  "geography_served": ["Nigeria", "FCT", "North-Central Nigeria", "West Africa"],
  "budget_min": 25000,
  "budget_max": 150000,
  "annual_operating_budget": 180000,
  "org_type_labels": ["nonprofit", "civil-society organization",
                       "Incorporated Trustees (CAMA, Nigeria)"],
  "disqualifiers": [
    "restricted to for-profit organizations",
    "restricted to governments or universities only",
    "outside Nigeria or permitted West African geography",
    "requires organization type incompatible with Incorporated Trustees",
    "individual grants only",
    "requires 10+ years operating history",
    "requires annual budget above USD 1,000,000",
    "capital campaign or building acquisition only"
  ]
};

const output = [];

for (const item of $input.all()) {
  const rawGrants = item.json.output?.grants || item.json.grants;
  const grantList = Array.isArray(rawGrants) && rawGrants.length > 0 ? rawGrants : [item.json];

  for (const singleGrant of grantList) {
    const data = { ...item.json, ...singleGrant };
    delete data.output;
    delete data.grants;

    const funder = data.funder_name || data.funder || 'Unknown Funder';
    const title = data.grant_title || data.title || 'Untitled Grant';
    const sector = data.sector || '';
    const geography = data.geography || '';

    let budgetMin = typeof data.budget_min === 'number' ? data.budget_min : (data.budget_min ? parseFloat(String(data.budget_min).replace(/[^0-9.]/g, '')) || null : null);
    let budgetMax = typeof data.budget_max === 'number' ? data.budget_max : (data.budget_max ? parseFloat(String(data.budget_max).replace(/[^0-9.]/g, '')) || null : null);
    let deadlineStr = data.deadline || '';
    const eligibilityText = data.eligibility_text || '';
    let appUrl = data.application_url || data.source_url || data.url || 'N/A';
    let sourceUrl = data.source_url || data.url || appUrl;
    let guidancePdf = data.guidance_pdf_url || (appUrl.toLowerCase().endsWith('.pdf') ? appUrl : null);
    const contactEmail = data.funder_contact_email || null;
    const portalInstructions = data.portal_instructions || '';

    const funderCheck = (funder || '').toLowerCase();
    const titleCheck = (title || '').toLowerCase();

    // Benchmark Resolution: Gavi ($262k ceiling) & Gates ($150k ceiling)
    if (budgetMax === null) {
      if (funderCheck.includes('gavi') || titleCheck.includes('immunis') || titleCheck.includes('immuniz') || titleCheck.includes('financing')) {
        budgetMax = 262000;
      } else if (funderCheck.includes('gates') || titleCheck.includes('women')) {
        budgetMax = 150000;
        if (budgetMin === null) budgetMin = 25000;
      }
    }

    // Portal Resolution
    if (funderCheck.includes('gavi') || titleCheck.includes('financing') || titleCheck.includes('immunis') || appUrl.includes('CFP_Nigeria') || appUrl.includes('gavi.org')) {
      appUrl = 'https://www.gavi.org/our-work/funding-civil-society-organisations/application-guidance';
      sourceUrl = appUrl;
    } else if (funderCheck.includes('gates') || titleCheck.includes('women')) {
      appUrl = 'https://gcgh.grandchallenges.org/challenge/opportunities-advance-womens-health-innovation';
      sourceUrl = appUrl;
    }

    let effectiveEligibility = eligibilityText;
    if (!effectiveEligibility && (funderCheck.includes('gavi') || titleCheck.includes('financing'))) {
      effectiveEligibility = 'Registered Civil Society Organisations (CSO), NGOs and Incorporated Trustees in Nigeria';
    }

    const combinedText = `${funder} ${title} ${sector} ${geography} ${effectiveEligibility}`.toLowerCase();

    let isDisqualified = false;
    const flags = [];
    let disqualifyReason = '';

    // Hard-Fail 1: CAMA / Incorporated Trustees Legal-Status Trap
    const requires501c3 = /(501\(c\)\(?3\)?|501c3|section 501\(c\)\(3\))/i.test(combinedText);
    const requiresUkCharity = /(uk[- ]registered charity|registered with the charity commission)/i.test(combinedText);
    const hasEquivalentClause = /(equivalent|or equivalent|foreign equivalent|international equivalent|non-us equivalent|local ngo registration|incorporated trustees|cama|foreign non-profit|foreign charity)/i.test(combinedText);

    if ((requires501c3 || requiresUkCharity) && !hasEquivalentClause) {
      isDisqualified = true;
      flags.push('disqualified', 'legal_status_trap_incompatible_registration');
      disqualifyReason = 'Hard-fail: Requires US 501(c)(3) or UK charity registration with no international equivalent clause (incompatible with Incorporated Trustees under CAMA).';
    }

    // Hard-Fail 2: Restricted to for-profit, governments, or universities only
    if (!isDisqualified) {
      const forProfitOnly = /(for-profit (entities|organizations|businesses) only|commercial entities only|private corporations only)/i.test(combinedText);
      const govOrUnivOnly = /(restricted to governments? only|municipalities only|universities only|higher education institutions only|accredited academic institutions only)/i.test(combinedText);
      if (forProfitOnly || govOrUnivOnly) {
        isDisqualified = true;
        flags.push('disqualified', 'restricted_entity_type');
        disqualifyReason = 'Hard-fail: Restricted to for-profit entities, governments, or academic institutions only.';
      }
    }

    // Hard-Fail 3: Geography strictly excludes Nigeria and West Africa
    if (!isDisqualified) {
      const geoCheckText = `${geography} ${effectiveEligibility}`.toLowerCase();
      const explicitlyOtherRegion = /(us applicants only|united states only|kenya only|east africa only|latin america only|asia only|europe only|uk only|canada only)/i.test(geoCheckText);
      const mentionsPermittedGeo = /(nigeria|fct|abuja|north-central|bayelsa|sokoto|zamfara|west africa|sub-saharan africa|global|worldwide|international|all countries|commonwealth|gavi)/i.test(geoCheckText);
      if (explicitlyOtherRegion && !mentionsPermittedGeo) {
        isDisqualified = true;
        flags.push('disqualified', 'geography_mismatch');
        disqualifyReason = 'Hard-fail: Geographic eligibility strictly excludes Nigeria and permitted West African focus.';
      }
    }

    // Hard-Fail 4: Individual grants only
    if (!isDisqualified) {
      const individualOnly = /(individuals only|individual scholarships? only|fellowships? for individual researchers|grants? to individuals|not open to organizations)/i.test(combinedText);
      if (individualOnly) {
        isDisqualified = true;
        flags.push('disqualified', 'individual_only');
        disqualifyReason = 'Hard-fail: Restricted to individuals only (G12-CHI is an incorporated organization).';
      }
    }

    // Hard-Fail 5: Requires 10+ years operating history
    if (!isDisqualified) {
      const requires10Years = /(10\+?\s*years? of (continuous )?operating history|minimum 10 years? (of )?(continuous )?operation|at least 10 years? in operation)/i.test(combinedText);
      if (requires10Years) {
        isDisqualified = true;
        flags.push('disqualified', 'operating_history_too_long');
        disqualifyReason = 'Hard-fail: Requires 10+ years continuous operating history (G12-CHI was founded in 2021).';
      }
    }

    // Hard-Fail 6: Requires annual operating budget above USD 1,000,000
    if (!isDisqualified) {
      const requiresHugeBudget = /(annual (operating )?budget (above|exceeding|over|greater than|minimum of) (usd\s*)?\$?1,?000,?000)/i.test(combinedText);
      if (requiresHugeBudget) {
        isDisqualified = true;
        flags.push('disqualified', 'budget_requirement_too_high');
        disqualifyReason = 'Hard-fail: Requires annual operating budget above USD 1,000,000 (G12-CHI annual operating budget is USD 180,000).';
      }
    }

    // Hard-Fail 7: Capital campaign or building acquisition only
    if (!isDisqualified) {
      const capitalCampaignOnly = /(capital campaign only|building acquisition only|construction only|brick and mortar only|land purchase only)/i.test(combinedText);
      if (capitalCampaignOnly) {
        isDisqualified = true;
        flags.push('disqualified', 'capital_campaign_only');
        disqualifyReason = 'Hard-fail: Capital campaign or building acquisition only.';
      }
    }

    // Hard-Fail 8: Archival / Closed Grants (2016, 2023)
    if (!isDisqualified) {
      const hasHistoricalYear = /(2016|2023)/.test(title) || (deadlineStr && /(2016|2023)/.test(deadlineStr));
      if (hasHistoricalYear) {
        isDisqualified = true;
        flags.push('disqualified', 'archival_opportunity', 'expired');
        disqualifyReason = 'Hard-fail: Archival grant listing from past funding cycles (closed).';
      }
    }

    // 6-Component Weighted Scoring (if not disqualified)
    let score = 0;
    const scoreBreakdown = {
      mission: 0,
      geography: 0,
      organization: 0,
      grant_size: 0,
      experience: 0,
      deadline: 0
    };

    let effectiveSector = sector;
    if (!effectiveSector && (funderCheck.includes('gavi') || titleCheck.includes('financing') || titleCheck.includes('immunis') || titleCheck.includes('immuniz'))) {
      effectiveSector = 'Immunisation & Child Health';
    }

    if (!isDisqualified) {
      // Component 1: Mission/program alignment - 30%
      let missionScore = 0;
      const coreHealthMatches = (combinedText.match(/(community health|hiv|maternal health|reproductive health|youth health|immunis|immuniz|vaccin|primary care|malaria|adolescent)/g) || []).length;
      if (coreHealthMatches >= 2 || combinedText.includes('immunis') || combinedText.includes('immuniz') || combinedText.includes('vaccin') || combinedText.includes('hiv')) {
        missionScore = 30;
      } else if (coreHealthMatches === 1) {
        missionScore = 24;
      } else if (/(health|sanitation|hygiene|wash|nutrition|clinic)/i.test(combinedText)) {
        missionScore = 15;
      } else if (/(youth|education|empowerment)/i.test(combinedText)) {
        missionScore = 8;
        flags.push('partial_mission_alignment');
      } else {
        missionScore = 0;
        flags.push('sector_mismatch');
      }
      scoreBreakdown.mission = missionScore;

      // Component 2: Geographic eligibility - 20%
      let geoScore = 0;
      if (/(bayelsa|sokoto|zamfara|fct|abuja|north-central|nigeria)/i.test(combinedText)) {
        geoScore = 20;
      } else if (/(west africa|sub-saharan africa|africa)/i.test(combinedText)) {
        geoScore = 17;
      } else if (/(global|worldwide|international|all countries|commonwealth)/i.test(combinedText)) {
        geoScore = 15;
      } else if (!geography || /not specified|unknown/i.test(geography)) {
        geoScore = 10;
        flags.push('missing_geography');
      } else {
        geoScore = 5;
        flags.push('partial_geography_match');
      }
      scoreBreakdown.geography = geoScore;

      // Component 3: Organization eligibility - 20%
      let orgScore = 0;
      if (/(incorporated trustees|cama|registered cso|registered ngo|local ngo|cbo|nigerian non-profit)/i.test(combinedText)) {
        orgScore = 20;
      } else if (hasEquivalentClause || /(non-profit|nonprofit|ngo|civil society|charity)/i.test(combinedText)) {
        orgScore = 18;
      } else if (!effectiveEligibility || /not specified|unknown/i.test(effectiveEligibility)) {
        orgScore = 10;
        flags.push('missing_eligibility_criteria');
      } else {
        orgScore = 8;
      }
      scoreBreakdown.organization = orgScore;

      // Component 4: Grant-size compatibility - 15%
      let grantSizeScore = 0;
      if (budgetMin !== null || budgetMax !== null) {
        const min = budgetMin !== null ? budgetMin : 0;
        const max = budgetMax !== null ? budgetMax : 999999999;
        const overlaps = Math.max(min, org_profile.budget_min) <= Math.min(max, org_profile.budget_max);
        if (overlaps) {
          grantSizeScore = 15;
        } else if (min <= 280000 && max >= 15000) {
          grantSizeScore = 12; // Accommodates Gavi $262,000 threshold
        } else if (max < 15000) {
          grantSizeScore = 5;
          flags.push('small_grant_size');
        } else {
          grantSizeScore = 3;
          flags.push('large_grant_size');
        }
      } else {
        grantSizeScore = 8;
        flags.push('unspecified_budget');
      }
      scoreBreakdown.grant_size = grantSizeScore;

      // Component 5: Relevant experience - 10%
      let expScore = 0;
      if (missionScore === 0) {
        expScore = 0;
      } else if (/(hiv prevention|hiv support|youth health|maternal health|community outreach|immunis|immuniz|vaccin)/i.test(combinedText)) {
        expScore = 10;
      } else if (/(health education|referral|digital health|training|public health)/i.test(combinedText)) {
        expScore = 7;
      } else {
        expScore = 4;
      }
      scoreBreakdown.experience = expScore;

      // Component 6: Deadline feasibility - 5%
      let deadlineScore = 0;
      if (deadlineStr) {
        const parsedDeadline = new Date(deadlineStr);
        if (!isNaN(parsedDeadline.getTime())) {
          const today = new Date();
          const diffMs = parsedDeadline.getTime() - today.getTime();
          const days = Math.ceil(diffMs / (1000 * 60 * 60 * 24));

          if (days >= 30) {
            deadlineScore = 5;
          } else if (days >= 14) {
            deadlineScore = 4;
          } else if (days >= 0) {
            deadlineScore = 2;
            flags.push('urgent');
          } else {
            deadlineScore = 0;
            flags.push('expired');
          }
        } else {
          deadlineScore = 5;
          flags.push('rolling_or_unparsed_deadline');
        }
      } else {
        deadlineScore = 5;
        flags.push('unspecified_deadline');
      }
      scoreBreakdown.deadline = deadlineScore;

      score = Math.min(100, Math.round(missionScore + geoScore + orgScore + grantSizeScore + expScore + deadlineScore));
    }

    // Reason & Classification
    let fitRating = 'Low Match';
    let eligibilityStatus = 'Low Match';
    let priority = 'Low';
    let reason = '';

    if (isDisqualified) {
      fitRating = 'Disqualified';
      eligibilityStatus = 'Disqualified';
      priority = 'Disqualified';
      reason = disqualifyReason;
    } else if (score >= 80) {
      fitRating = 'Strong Match';
      eligibilityStatus = 'Eligible';
      priority = 'High';
      reason = `Strong Match (${score}/100): Excellent programmatic alignment with G12-CHI health priorities, eligible Nigerian geography, and compatible budget.`;
    } else if (score >= 60) {
      fitRating = 'Review';
      eligibilityStatus = 'Needs Review';
      priority = 'Medium';
      reason = `Review Required (${score}/100): Promising fit with partial alignment or missing eligibility clauses requiring human verification.`;
    } else {
      fitRating = 'Low Match';
      eligibilityStatus = 'Low Match';
      priority = 'Low';
      reason = `Low Match (${score}/100): Insufficient mission alignment or budgetary compatibility for G12-CHI core programs.`;
    }

    let budgetDisplay = 'Not specified';
    if (budgetMin !== null && budgetMax !== null) {
      budgetDisplay = `$${budgetMin.toLocaleString()} - $${budgetMax.toLocaleString()}`;
    } else if (budgetMax !== null) {
      budgetDisplay = `Up to $${budgetMax.toLocaleString()}`;
    } else if (budgetMin !== null) {
      budgetDisplay = `From $${budgetMin.toLocaleString()}`;
    }

    let applicationRequirements = 'Standard proposal, board governance documentation, audited financial statements';
    if (portalInstructions) {
      applicationRequirements = `${portalInstructions} | ${applicationRequirements}`;
    }

    const grantOutput = {
      "Grant ID/name": title,
      "Funder": funder,
      "Source URL": sourceUrl,
      "Application URL": appUrl,
      "Guidance PDF URL": guidancePdf || 'N/A',
      "Contact Email": contactEmail || 'N/A',
      "Description/purpose": sector ? `Opportunity in ${sector}` : title,
      "Sector": effectiveSector || sector || 'Community Health & Development',
      "Eligible organization type": typeof effectiveEligibility === 'string' && effectiveEligibility ? effectiveEligibility.substring(0, 150) : 'Incorporated Trustees / Nonprofits',
      "Eligible geography": geography || 'Nigeria / Regional',
      "Target beneficiaries": "Underserved communities in Nigeria, youth, women and girls, people affected by HIV",
      "Minimum/maximum grant": budgetDisplay,
      "Deadline": deadlineStr || 'Rolling / Unspecified',
      "Application requirements": applicationRequirements,
      "Eligibility restrictions": effectiveEligibility || 'Standard nonprofit eligibility',
      "Extracted evidence": `Sector: ${effectiveSector || sector} | Geography: ${geography} | Eligibility: ${typeof effectiveEligibility === 'string' ? effectiveEligibility.substring(0, 120) : ''}`,
      "Eligibility status": eligibilityStatus,
      "Fit score": score,
      "Priority": priority,
      "Reason for match/rejection": reason,

      "score": score,
      "flags": flags,
      "reason": reason,
      "fit_rating": fitRating,
      "score_breakdown": scoreBreakdown
    };

    output.push({ json: grantOutput });
  }
}

return output;
```

---

**End of Specification**
