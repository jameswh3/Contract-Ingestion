# Contract Management MVP
**Industry: Upstream Oil & Gas  |  SharePoint / Local Files → Extraction → Dataverse → AI Agent (via MCP)**

---

## 1 · Overall Architecture

| Layer | Technology | Role |
|---|---|---|
| **Source** | SharePoint Online (Path A) or local filesystem (Path B) | Stores contract PDFs / DOCXs |
| **Ingestion** | Python (notebook) | Enumerate, read/download, deduplicate, extract |
| **Store** | Microsoft Dataverse | Curated, queryable contract data |
| **Agent** | Copilot + Dataverse MCP | Answers natural-language questions at runtime |

```mermaid
flowchart TD
    subgraph Ingestion["Ingestion Pipeline (Python Notebook)"]
        A1[list_sharepoint_contract_files<br/>Path A · SharePoint] --> B[ingest_documents<br/>ContentHash idempotency]
        A2[list_local_contract_files<br/>Path B · Local] --> B
        B --> C[extract_text<br/>Azure Doc Intelligence / pdfminer fallback]
        C --> D[extract_clauses<br/>Clause · ClauseType · EvidenceSnippet<br/>exit terms + financial penalties]
        D --> F[quality_checks<br/>ReviewItem for low-confidence rows]
    end

    subgraph Sources["Source Systems"]
        SP[(SharePoint Online<br/>Document Libraries)]
        FS[(Local Filesystem<br/>./data or custom path)]
    end

    subgraph Store["Microsoft Dataverse"]
        direction TB
        T1[Contract<br/>incl. source ref + ContentHash]
        T2[ContractParty<br/>LegalName + NormalizedName on row]
        T3[Clause / ClauseType<br/>exit terms + financial penalties + dates]
        T4[EvidenceSnippet]
        T5[ContractRelationship<br/>addendum / amendment links]
        T6[ReviewItem]
    end

    subgraph Agent["AI Agent Layer"]
        MCP[Dataverse MCP Server]
        AI[Copilot / Agent Chat]
    end

    SP --"Graph API"--> A1
    FS --"direct file read"--> A2
    F --"Dataverse Web API<br/>upsert / patch"--> Store
    MCP --"OData queries"--> Store
    AI --"natural language"--> MCP
```

---

## 2 · Data Model

```mermaid
erDiagram
    CONTRACT {
        string  ContractNumber     "alternate key"
        string  Title
        string  Type               "see enum below"
        string  Status             "see enum below"
        date    EffectiveStartDate
        date    EffectiveEndDate
        date    ExecutionDate
        date    TerminatedDate
        bool    IsSuperseded
        money   TotalContractValue
        string  CurrencyCode
        string  GoverningLaw
        string  SharePointUrl      "source URL or local path"
        string  ContentHash        "SHA-256 idempotency key"
        string  IngestionStatus    "see enum below"
    }
    CONTRACT_PARTY {
        guid    ContractId         FK
        string  LegalName
        string  NormalizedName     "agent join key"
        string  Role               "see enum below"
        bool    IsPrimary
    }
    CLAUSE_TYPE {
        string  Name               "alternate key"
        string  Category           "see enum below"
    }
    CLAUSE {
        guid    ContractId         FK
        guid    ClauseTypeId       FK
        string  SectionNumber
        string  ClauseText
        float   ExtractConfidence
        date    ClauseEffectiveStart
        date    ClauseEffectiveEnd
        string  TerminationType    "see enum below"
        int     NoticePeriodDays
        int     CurePeriodDays
        string  RestrictionsText
        string  PenaltyType
        string  PenaltyFormulaText
        float   PercentOfValue
        money   FixedAmount
        money   FloorAmount
        money   CapAmount
        string  PenaltyBasis       "see enum below"
        string  PenaltyLogic       "see enum below"
        float   PenaltyConfidence
        decimal QuantityValue
        string  UnitOfMeasure      "see enum below"
    }
    EVIDENCE_SNIPPET {
        guid    ContractId         FK
        guid    ClauseId           FK
        string  QuotedText
        int     PageNumber
        string  ExtractionMethod   "see enum below"
    }
    CONTRACT_RELATIONSHIP {
        guid    ParentContractId   FK
        guid    ChildContractId    FK
        string  RelationshipType   "see enum below"
        int     PrecedenceRank     "higher overrides parent"
    }
    REVIEW_ITEM {
        string  EntityName
        guid    RecordId
        string  ContractId         "parent contract link"
        string  IssueType          "see enum below"
        string  IssueDetail
        float   Confidence
        string  Status             "see enum below"
        string  AssignedTo
    }

    CONTRACT           ||--o{ CONTRACT_PARTY        : "has party"
    CONTRACT           ||--o{ CLAUSE                : "contains"
    CLAUSE_TYPE        ||--o{ CLAUSE                : "typed as"
    CLAUSE             ||--o{ EVIDENCE_SNIPPET      : "cited by"
    CONTRACT           ||--o{ EVIDENCE_SNIPPET      : "sourced from"
    CONTRACT           ||--o{ CONTRACT_RELATIONSHIP : "parent in"
    CONTRACT           ||--o{ CONTRACT_RELATIONSHIP : "child in"
```

