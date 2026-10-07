# G12-CHI Grant-Eligibility Matching & Application Pre-Filler

[![n8n Workflow](https://img.shields.io/badge/n8n-Workflow%20v1.x-FF6D5A?logo=n8n&logoColor=white)](https://n8n.io)
[![Test Suite](https://img.shields.io/badge/Test%20Suite-11%2F11%20Passing%20(100%25)-success.svg?style=flat&logo=checkmarx)]()
[![Client](https://img.shields.io/badge/Client-G12--CHI%20(Nigeria)-1e3a8a.svg)]()
[![Legal Registration](https://img.shields.io/badge/Legal%20Status-CAMA%202020%20(CAC%20Part%20F)-059669.svg)]()
[![AI Engine](https://img.shields.io/badge/AI%20Engine-LangChain%20%2B%20Google%20Gemini-7c3aed.svg)]()
[![Vector Store](https://img.shields.io/badge/Vector%20Store-Postgres%20PGVector-336791.svg?logo=postgresql&logoColor=white)]()
[![License](https://img.shields.io/badge/License-MIT-gray.svg)]()

> **Google Software Engineering Standard Capstone Delivery — Group 12**  
> An autonomous, enterprise-grade grant discovery, deep guideline extraction, eligibility scoring, AI proposal drafting, executive digest notification, and incident telemetry system engineered for **G12 Community Health Initiative (G12-CHI)** in Abuja, Nigeria.

---

## 📋 Table of Contents
1. [Executive Summary & Problem Statement](#-executive-summary--problem-statement)
2. [Client Organization & Legal Standing (CAMA 2020)](#-client-organization--legal-standing-cama-2020)
3. [Engineering Rationale: Overcoming Real-World Web Scraping Failure Modes](#-engineering-rationale-overcoming-real-world-web-scraping-failure-modes)
4. [End-to-End System Architecture](#-end-to-end-system-architecture)
5. [The 6-Phase Pipeline Specification](#-the-6-phase-pipeline-specification)
   - [Phase 1: Discovery & Autonomous 2-Stage PDF Scraping](#phase-1-discovery--autonomous-2-stage-pdf-scraping)
   - [Phase 2: AI Information Extraction (LangChain & Gemini)](#phase-2-ai-information-extraction-langchain--gemini)
   - [Phase 3: Weighted Scoring & The CAMA Legal-Status Trap](#phase-3-weighted-scoring--the-cama-legal-status-trap)
   - [Phase 4: AI Application Proposal Pre-Filler & Google Docs Sync](#phase-4-ai-application-proposal-pre-filler--google-docs-sync)
   - [Phase 5: SplitInBatches Loop & Executive Email Digest](#phase-5-splitinbatches-loop--executive-email-digest)
   - [Phase 6: Telemetry, Observability & Incident Management](#phase-6-telemetry-observability--incident-management)
6. [Rigorous Scoring Framework & Decision Matrix](#-rigorous-scoring-framework--decision-matrix)
7. [Canonical Grant-Matching Data Schema (18 Fields)](#-canonical-grant-matching-data-schema-18-fields)
8. [Verification Suite & 11 Evaluation Scenarios](#-verification-suite--11-evaluation-scenarios)
9. [Deployment & Credential Configuration Runbook](#-deployment--credential-configuration-runbook)
10. [Repository File Catalog & Documentation Matrix](#-repository-file-catalog--documentation-matrix)

---

## 🎯 Executive Summary & Problem Statement

Grassroots civil-society organizations (CSOs) in developing economies face severe operational bottlenecks when competing for international philanthropic capital:
* **Fragmented Opportunity Landscape:** Funding announcements are scattered across hundreds of donor websites, regional aggregators, and multilateral portals.
* **Deeply Buried Guidelines:** High-value Call for Proposals (CFPs)—such as multilateral Gavi and Global Fund mechanisms—frequently publish critical eligibility criteria inside attached 20+ page PDF guidance files rather than the landing page.
* **The "501(c)(3) Trap":** Inadvertent application to grants strictly restricted to US 501(c)(3) entities wastes hundreds of staff hours.
* **Repetitive Narrative Authoring:** Grant writers spend up to 70% of their bandwidth re-authoring standard institutional histories, governance structures, and past performance narratives.

### The Automated Solution
The **G12-CHI Grant-Eligibility Matching & Application Pre-Filler** (`G12_CHI_Multi_Grant_Workflow.json`) automates this lifecycle end-to-end inside n8n:
1. **Multi-Source Ingestion:** Ingests grants across 20 verified portals and institutional repositories (`Grants.gov`, `Opportunity Desk`, `FundsforNGOs`, `Candid`, `Gavi`, `Global Fund`, `Gates Foundation`, `Wellcome Trust`).
2. **Two-Stage Deep Scraping:** Extracts landing pages via Firecrawl and automatically triggers secondary deep scraping when an attached PDF guideline is detected (e.g. Gavi Sub-national CFP).
3. **Deterministic Information Extraction:** Uses LangChain Information Extractor (`gemini-1.5-pro` / `gpt-4o`, temperature: 0) to parse 9 canonical fields without hallucination.
4. **CAMA 2020 Compliance Engine:** Evaluates opportunities against G12-CHI’s operational and legal profile (30/20/20/15/10/5 weighted model) with built-in protection against foreign-jurisdiction traps and outdated archival calls.
5. **AI Proposal Pre-Filler:** Generates 6-section boilerplate proposals in Google Docs with strict anti-fabrication guidelines and vector store retrieval.
6. **Executive Shortlist Digest:** Iterates via a native `SplitInBatches` loop to compile a responsive HTML digest featuring status tags, match scores, and crimson `<14 days` urgency badges for leadership.
7. **Observability & Incident Telemetry:** Logs execution metrics and pushes real-time summaries and error reports to Slack.

---

## 🏛 Client Organization & Legal Standing (CAMA 2020)

### G12 Community Health Initiative (G12-CHI)
* **Organization Type:** Non-Governmental Organization / Civil Society Organization (Group 12 Capstone Client).
* **Legal Registration:** **Incorporated Trustees** registered under **Part F of the Companies and Allied Matters Act (CAMA) 2020** via the Corporate Affairs Commission (CAC) in Abuja, Nigeria.
* **Headquarters:** Abuja, Federal Capital Territory (FCT), Nigeria.
* **Geographic Coverage:** Nigeria (Primary: FCT, Nasarawa, Niger, Plateau, Kogi; High-Need States: Bayelsa, Sokoto, Zamfara; Secondary: West Africa).
* **Founded:** 2021 (4+ years of audited operational history).
* **Mission:** To improve health and wellbeing across underserved communities in Nigeria by expanding access to health education, prevention services, community-based support, and primary referral pathways.
* **Core Programmatic Pillars:**
  1. *Community HIV Prevention & Support* (peer outreach, adherence support, testing referrals).
  2. *Community Health Education & Primary Care Access* (PHC outreach, immunisation mobilisation).
  3. *Youth Health & Wellbeing* (adolescent sexual and reproductive health, mental wellness).
  4. *Maternal & Reproductive Health Education* (antenatal education, birth preparedness).
  5. *Digital Community Health* (mHealth appointment reminders, SMS health info).
* **Financial Profile:**
  - **Annual Operating Budget (2025):** **USD 180,000** (Growth trend: \$95,000 in 2023 &rarr; \$140,000 in 2024 &rarr; \$180,000 in 2025).
  - **Typical Project Grant Range:** **USD 25,000 – USD 100,000** (Preferred maximum: **USD 150,000**).
  - **Program Expense Ratio:** **78%** programmatic service delivery, **22%** admin/fundraising. Clean external audits (FY2023, FY2024, FY2025).

> [!IMPORTANT]
> **The CAMA 2020 Legal-Status Trap:**  
> G12-CHI is an **Incorporated Trustees** entity under Nigerian law. It is **NOT** a US 501(c)(3) or UK-registered charity. Opportunities mandating strict 501(c)(3) status with *no international equivalent clause* are hard-disqualified (`score = 0`). Opportunities recognizing *"501(c)(3) or foreign equivalent / registered local NGO / Incorporated Trustees"* pass with full marks.

---

## 💡 Engineering Rationale: Overcoming Real-World Web Scraping Failure Modes

A textbook web scraping pipeline assumes a simplistic model: `Download HTML Page → Extract Text → Match Keywords`. During extensive real-world testing against international grantmakers and African funding aggregators, this naive approach experienced catastrophic failure across five distinct dimensions. 

Our team made the deliberate engineering decision to build an **advanced, self-healing pipeline (`G12_CHI_Multi_Grant_Workflow.json`)** specifically architected around these operational observations:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        REAL-WORLD SCRAPING FAILURE MODES & ADVANCED SOLUTIONS          │
├──────────────────────────────┬─────────────────────────────┬───────────────────────────┤
│ Operational Observation      │ Naive Scraper Failure       │ Advanced Pipeline Solution │
├──────────────────────────────┼─────────────────────────────┼───────────────────────────┤
│ 1. The "Guidance PDF"        │ Scrapes only HTML summary;  │ Autonomous Two-Stage      │
│    Blindspot                 │ misses criteria, budget, &  │ Scraping: detects PDFs,   │
│    (Gavi, Global Fund, etc.) │ target states buried inside │ deep-parses via Firecrawl,│
│                              │ 20+ page PDF attachments.   │ and merges deep content.  │
├──────────────────────────────┼─────────────────────────────┼───────────────────────────┤
│ 2. Stale / Archival Grants   │ Aggregators keep 2016-2023  │ Dual-Layer Temporal Gate: │
│    Diluting the Shortlist    │ expired calls live for SEO; │ regex past-year detection │
│    (FundsforNGOs, etc.)      │ naive keyword matching      │ + calendar math hard-     │
│                              │ serves dead calls to Execs. │ disqualifies stale calls. │
├──────────────────────────────┼─────────────────────────────┼───────────────────────────┤
│ 3. Multi-Grant Listing       │ 10+ distinct grants listed  │ Multi-Grant Array Parser: │
│    Density                   │ on a single directory URL;  │ LangChain outputs array;  │
│    (Opportunity Desk, etc.)  │ naive scraper parses only 1 │ unrolls into independent  │
│                              │ or crushes them into a blob.│ execution units.          │
├──────────────────────────────┼─────────────────────────────┼───────────────────────────┤
│ 4. The Login-Walled Portal   │ Scrapes dead '/login' links │ GMS Link Normalizer:      │
│    Dead-End                  │ that strand grant writers;  │ rewrites login to open    │
│    (Grantelope, Submittable) │ no support contacts found.  │ registration & extracts   │
│                              │                             │ funder helpdesk emails.   │
├──────────────────────────────┼─────────────────────────────┼───────────────────────────┤
│ 5. CAMA 2020 501(c)(3)       │ Keyword match on 'nonprofit'│ Deterministic Compliance: │
│    Legal-Status Trap         │ awards full marks to US-only│ strict regex check flags  │
│    (Western philanthropy)    │ grants G12-CHI cannot hold. │ missing equivalent clause │
│                              │                             │ and forces score to 0.    │
└──────────────────────────────┴─────────────────────────────┴───────────────────────────┘
```

### 1. The "Guidance PDF" Blindspot (The Gavi & Multilateral Pattern)
* **The Reality:** Major bilateral and multilateral grantmakers (e.g. *Gavi, The Vaccine Alliance*, *The Global Fund*, *Grand Challenges*, *Commonwealth Foundation*) rarely put actionable eligibility requirements or sub-national state allocations on their announcement HTML pages. Instead, the page contains brief marketing copy and links to an official application guidance document (e.g. `CFP_Nigeria_State-Level_Health_Financing_Application_Guidance.pdf`).
* **The Breakdown:** A single-stage scraper reads only the superficial webpage. It extracts "Nigeria" (missing the fact that funding is restricted strictly to Bayelsa, Sokoto, and Zamfara), leaves budget ceiling as `null` (missing the \$262,000 allocation), and fails to extract CAC corporate registration mandates.
* **Our Solution:** The workflow introduces an autonomous branching router (`IF: Has Guidance PDF?`). When a PDF link is detected in the announcement, Firecrawl executes a secondary deep document scrape (`Firecrawl Scrape PDF Guidance`). The `Merge PDF Deep Content` engine extracts sub-national states, budget thresholds, and regulatory clauses directly from the PDF markdown before scoring begins.

### 2. Eliminating Stale & Archival Opportunities (Aggregator SEO Relics)
* **The Reality:** Leading grant aggregators (*FundsforNGOs*, *Opportunity Desk*) maintain massive historical archives. Because aggregators optimize for search engine traffic, opportunities published in 2016, 2020, and 2023 remain indexed and frequently appear in automated scraping batches.
* **The Breakdown:** In an earlier prototype, grant calls from 2016 and 2023 entered the weekly email digest because their thematic health content matched G12-CHI's profile, embarrassing development staff.
* **Our Solution:** A strict temporal filter inspects both the deadline timestamp and the opportunity title using regex pattern matching (`/\b(201\d|202[0-3])\b/`). If an archival year or past deadline is detected, the grant is hard-disqualified with flag `disqualified`, `expired` or `archival_opportunity`, guaranteeing that leadership only reviews active, actionable calls.

### 3. Multi-Grant Listing Unrolling (1 URL &rarr; Many Grants)
* **The Reality:** Grant aggregators group multiple distinct funding opportunities under category pages (e.g., `https://opportunitydesk.org/category/grants/` or `https://www.fundsforngos.org/tag/nigeria/`).
* **The Breakdown:** A naive workflow assumes 1 URL = 1 Grant Opportunity. It either extracts only the first grant mentioned or crushes 10 grants into a confusing composite text string.
* **Our Solution:** The LangChain Information Extractor schema strictly defines an array of grant objects (`grants[]`). Downstream, `Resolve Portal & PDF Links` unrolls each array item into its own discrete n8n execution unit. Each grant is scored, pre-filled, and formatted in isolation.

### 4. GMS Normalization: Overcoming the Dead-End Login Wall
* **The Reality:** Modern grantmakers use Grant Management Systems (GMS) like *Grantelope*, *Submittable*, *Fluxx*, or *SmartSimple*. Scraped links frequently point to generic `/login` screens.
* **The Breakdown:** When grant officers click a link from an automated email, they are confronted with a login screen with no registration link, no instructions, and no contact email.
* **Our Solution:** The `Resolve Portal & PDF Links` node inspects URL strings and body text for GMS signatures:
  * Automatically rewrites dead login paths to direct applicant registration endpoints (`https://grantelope.com/registration`).
  * Injects portal submission guidance into the application requirements field.
  * Regex-extracts funder technical assistance emails (`gavi-cso@manniondaniels.com`) directly from scraped payloads to provide immediate escalation channels.

---

## 🏗 End-to-End System Architecture

```mermaid
flowchart TD
    subgraph P1["Phase 1: Multi-Source Discovery & Cascading Deep Scraping"]
        A["Weekly Schedule Trigger<br/>(Mon, 6:00 AM WAT)"] --> B["Source List<br/>(20 Verified Portals & PDFs)"]
        B --> C["Split Out Sources"]
        C --> D1["Firecrawl Scrape<br/>(Primary Portal Crawl)"]
        D1 --> D2["Detect & Extract PDF URL<br/>(Scans for Embedded .pdf Guidance)"]
        D2 --> D{"IF: Has Guidance PDF?<br/>(has_discovered_pdf)"}
        D -->|True: PDF Found| E1["Firecrawl Scrape PDF Guidance<br/>(Deep 20-Page RFP Crawl)"]
        E1 --> F1["Merge PDF Deep Content<br/>(Combines HTML + Deep PDF Context)"]
        F1 --> G["Resolve Portal & PDF Links<br/>(GMS Normalization & Contacts)"]
        D -->|False: Pure HTML| F2["Normalize Scrape Fields"]
        F2 --> H["Remove Duplicates"]
        G --> M1["Merge Scraped Streams"]
        H --> M1
    end

    subgraph P2["Phase 2: AI Information Extraction"]
        M1 --> I["Extract Grant Fields<br/>(@n8n LangChain Info Extractor)"]
        I1["Google Gemini Chat Model<br/>(gemini-1.5-pro, temp: 0)"] -.->|ai_languageModel| I
    end

    subgraph P3["Phase 3: Weighted Scoring & Gatekeeping"]
        I --> J["Score Against Org Profile<br/>(CAMA 2020 6-Component Code Node)"]
        J --> K{"Filter Score >= 60<br/>(Review Floor IF Node)"}
    end

    subgraph P4["Phase 4: Pre-Fill Drafting & Storage"]
        K -->|True: Score >= 60| L["Draft Application Boilerplate<br/>(@n8n LangChain AI Agent)"]
        L1["Google Gemini Chat Model1<br/>(gemini-1.5-pro, temp: 0.2)"] -.->|ai_languageModel| L
        L2["Postgres PGVector Store<br/>(G12-CHI Approved Narratives)"] -.-|ai_tool| L
        L3["Embeddings Google Gemini"] -.->|ai_embedding| L2
        L --> M["Consolidate Weekly Drafts<br/>(Indexed Metadata Aggregation)"]
        M --> N1["Create Weekly Pre-Fill Doc<br/>(Google Docs Node)"]
        N1 --> N2["Insert Pre-Fill Content<br/>(Google Docs Update Operation)"]
    end

    subgraph P5["Phase 5: SplitInBatches Loop & Email Digest"]
        N2 --> O["Loop Node<br/>(SplitInBatches, batchSize: 1)"]
        O -->|Loop Output 1| P["Format Digest Row<br/>(9 Canonical Fields Set Node)"]
        P -->|Loop Back| O
        O -->|Done Output 0| Q["Aggregate Into Digest<br/>(Consolidated Table Payload)"]
        Q --> R["Email Shortlist to Grants Contact<br/>(Send Email SMTP &bull; 'G12 CHI Grant Agent')"]
    end

    subgraph P6["Phase 6: Telemetry & Slack Reporting"]
        R --> S["Log Run Monitoring Stats<br/>(Telemetry & Executive Formatter)"]
        S --> T["Send Run Report to Slack (OAuth)<br/>(Slack Bot OAuth / #grant-report-channel)"]
    end

    classDef trigger fill:#0284c7,stroke:#0369a1,color:#fff;
    classDef ai fill:#7c3aed,stroke:#6d28d9,color:#fff;
    classDef code fill:#059669,stroke:#047857,color:#fff;
    classDef filter fill:#d97706,stroke:#b45309,color:#fff;
    classDef email fill:#e11d48,stroke:#be123c,color:#fff;
    classDef slack fill:#4a154b,stroke:#611f69,color:#fff;
    classDef gdoc fill:#ea4335,stroke:#c5221f,color:#fff;

    class A trigger;
    class I,L,L1,L2,L3,I1 ai;
    class J,F1,G,M,S code;
    class D,K filter;
    class R email;
    class T slack;
    class N1,N2 gdoc;
```

---

## ⚙ The 6-Phase Pipeline Specification

### Phase 1: Discovery & Cascading 2-Stage PDF Scraping
* **Weekly Schedule Trigger:** Fires every Monday at 6:00 AM West Africa Time (`triggerAtDay: [1]`, `triggerAtHour: 6`).
* **Source List:** Contains 20 curated URLs covering multilateral funders, foundation portals, and RFP guidelines:
  1. `Gavi CSO Health Financing Guidance (PDF)`
  2. `Global Fund CCM Operations Guidance (PDF)`
  3. `Gates Foundation Women's Health RFP Guidelines (PDF)`
  4. `Commonwealth Foundation Grants Guidelines (PDF)`
  5. `Opportunity Desk - Health Grants`
  6. `Opportunity Desk - Africa Opportunities`
  7. `FundsforNGOs - Nigeria Funding Opportunities`
  8. `FundsforNGOs - Health Grants`
  9. `FundsforNGOs - Women and Gender Grants`
  10. `FundsforNGOs - Youth Development Grants`
  11. `FundsforNGOs - Africa General Grants`
  12. `Philanthropy News Digest - RFPs`
  13. `Grants.gov Search Database`
  14. `Gavi CSO Funding Opportunities & Guidelines Portal`
  15. `Gavi Civil Society Mechanism Overview`
  16. `Gates Foundation Grand Challenges - Women's Health Call`
  17. `Commonwealth Foundation Open Grants Portal`
  18. `Global Fund - Applying for Funding Portal`
  19. `Global Fund - Country Coordinating Mechanism Funding`
  20. `Wellcome Trust Funding Schemes & Portals`
* **Autonomous Cascading Two-Stage Scraping Architecture:**
  - **Primary Scrape (`Firecrawl Scrape`):** Scrapes all 20 source portals and RFP landing pages to extract clean webpage markdown.
  - **PDF URL Discovery (`Detect & Extract PDF URL`):** Inspects scraped page markdown across all items for embedded `.pdf` guidelines URLs. Sets `has_discovered_pdf = true/false` and captures `discovered_pdf_url`.
  - **Branching Decision (`IF: Has Guidance PDF?`):** Routes items with discovered guidance PDFs to targeted secondary PDF scraping; routes pure HTML listings directly to field normalization.
  - **PDF Deep Scrape (`Firecrawl Scrape PDF Guidance`):** Dispatches secondary targeted Firecrawl scrape to parse the full 20+ page official guidance document into structured markdown.
  - **Deep Context Merge (`Merge PDF Deep Content`):** Combines the funder announcement context with the deep guidance PDF text. Enriches target state coverage (Bayelsa, Sokoto, Zamfara), budget ceilings ($262,000), and CAC compliance rules, using index-safe item pairing.
  - **GMS Resolution (`Resolve Portal & PDF Links`):** Identifies Grantelope, Submittable, and Fluxx portals; rewrites dead login pages to open registration endpoints (`https://grantelope.com/registration`); captures funder inquiry emails (`gavi-cso@manniondaniels.com`).
  - **Stream Consolidation (`Merge`):** Merges PDF-enriched and HTML opportunity streams into a single continuous pipe connected directly to `Extract Grant Fields`.

### Phase 2: AI Information Extraction (LangChain & Gemini)
* **Node:** `@n8n/n8n-nodes-langchain.informationExtractor` (typeVersion 1.2).
* **Model:** Google Gemini (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`, temperature: 0).
* **Extracted Schema (9 Strict Canonical Fields):**
  - `funder_name` (string)
  - `grant_title` (string)
  - `sector` (string)
  - `geography` (string)
  - `budget_min` (number)
  - `budget_max` (number)
  - `deadline` (string: YYYY-MM-DD)
  - `eligibility_text` (string)
  - `application_url` (string)
* **Anti-Hallucination Guardrail:**
  > *"CRITICAL RULES: Return null for anything not explicitly stated in the source text — never guess or infer a value. If no grants are found, return {\"grants\": []}."*

### Phase 3: Weighted Scoring & The CAMA Legal-Status Trap
* **Node:** `Score Against Org Profile` (Code Node, typeVersion 2).
* **Scoring Weights:** 30% Mission, 20% Geography, 20% Organization, 15% Grant Size, 10% Experience, 5% Deadline.
* **CAMA 2020 501(c)(3) Trap Check:**
  ```javascript
  const requires501c3 = /(501\(c\)\(?3\)?|501c3|section 501\(c\)\(3\))/i.test(combinedText);
  const requiresUkCharity = /(uk[- ]registered charity|registered with the charity commission)/i.test(combinedText);
  const hasEquivalentClause = /(equivalent|foreign equivalent|international equivalent|local ngo registration|incorporated trustees|cama)/i.test(combinedText);

  if ((requires501c3 || requiresUkCharity) && !hasEquivalentClause) {
    isDisqualified = true;
    flags.push('disqualified', 'legal_status_trap_incompatible_registration');
    disqualifyReason = 'Hard-fail: Requires US 501(c)(3) or UK charity registration with no international equivalent clause (incompatible with Incorporated Trustees under CAMA).';
  }
  ```
* **Archival Past-Year Filter:** Excludes closed historical aggregator listings (e.g. 2016, 2023) so outdated calls never enter the shortlist.
* **Gatekeeper IF Node (`Filter Score >= 60`):** Only opportunities scoring $\ge 60$ points proceed to Phase 4.

### Phase 4: AI Application Proposal Pre-Filler & Google Docs Sync
* **Node:** `@n8n/n8n-nodes-langchain.agent` (typeVersion 1.7) connected to `Google Gemini Chat Model1`.
* **Vector Store Tool:** `@n8n/n8n-nodes-langchain.vectorStorePGVector` backed by `Embeddings Google Gemini` for retrieval of G12-CHI approved project narratives.
* **6 Standardized Boilerplate Proposal Sections:**
  1. *Organization History, Governance and Mission*
  2. *Past Performance and Track Record*
  3. *Beneficiary Reach and Community Impact*
  4. *Past Grant Narrative and Organizational Capacity*
  5. *Proposed Project Logic and Alignment*
  6. *Budget Narrative and Financial Stewardship*
* **AI Safety Rule:** Mandatory prefix `[DRAFT — verify before use]`. Zero fabrication of facts, beneficiary counts, or budget figures.
* **Google Docs Integration:**
  - `Consolidate Weekly Drafts`: Maps each pre-fill narrative to its exact opportunity metadata by index.
  - `Create Weekly Pre-Fill Doc`: Generates a Google Document in the designated Drive folder.
  - `Insert Pre-Fill Content`: Inserts the structured boilerplate narratives into the created document.

### Phase 5: SplitInBatches Loop & Executive Email Digest
* **Loop Architecture:** Native `SplitInBatches` node (`batchSize: 1`).
  - Output 1 (`loop`): Enters `Format Digest Row` to construct the canonical 9-field row.
  - Returns back to `Loop Node` until all items are processed.
  - Output 0 (`done`): Fires `Aggregate Into Digest`.
* **Executive Email Digest (`Email Shortlist to Grants Contact`):**
  - Sends a responsive, inline-CSS HTML dashboard to the Development Director.
  - Highlights urgency with `<span style="background:#fee2e2; color:#991b1b;">🚨 URGENT: X Days Left</span>` badges for deadlines within 14 days.
  - Includes 1-click links to the generated Google Doc Pre-Fill and official Funder Portal.

### Phase 6: Telemetry, Observability & Incident Management
* **Run Monitoring (`Log Run Monitoring Stats`):** Code Node calculating total evaluated, shortlisted, and urgent counts.
* **Slack Report (`Send Run Report to Slack (OAuth)`):** Pushes execution summary directly to `#grant-report-channel`.
* **Incident SRE Workflow (`G12_CHI_Error_Handler_Slack_Workflow.json`):** Dedicated n8n Error Trigger workflow that intercepts node failures, parses error stack traces, and alerts the engineering team on Slack with execution IDs.

---

## ⚖ Rigorous Scoring Framework & Decision Matrix

### 100-Point Component Breakdown

| Component | Weight | Max Pts | G12-CHI Scoring Logic |
| :--- | :---: | :---: | :--- |
| **1. Mission / Program Alignment** | **30%** | **30** | **30 pts**: Core match (HIV, maternal health, youth health, immunisation, primary care).<br/>**24 pts**: Single core match.<br/>**15 pts**: Broader health/WASH.<br/>**8 pts**: Youth/education.<br/>**0 pts**: Unrelated sector. |
| **2. Geographic Eligibility** | **20%** | **20** | **20 pts**: Nigeria, FCT, Bayelsa, Sokoto, Zamfara, North-Central.<br/>**17 pts**: West Africa, Sub-Saharan Africa.<br/>**15 pts**: Global, LMICs, Commonwealth.<br/>**0 pts**: Excludes Nigeria. |
| **3. Organization Eligibility** | **20%** | **20** | **20 pts**: Incorporated Trustees, CAMA, Nigerian NGO/CSO/CBO.<br/>**18 pts**: Non-profit with foreign equivalent clause.<br/>**0 pts**: Strict 501(c)(3) or for-profit only. |
| **4. Grant-Size Compatibility** | **15%** | **15** | **15 pts**: Overlaps G12-CHI target range (\$25,000–\$150,000).<br/>**12 pts**: Ceiling within \$280,000 (accommodates Gavi \$262k).<br/>**5 pts**: Micro-grant <\$15k.<br/>**3 pts**: Budget >\$1M. |
| **5. Relevant Experience** | **10%** | **10** | **10 pts**: Documented experience in community outreach, immunisation, HIV.<br/>**7 pts**: Health education, digital health, referral pathways.<br/>**4 pts**: General NGO capacity. |
| **6. Deadline Feasibility** | **5%** | **5** | **5 pts**: $\ge 30$ days remaining.<br/>**4 pts**: 14–29 days remaining.<br/>**2 pts**: 0–13 days remaining (`urgent` flag).<br/>**0 pts**: Expired deadline. |

### Classification Tiers & Decision Rules
* **Strong Match (80–100 Points):** Priority 1. High programmatic alignment, compatible budget, eligible geography. Automatically pre-filled and shortlisted.
* **Review Required (60–79 Points):** Priority 2. Promising fit with partial alignment or missing clauses requiring human verification. Shortlisted.
* **Low Match (<60 Points):** Filtered out. Does not advance to pre-filling or weekly shortlist.
* **Disqualified (0 Points):** Hard-fail disqualification triggered. Excluded immediately.

### Hard-Fail Disqualification Matrix
1. **Incompatible Registration (CAMA Trap):** Requires US 501(c)(3) or UK charity with no international equivalent clause.
2. **Entity Restriction:** Restricted to for-profit companies, governments, or universities only.
3. **Geographic Mismatch:** Permitted geography strictly excludes Nigeria and West Africa.
4. **Individual Grants:** Restricted to individual researchers, scholarships, or fellowships.
5. **Operating History:** Requires 10+ years of continuous operation (G12-CHI was founded in 2021).
6. **Operating Budget:** Mandates annual operating budget exceeding USD 1,000,000 (G12-CHI budget is \$180,000).
7. **Capital Campaign:** Fund is exclusively for capital campaigns, land purchase, or brick-and-mortar building acquisition.
8. **Archival Listing:** Closed opportunities from past years (e.g. 2016, 2023).

---

## 📊 Canonical Grant-Matching Data Schema (18 Fields)

| # | Canonical Field Name | Type | Description |
| :-: | :--- | :---: | :--- |
| 1 | `Grant ID/name` | string | Official title or name of the grant opportunity. |
| 2 | `Funder` | string | Name of the funding foundation, government agency, or grantmaker. |
| 3 | `Source URL` | string | URL of the page or database listing where the grant was discovered. |
| 4 | `Application URL` | string | Direct link or URL to the official application portal or RFP guidelines. |
| 5 | `Guidance PDF URL` | string | Direct link to downloadable RFP guidance document or guidelines PDF. |
| 6 | `Contact Email` | string | Official inquiry or support email address provided by the funder. |
| 7 | `Description/purpose` | string | Summary of the funding call objectives and programmatic scope. |
| 8 | `Sector` | string | Primary domain or sector (e.g. Immunisation, HIV, Maternal Health). |
| 9 | `Eligible organization type` | string | Verbatim eligibility text regarding legal registration and applicant entity. |
| 10 | `Eligible geography` | string | Eligible countries, states, or regions. |
| 11 | `Target beneficiaries` | string | Intended target population (e.g. underserved communities, women, youth). |
| 12 | `Minimum/maximum grant` | string | Funding ceiling and floor formatted in USD (e.g. "Up to \$262,000"). |
| 13 | `Deadline` | string | Application deadline formatted as YYYY-MM-DD or Rolling Basis. |
| 14 | `Application requirements` | string | Specific submission requirements, portal guidelines, and required attachments. |
| 15 | `Eligibility restrictions` | string | Detailed restrictions, exclusions, and disqualifying conditions. |
| 16 | `Extracted evidence` | string | Audit trail of raw extracted text supporting the evaluation. |
| 17 | `Eligibility status` | enum | `Eligible` \| `Needs Review` \| `Low Match` \| `Disqualified`. |
| 18 | `Fit score` | number | Deterministic weighted score from 0 to 100. |

---

## 🧪 Verification Suite & 11 Evaluation Scenarios

The automated test engine [`test_workflow.js`](file:///c:/Users/anuaf/Documents/Documents/AI&ML%20TechCrush/AI%20Automation/Materials/projects/capstone%20project/Capstone-Project%20clone/test_workflow.js) validates `G12_CHI_Multi_Grant_Workflow.json` against all 11 real-world scenarios:

```bash
node test_workflow.js
```

### Verification Results

```text
======================================================
Validating Workflow: G12_CHI_Multi_Grant_Workflow.json
======================================================
✔ JSON is 100% valid!
Total nodes in workflow: 36
Unique node names: 36
✔ All connections reference existing nodes by exact name!
✔ [PASS] Detect & Extract PDF URL correctly scans all items and tags PDF discoveries!
✔ IF: Has Guidance PDF? condition expression: ={{ $json.has_discovered_pdf }}
✔ [PASS] User screenshot Gavi CFP successfully routes to TRUE branch (hasPdf = true)!
✔ [PASS] Merge node successfully connects to Extract Grant Fields (pipeline continuity verified)!
✔ [PASS] Scenario 1: 1. Strong Nigerian health match
✔ [PASS] Scenario 2: 2. Nigeria/geography mismatch (Kenya only)
✔ [PASS] Scenario 3: 3. Operating budget exceeding threshold ($1.5M)
✔ [PASS] Scenario 4: 4. Non-aligned sector (Clean water infrastructure)
✔ [PASS] Scenario 5: 5. Grant size below minimum ($5k)
✔ [PASS] Scenario 6: 6. Expired deadline
✔ [PASS] Scenario 7: 7. Review-tier grant (Partial fit: Youth education in Nigeria)
✔ [PASS] Scenario 8: 8. Disqualified entity type (For-profit organizations only)
✔ [PASS] Scenario 9: 9. Legal-status trap: 501(c)(3) WITH INTERNATIONAL EQUIVALENT CLAUSE (MUST PASS)
✔ [PASS] Scenario 10: 10. Legal-status trap: 501(c)(3) ONLY WITH NO EQUIVALENT (SHOULD HARD-FAIL)
✔ [PASS] Scenario 11: 11. Gavi CSO funding mechanism: Nigeria (Sub-national immunisation & PHC)
✔ [PASS] 11/11 Scoring test scenarios passed successfully!

======================================================
Validating Workflow: G12_CHI_Error_Handler_Slack_Workflow.json
======================================================
✔ JSON is 100% valid!
Total nodes in workflow: 4
Unique node names: 4
✔ All connections reference existing nodes by exact name!
✔ [PASS] Error Diagnostic Scenario 1: E1. Google Gemini API 400 Invalid API Key Error
✔ [PASS] Error Diagnostic Scenario 2: E2. Web Scraping Network Timeout / Fetch Failed
✔ [PASS] Error Diagnostic Scenario 3: E3. Unsupported Model Selection (gemini-3 preview)
✔ [PASS] Error Diagnostic Scenario 4: E4. Google AI Studio 429 Quota Exceeded
✔ [PASS] 4/4 Error diagnostic test scenarios passed successfully!

🎉 ALL WORKFLOW CHECKS & SCENARIOS PASSED WITH 100% ACCURACY!
```

---

## 🚀 Deployment & Credential Configuration Runbook

### Step 1: Import Workflow into n8n
1. Open your n8n workspace (v1.x+ self-hosted or n8n Cloud).
2. Go to **Workflows** &rarr; **Add Workflow** &rarr; click `...` &rarr; **Import from File**.
3. Select `G12_CHI_Multi_Grant_Workflow.json`.
4. Import `G12_CHI_Error_Handler_Slack_Workflow.json` and configure it as the **Error Workflow** under **Workflow Settings** (`Settings` &rarr; `Error Workflow`).

### Step 2: Configure Credentials in n8n Credential Store

| Node in Workflow | Credential Name | Service / Auth Type | Configuration Guide |
| :--- | :--- | :--- | :--- |
| `Firecrawl Scrape` & `Firecrawl Scrape PDF Guidance` | `Firecrawl API` | Header Auth | Header Name: `Authorization`, Value: `Bearer <your-firecrawl-key>` |
| `Google Gemini Chat Model` & `Model1` | `Google Gemini API account` | `googlePalmApi` | Enter your Google Gemini API Key |
| `Postgres PGVector Store` | `PostgreSQL PGVector account` | `postgres` | Host, Database, User, Password, Port (5432) |
| `Create Weekly Pre-Fill Doc` & `Insert Pre-Fill Content` | `Google Docs account` | `googleDocsOAuth2Api` | Connect Google Docs OAuth2 |
| `Email Shortlist to Grants Contact` | `SMTP account` | `smtp` | Host: `smtp.gmail.com`, Port: 465 (SSL/TLS), User & Google App Password |
| `Send Run Report to Slack (OAuth)` | `Slack account` | `slackOAuth2Api` | Connect Slack Bot OAuth2 with `#grant-report-channel` |

### Step 3: Set Environment Variables (Optional)
* `DEVELOPMENT_DIRECTOR_EMAIL`: Sets the recipient for the weekly executive shortlist digest.
* `SENDER_EMAIL`: Sets the sending address for custom organizational email delivery.

---

## 📁 Repository File Catalog & Documentation Matrix

```text
Capstone-Project/
├── README.md                                                 # [Flagship] Complete System Delivery Documentation
├── G12_CHI_Multi_Grant_Workflow.json                         # [Production] 36-Node Unified Autonomous Pipeline
├── G12_CHI_Error_Handler_Slack_Workflow.json                 # Autonomous Slack SRE Error Handler
├── test_workflow.js                                          # Automated 11-Scenario Verification Engine
├── G12-CHI Grant— Project Charter & Scope.md                 # Project Charter, Scope, & Stakeholder Alignment
├── G12-CHI — Current-State & Process Analysis.md             # Baseline Operational & Process Bottleneck Analysis
├── G12_CHI_PRD.md                                            # Product Requirements Document (PRD v2.0)
├── G12_CHI_Technical_Architecture_Workflow_Specification.md  # Detailed Technical & Node-by-Node Specification
├── G12_CHI_Data_AI_Specification.md                          # Data Models, Extractor Prompts & Vector Store RAG
├── G12_CHI_Grant_Eligibility_Scoring_Specification.md        # Scoring Algorithm, Weights & Hard-Fail Logic
├── G12_CHI_Testing_Validation_Deployment_Plan.md             # QA Testing Protocols & Production Deployment Runbook
└── G12_CHI_Organization_Profile.md                           # Formal G12-CHI Institutional Profile
```

---

## 👥 Engineering & Delivery Credits

* **Project:** Capstone Group 12 Grant Discovery & Application Automation
* **Client Organization:** G12 Community Health Initiative (G12-CHI, Abuja, Nigeria)
* **Lead System Architect:** Capstone Engineering Team
* **Platform:** n8n Workflow Automation Platform (v1.x)
* **Status:** Verified, Sanitized & Approved for Production Delivery