### Enumerations

| Field | Values |
|---|---|
| `Contract.Type` | `VendorConsumption` · `VendorParts` · `VendorServices` · `CustomerSale` · `NDA` · `MSA` · `JointOperatingAgreement` · `TransportationAgreement` · `RoyaltyAgreement` · `AffiliateAgreement` · `LicenseAgreement` · `DistributorAgreement` · `EndorsementAgreement` · `FranchiseAgreement` · `JointVentureAgreement` · `MarketingAgreement` · `NonCompeteAgreement` · `Other` |
| `Contract.Status` | `Draft` · `Active` · `Expired` · `Terminated` · `Superseded` |
| `Contract.IngestionStatus` | `Pending` · `Extracted` · `Failed` · `Skipped` |
| `ContractParty.Role` | `Vendor` · `Customer` · `Operator` · `Subcontractor` · `JVPartner` |
| `ClauseType.Category` | `Termination/Exit` · `Financial` · `Liability` · `Commitment` · `Exclusivity` · `General` |
| `Clause.TerminationType` | `Convenience` · `ForCause` · `MutualConsent` · `Regulatory` · `ForceMajeure` |
| `Clause.PenaltyBasis` | `TotalContractValue` · `RemainingValue` · `AnnualFees` · `MinimumVolume` |
| `Clause.PenaltyLogic` | `GREATER_OF` · `LESSER_OF` · `FIXED_PERCENT` · `FIXED_AMOUNT` · `FORMULA` |
| `Clause.UnitOfMeasure` | `Dth` · `BBL` · `Mcf` · `kWh` · `USD` |
| `EvidenceSnippet.ExtractionMethod` | `pdfminer` · `doc-intelligence` · `ocr` |
| `ContractRelationship.RelationshipType` | `MSA_of` · `Addendum_to` · `Amendment_to` · `Extension_of` |
| `ReviewItem.IssueType` | `LOW_CONFIDENCE` · `UNRESOLVED_FORMULA` · `INGESTION_STUCK` |
| `ReviewItem.Status` | `Open` · `Resolved` · `Acknowledged` |

---

## 3 · Ingestion + Extraction Sequence

```mermaid
sequenceDiagram
    participant NB as Notebook
    participant Graph as MS Graph API
    participant DocAI as Azure Doc Intelligence
    participant DV as Dataverse

    alt PIPELINE_MODE = sharepoint (Path A)
        NB->>Graph: List files in SharePoint library
        Graph-->>NB: File list (name, webUrl, eTag)
        NB->>NB: Download file bytes via Graph /content
    else PIPELINE_MODE = local (Path B)
        NB->>NB: Walk LOCAL_CONTRACTS_PATH for PDF/DOCX
    end
    NB->>NB: SHA-256 ContentHash
    NB->>DV: Query Contract by source identifier (URL or path)
    DV-->>NB: Existing row + stored ContentHash
    alt Hash unchanged
        NB->>NB: Skip (idempotent)
    else New or changed file
        NB->>DocAI: Analyze document (PDF/DOCX)
        DocAI-->>NB: Pages + extracted text
        NB->>NB: extract_clauses() — classifies type, exit terms, financial penalties in one pass
        NB->>DV: Upsert Contract row (URL + hash + metadata)
        NB->>DV: Upsert ContractParty rows (LegalName + NormalizedName + Role)
        NB->>DV: Upsert Clause rows (ClauseType + exit fields + penalty fields + dates + EvidenceSnippet)
        NB->>DV: Create ReviewItem for low-confidence items
    end
```

---

## 4 · Schema Design Decisions

| Decision | Rationale |
|----------|-----------|
| `Contract` stores `SharePointUrl`, `ContentHash`, and `IngestionStatus` directly | Preserves idempotency and traceability back to the source file without an additional document table. |
| Addendums and amendments are separate `Contract` rows linked via `ContractRelationship` | Each document is independently extractable; `PrecedenceRank` on the relationship edge lets the agent resolve which clause version is currently active. |
| Exit/termination and financial penalty fields are nullable columns on `Clause` | Eliminates join depth for the most common agent query path. A clause with no termination logic has null exit fields; a clause with no financial impact has null penalty fields. |
| `ClauseEffectiveStart` / `ClauseEffectiveEnd` on `Clause` | Addendum clauses carry their own date range independent of the parent contract, enabling the agent to reason about which clause version is active at a given point in time. |
| `LegalName` and `NormalizedName` live on `ContractParty` | Vendor names vary across documents; `NormalizedName` is the canonical join key for "Vendor X" queries. |
| `IsSuperseded` (bool) on `Contract` | Makes the "currently effective" filter unambiguous and index-friendly alongside `Status = Superseded`. |
| `TerminatedDate` on `Contract` | `Status = Terminated` alone does not bound the effective date range; an explicit date is required for agent filtering. |
| `PenaltyLogic` enum (`GREATER_OF \| LESSER_OF \| FIXED_PERCENT \| FIXED_AMOUNT \| FORMULA`) | Captures comparative penalty logic as a structured field so the agent can reason over it without parsing free-text formula strings. |
| `QuantityValue` + `UnitOfMeasure` on `Clause` | Volumetric obligations (e.g., MDQ = 23,000 Dth) are represented as a typed quantity + unit pair, enabling volume-commitment queries without parsing `ClauseText`. Both fields are nullable. |
| `Exclusivity` in `ClauseType.Category` | Distributor, Franchise, and Reseller contracts contain exclusive-territory grants that would be obscured under `General`; a dedicated category keeps agent queries unambiguous. |
| `Contract.Type` covers 9 O&G-core values and 8 general commercial values (+ `Other`) | Derived from sampling 27 contract folders. `VendorConsumption` covers take-or-pay and minimum volume commitments. `JointOperatingAgreement` is kept distinct from `JointVentureAgreement` — JOA is O&G-specific (co-working interest); JVA is general commercial. |
| `TerminationType` includes `Regulatory` and `ForceMajeure` | Both are common termination triggers in upstream O&G contracts and warrant first-class values rather than free-text. |

---

## 5 · Contract Types

Types are validated against 27 contract folders sampled from the data library. O&G-core types are listed first; general commercial types follow.

### 5a · O&G Core Types

| Type | Examples | Key Clause Categories |
|---|---|---|
| `VendorConsumption` | Take-or-pay gas supply, minimum volume water disposal | Commitment, Termination/Exit, Financial |
| `VendorParts` | Tubular goods, wellhead equipment, chemicals, manufacturing | Warranty, Delivery, Termination/Exit |
| `VendorServices` | Drilling, completion, wireline, consulting, maintenance, hosting, outsourcing, agency | Scope of Work, Liability, Termination/Exit, Financial |
| `CustomerSale` | Crude oil / NGL / gas sales, condensate purchase | Pricing, Volume, Delivery, Force Majeure, Financial |
| `NDA` | Confidentiality agreements with vendors, partners, JV counterparties | Confidentiality, Term, Termination/Exit |
| `MSA` | Master service agreements governing child SOW / PO contracts | Liability, Indemnity, Termination/Exit, General |
| `JointOperatingAgreement` | JOA / POSA for co-working interests in a well or field | Commitment, Liability, Force Majeure, Financial |
| `TransportationAgreement` | Pipeline, gathering, or trucking transport contracts | Commitment, Exclusivity, Termination/Exit, Financial |
| `RoyaltyAgreement` | Mineral rights royalty and overriding royalty interest agreements | Financial, Commitment, General |

### 5b · General Commercial Types

| Type | Examples | Key Clause Categories |
|---|---|---|
| `AffiliateAgreement` | Merger affiliate shareholder agreements, marketing affiliate programs (referral fees) | Financial, Commitment, Termination/Exit |
| `LicenseAgreement` | IP assignment, content licenses, license + development + commercialization agreements | Financial, Commitment, Exclusivity, Termination/Exit |
| `DistributorAgreement` | Exclusive multi-territory distributors, software resellers, authorized dealers | Exclusivity, Commitment, Financial, Termination/Exit |
| `EndorsementAgreement` | Celebrity / athlete endorsements, promotional spokesperson agreements | Financial, Commitment, Termination/Exit |
| `FranchiseAgreement` | Franchise license, territory grants, training and operations obligations | Exclusivity, Financial, Commitment, Termination/Exit |
| `JointVentureAgreement` | Joint ventures, cooperation agreements, strategic alliances / research collaborations | Commitment, Financial, Liability, Termination/Exit |
| `MarketingAgreement` | Co-branding, event sponsorships, marketing and distribution agreements | Financial, Commitment, Termination/Exit |
| `NonCompeteAgreement` | Non-competition and non-solicitation agreements (seller / employee restrictions) | Commitment, Termination/Exit, General |
| `Other` | Administrative filings, joint-filing agreements, ancillary instruments | General |

---

## 6 · Agent Query Playbook

See **`04_analysis.ipynb`** for the four canonical natural-language query patterns (expiring agreements, exit-penalty exposure, volume commitments, vendor consolidation) and the MCP connectivity check.

---

## 7 · Dataverse MCP Readiness Check

In Copilot / agent chat, run: **"List available MCP tools"**

If Dataverse MCP tools appear, the environment is ready. If not:

1. **Enable the feature** — Power Platform Admin Center → Environments → *your env* → Settings → Features → **Dataverse MCP** = On
2. **Allowlist the app** — Add the Azure AD client ID to the Dataverse MCP allowed-client list in environment settings
3. **Retry** — Re-run "List available MCP tools" (allow a few minutes for propagation)

The MCP readiness cell lives in `04_analysis.ipynb`.

---

## 8 · Notebook Run Order

The pipeline is split into focused notebooks. Run them in the numbered order shown below.

| # | Notebook | Purpose | Run frequency |
|---|---|---|---|
| 00 | `00_entra_app_registration.ipynb` | Create & configure the Entra ID App Registration (device-code flow, Graph + Dataverse delegated permissions) | **Once** — before any other notebook |
| 01 | `01_auth_config.ipynb` | Shared auth foundation — loads `.env`, defines token helpers, verifies both endpoints. All notebooks call `%run 01_auth_config.ipynb` to inherit these globals. | Auto-loaded by every notebook via `%run` |
| 02 | `02_provisioning.ipynb` | Programmatically creates all 7 Dataverse tables + lookup relationships from `schema/*.json`. Idempotent — safe to re-run. | **Once** — after Entra setup; re-run only when schema changes |
| 03 | `03_processing.ipynb` | End-to-end ingestion pipeline — enumerate files (SharePoint or local), hash-check, extract text (Azure Doc Intelligence / pdfminer fallback), extract clauses (Azure OpenAI structured output), upsert to Dataverse, generate ReviewItems. | **Recurring** — run whenever new contracts arrive |
| 04 | `04_analysis.ipynb` | Agent Query Playbook — four canonical O&G query patterns (expiring agreements, exit penalties, volume commitments, vendor consolidation) plus Dataverse MCP connectivity check. | Reference / on-demand |
| 05 | `05_contract_review.ipynb` | Interactive contract browser — dropdown-driven UI that loads a contract's clause inventory, evidence snippets, and review items from Dataverse. | On-demand |

> `contract_management_mvp.ipynb` is the original monolithic notebook retained for reference. The numbered notebooks above supersede it.

---

## 9 · File Structure

```
Contract Management/
├── README.md                           ← Architecture, schema decisions, agent playbook
├── 00_entra_app_registration.ipynb     ← One-time Entra App Registration setup
├── 01_auth_config.ipynb                ← Shared auth foundation (loaded by all notebooks)
├── 02_provisioning.ipynb               ← One-time Dataverse table provisioning
├── 03_processing.ipynb                 ← Recurring ingestion & extraction pipeline
├── 04_analysis.ipynb                   ← Agent query playbook & MCP readiness check
├── 05_contract_review.ipynb            ← Interactive contract browser
├── contract_management_mvp.ipynb       ← Original monolithic notebook (reference only)
├── requirements.txt                    ← Python dependencies
├── .env.example                        ← Config template (no secrets – copy to .env)
├── .gitignore                          ← Excludes .venv/, .env, __pycache__, etc.
├── schema/
│   ├── 01_clausetype.json              ← ClauseType table definition
│   ├── 02_contract.json                ← Contract table definition
│   ├── 03_reviewitem.json              ← ReviewItem table definition
│   ├── 04_contractparty.json           ← ContractParty table definition
│   ├── 05_contractrelationship.json    ← ContractRelationship table definition
│   ├── 06_clause.json                  ← Clause table definition
│   ├── 07_evidencesnippet.json         ← EvidenceSnippet table definition
│   └── relationships.json             ← Lookup relationship definitions (all tables)
└── data/
    └── _sample_review.txt              ← 1200-char contract samples from 27 folder types (schema validation)
```
