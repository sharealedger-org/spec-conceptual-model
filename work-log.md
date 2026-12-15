# Conceptual Model — Work Log

This file records open work items, session notes, and follow-on tasks at the
repo level. Project-specific work is tracked in each project's own `log.md`
and `todo.md`. Items here concern the framework layer, repo structure, and
cross-cutting concerns.

---

## Session: 2026-12-15 (follow-on) — Pull and reevaluation after milm-reporting-views update

### Work completed this session

Pulled ledger-lab `milm-reporting-views` branch (`f2dd606` → `740afd7`), resolved one merge conflict
in `tracks/D-experiment/aim/STATUS.md` (upstream governance notice + stashed local session note),
then reevaluated the conceptual model against the new material.

Key new material in the pull:
- AIM1–5 formally closed by owner decision (2026-12-10); MILM now the primary AI focus
- MILM Insight Score / Insight Seeding design — a per-cell, question-free distortion measure
- Encoder/JPEG analogy fully articulated in MILM_STRUCTURAL_LOSS_DESIGN.md
- Phase 2 Research Question document — four-claim AI contribution hierarchy
- Enriched Virginia corpus plan — no-party rows replaced by generated rows with stable IDs
- Virginia full-corpus run completed 2026-12-15 (`va_rc=0`, build `9fc1386`)
- CCP and AIM formally separated as distinct programmes with separate runs
- View E (vendor-year events summary) and event-record output from posting CKB pass

Additional changes made to the conceptual model based on the reevaluation:

- **`framework/event-ledger-and-posting-architecture.md`** — added:
  - The encoder/JPEG analogy section with the posting key as quantization table, three nested
    resolution levels, and the two independent claims (structural = architectural, empirical = measured)
  - The Insight Score concept (Event Insight + Pivot Insight; cold-start pointer, not diagnosis)
  - The Yahoo vs. Google framing section
  - One new open question (Insight Score grain and sharing in inter-enterprise context)

- **`SHAREALEDGER-VISION.md`** — added the four-claim AI contribution hierarchy (information
  survives → method uses it → helps on a task → improves a decision) with the note that each
  level requires distinct evidence and level 4 may not be presented as level 1 evidence.

- **`framework/open-accounting-model-brief.md`** — same four-claim hierarchy added to Branch 8.

- **`framework/open-accounting-framework.md`** — added the **Instrument Identity Gap** as a named
  implementation pitfall under the physical systems section: placeholder IDs, unattributed category,
  distinction from narrow posting keys, and the controlled-replacement audit trail requirement.

### Open items added from this session

- [ ] The two-mode AIM Blindness Rule (AGENTS.md, `milm-reporting-views`) creates a distinction
  between mode-1 (build) and mode-2 (AI analysis) sessions. Consider whether this distinction
  deserves a paragraph in the conceptual model's AI section — it's a governance pattern for
  keeping training data untainted by its own evaluator.
- [ ] Views F and G (reduced views from the posting pass) and the event-record output are new
  output types worth reviewing once their specs are finalized. They may motivate a revision to
  the canonical vs. analytical persistence table.

---

## Session: 2026-12-15 — Ledger Lab review; new posting architecture framework document

### Work completed this session

- Surveyed ledger-lab repository for conceptual content not yet captured in the conceptual model.
  Identified ten concepts present in Ledger Lab docs but absent or underdeveloped here (posting as
  lossy compression, TDS/IL design axis, posting-key trade-off, CAR decoupling, single-pass
  universality, Net Income as posting-layer fact, multi-process topology, canonical vs. analytical
  persistence, the three-model experiment framework, and the structural vs. empirical AI claim
  distinction).

- Created **`framework/event-ledger-and-posting-architecture.md`** — new framework document
  explaining the information-theoretic motivation for the event-native architecture:
  - Posting as lossy compression (structural information destruction, not a system defect)
  - The TDS vs. Instrument Ledger design axis (what each keeps and processes)
  - The posting-key trade-off: narrow-key fallback cost vs. wide-key combinatorial explosion
  - The interior minimum and why it exists
  - The Contract Attributes Record (CAR) and the decoupling principle (completeness without key widening)
  - Single-pass universality as a testable architectural claim
  - The canonical vs. analytical persistence decision rule (table of record types)
  - Multi-business-process CKB topology
  - The relationship between information destruction and the AI substrate quality claim

- Refreshed **`SHAREALEDGER-VISION.md`** — The Problem section now leads with the posting
  transformation as the structural cause, not just symptoms. AI and machine use section now
  distinguishes structural claims (logical, follow from posting definition) from performance
  claims (empirical, require measured experiments). Adds Net Income example and the three-substrate
  test framework.

- Refreshed **`framework/open-accounting-model-brief.md`** — Branch 8 (AI and machine use)
  expanded with the structural/empirical distinction and the three-substrate test framework.

- Updated **`framework/open-accounting-framework.md`** — Relationship to physical systems section
  now has a "Posting-key trade-off" subsection explaining why the Instrument Ledger exists, the
  CAR principle, and linking to the new document.

- Updated **`README.md`** — new document registered in framework listing and directory tree;
  Ledger Lab entry in Context/Related Work now describes what it actually measures and links to
  the new framework document.

- Updated **`STARTUP.md`** — new document registered in framework tree; added Companion Repository
  section explaining the relationship between this repo and the Ledger Lab measurement programme.

### Open items from this session

- [ ] Review new `event-ledger-and-posting-architecture.md` for community readiness — the doc
  draws on Ledger Lab private research; confirm all language is appropriately hedged for a public
  conceptual model.
- [ ] Consider whether the multi-process topology section (vendor/employee/revenue CKB flows)
  should be elaborated as a separate framework document once Phase 2 synthetic data work matures.
- [ ] The Yahoo/Google analogy from RESEARCH_ORIENTATION.md was identified as a strong explanatory
  frame for public audiences but not added here (it's in Ledger Lab unpublished context). Flag for
  future adoption if/when that content is released.

---


## Session: 2026-11-01 — Independent close periods; counterparty acknowledgment incentive

### Work completed this session

- Refined the period-close model to distinguish **joint close** (jointly owned positions, e.g.,
  venture equity) from **independent close** (cross-org positions, e.g., customer receivable,
  vendor payable). Joint close requires all stakeholders to co-authorize; independent close is
  authorized by the closing party alone. Parties in a cross-org relationship must not be required
  to synchronize fiscal calendars.
- Established **counterparty acknowledgment** as a separate, optional shared event that a
  counterparty may record after an independent close is stored. The acknowledgment carries:
  the close event ID, the acknowledging party's identity and timestamp, agreement or noted
  discrepancy, and the acknowledging party's cutoff and rule versions.
- Articulated the **audit-cost incentive** for acknowledging promptly: a timely acknowledgment,
  together with the close event, structurally replaces the retrospective audit confirmation letter
  for that relationship and period. Without acknowledgment, the letter is still needed.
- Defined **acknowledgment window**: an Arrangement may declare an optional window after close
  during which acknowledgment is expected; the absence of acknowledgment within the window is
  itself recorded as a fact, not an error.
- Specified **asymmetric-close corrections**: if a correction is needed after one party has closed
  but the other has not, each party records its own correcting event in its next open period,
  both linking to the same prior close and disputed event. Neither party's immutability is
  violated.
- Updated `projects/small-venture/spec.md` §13 (§§13.2, 13.3, 13.5, new §§13.7–13.8).
- Updated `framework/perspective-derivation-and-persistence.md` Resolution section and added two
  new open questions (acknowledgment window semantics; asymmetric correction tracing).

### Open items from this session

- [ ] **Acknowledgment window semantics** — should the Arrangement declare a default window, or
  is the window always Arrangement-specific? What is a reasonable default if none is declared?
  See `framework/perspective-derivation-and-persistence.md` Remaining open questions.
- [ ] **Asymmetric correction tracing** — minimum linkage to make both parties' correction
  chains traceable as a single economic correction. See framework open questions.
- [ ] **Fixture: independent close with acknowledgment** — add at least one customer-partition
  close event with a subsequent operator acknowledgment, and at least one period where the
  acknowledgment window passes without response. See `projects/small-venture/spec.md` §13.8.

---

## Session: 2026-10-28 — Concepts deck review; generate-vs-store rule; Small Venture Sample project

### Work completed this session

- Reviewed slides 32–56 of the 2021 concepts deck (images and text). Findings recorded in the
  new framework record and small-venture log. The deck is under the gitignored
  `members/content/decks/`; its slides are not reproduced here.
- Created [`framework/perspective-derivation-and-persistence.md`](framework/perspective-derivation-and-persistence.md):
  proposed rule that shared events are recorded once and each participant's perspective is derived;
  stored perspectives are caches with lineage; any automatic switch between processing modes must
  pass an equivalence test. Evidence drawn from `tool-git-ledger` session log.
- Created [`projects/small-venture/`](projects/small-venture/README.md) (README, spec, todo, log): a
  small-scale sample, synthetic fixture only, referencing the shared-storage contract.
- Roadmap step 3 amended: a small-volume Python implementation is permitted as a second check of
  the fixture; Ledger Lab measures scale afterward.
- Added cross-project todo items to `shared-storage` (copy-on-exit, retry-safe append,
  claim/confirmation) and `ledger-lab` (scale run of the sample fixture).
- Registered the project in `STARTUP.md` and `README.md`.

- Created [`framework/ledger-types-and-fund-dimensions.md`](framework/ledger-types-and-fund-dimensions.md)
  (proposed): separates ledger type, book basis and fund/restriction; holds pledges in a commitment
  ledger; evidence from the VA workbook (`ujLedgerID` FIN/CMT) and the U.S. Treasury standard
  general ledger (budgetary versus proprietary accounts, commitment-to-payment stages).
  Nonprofit and government standard-setter sites were not reachable; those points are marked unverified.

### Open items from this session

- [ ] **Verify pledge recognition rules** (conditional vs. unconditional) and fund classes against
  primary standards, ideally with a practitioner. See the framework record §3.4 and §7.
- [ ] **Slide 52 vs. slide 42** — the deck stores one party's fully formed journal in the shared
  partition, which conflicts with perspective-independent events. Resolve in the shared-event
  representation decision (see `projects/small-venture/todo.md`).
- [ ] **Date/Time not shared** in the deck's field mock-up — conflicts with the valid-time invariant.
- [ ] **"Mine" token** in a shared rule (slide 38) — perspective-relative value in a shared rule.
- [ ] **Lineage gap in `tool-git-ledger`** — confirmed in `gitledger/ledger.py`: the provenance
  stamp is `git rev-parse HEAD` only. It does not detect uncommitted journal or mapping-rule
  changes, and records no rule or reference-data version. Listed as a tool-side task in
  `projects/small-venture/spec.md` §10.

---

## Session: 2025 — spec-community-specification scope and community repo updates

### Work completed this session

**community repo — stale references fixed (committed):**
- `sharealedger-conceptual-model` → `spec-conceptual-model` in 6 HTML files + README.md
  (14 occurrences); this was the old repo name before the naming convention session
- `GenevaERS/ERP_DISCUSSION_STARTER.md` → `sources/GenevaERS/ERP_DISCUSSION_STARTER.md`
  in README.md and 5 HTML files; path changed when repo was restructured into
  sources/framework/projects layers

**spec-community-specification — cloned and scoped (committed):**

Repo was previously a near-empty JDF Community Specification template with a stub
`2._Scope.md` ("Sharealedger is focused on shared ledgers") and generic JDF `Readme.md`.

**Framing decision made:** `spec-community-specification` is the right home for the
**open shared-ledger protocol** — the specification layer that no existing standard
covers. Scope set as two layers:

- **Layer 1 — Shared-partition interface:** operations, identifiers, authorization
  rules, and message semantics for exchanging authorized economic events across
  organizational boundaries without disclosing private accounting projections.
  Feeds from `projects/shared-storage/` design work.

- **Layer 2 — Event-to-position derivation contract:** normative rules for correctly
  deriving participant-specific accounting positions from shared or private events
  under declared reference-data versions and accounting rules, with a complete,
  verifiable audit trace from every published position to its source events, rules,
  and reference data. Feeds from `framework/` conformance example work and Ledger Lab.

**Key distinction recorded in scope:** An implementation satisfying Layer 1 only has
a shared *journal*. An implementation satisfying both layers has a shared *ledger*.
This distinction directly names the blockchain gap: blockchain provides Layer 1 but
has never specified Layer 2. The spec claims that gap.

**Why this is original:** No existing standard covers both layers together:
- Blockchain/DLT: journal only; no posting process, no derivation contract
- ISO 20022/SWIFT/FIX: message formats; no posting or position rules
- FHIR/HL7: clinical resources; no shared/private partition or derivation
- XBRL/Global Ledger/IFRS taxonomy: report structures; no derivation model or lineage
- Shared ERP: assumes common chart of accounts and common operator; not cross-org

**Technology neutrality stated explicitly:** GenevaERS, a relational database, a
stream processor, a FHIR server, or a blockchain adapter may all be conformant
implementations of both layers. Blockchain-originated events are valid Layer 1 inputs.

**Files committed and pushed:**
- `spec-community-specification` (main): `2._Scope.md`, `Readme.md` — pushed ✓
- `community` (master): stale repo name/path fixes + website changes — pushed ✓
- `spec-conceptual-model` (main): `work-log.md` session record — pushed ✓

**Website changes (community repo):**
- `index.html` — new "Open Shared-Ledger Protocol" section with two-layer diagram,
  gap statement (blockchain/ISO 20022/XBRL/shared ERP named), CTA to spec repo;
  Conceptual Model card updated; Open ERP card absorbed; Ledger Lab card updated
- All 6 pages — Community Specification added as first footer Projects link;
  Open ERP Discussion removed from footers

### Open items following this session

- [ ] **Layer 2 conformance example** — the event-to-position derivation contract
  requires the first conformance example from `framework/` and Ledger Lab to produce
  stable, testable derivation rules before spec content can be proposed in
  `spec-community-specification`. Next milestone for this spec repo; track in
  `projects/ledger-lab/todo.md`.

---

## Session: 2025 — Repo Naming Convention and Registry

### Work completed this session

**Repo proliferation strategy decided:**
- Organizing principle: repo *type*, not industry vertical
- Prefix scheme adopted:
  - `proto-` — time-limited prototype instances
  - `spec-` — specifications and conceptual models
  - `tool-` — standalone tools
  - `org-` — internal org infrastructure
  - *(no prefix)* — well-known core projects: `community`, `ledger-lab`, `ledgerlearning`
- No industry taxonomy; industry context belongs inside `spec-conceptual-model` project specs

**Repos renamed on GitHub:**
- `admin` → `org-admin` ✓
- `members` → `org-members` ✓
- `sharealedger-conceptual-model` → `spec-conceptual-model` ✓
- `sharealedger-books` → `org-books` ✓
- Future hospice prototype: `proto-hospice` (not yet created)
- `git-ledger` → `tool-git-ledger` ✓
- `VAPostAnalysisRSCDemo` → `proto-va-rsc` ✓ (archived)
- `universal_ledger` → `proto-universal-ledger` ✓ (archived)
- `Community_Specification` → `spec-community-specification` ✓

**Pinned repos decided (GitHub UI — set manually):**
GitHub orgs support up to 6 pinned repos; no CLI available. Decided order:
1. `community` — entry point, issues, membership, governance
2. `spec-conceptual-model` — intellectual core of the project
3. `ledger-lab` — active research and code
4. `ledgerlearning` — public learning resources, broadest audience
5. `spec-community-specification` — signals legitimacy as a governed open project
6. *(leave empty — no active tool or prototype warrants the slot yet)*

**File references updated across all repos (committed separately per repo):**
- `community/README.md` — repo registry table + creation policy added; renamed repo references updated
- `community/meetings/CorporateDocuments/2026-10-01_L.Membership_Access_Policy.md` — `admin` → `org-admin`, `members` → `org-members`
- `community/.github/ISSUE_TEMPLATE/membership-request.md` — `members` → `org-members`
- `community/meetings/README.md` — `members` → `org-members`
- `community/docs/membership.html` — `members` → `org-members`
- `community/docs/governance.html` — `members` → `org-members`
- `community/docs/books/.../appendix-1-accounting-model/index.html` — `conceptual-model` → `spec-conceptual-model`
- `community/docs/books/balancing-act/appendix-1-accounting-model.html` — `conceptual-model` → `spec-conceptual-model`
- `ledgerlearning/README.md` — `members` → `org-members`
- `ledgerlearning/docs/about.html` — `conceptual-model` → `spec-conceptual-model`
- `ledgerlearning/docs/books/.../appendix-1-accounting-model/index.html` — `conceptual-model` → `spec-conceptual-model`
- `sources/theoretical-foundation.md` — `members` → `org-members` (2 occurrences)
- `sharealedger.code-workspace` — all display names updated to match new repo names
- `sharealedger-books/.git/config` remote URL — updated to `org-books`
- `conceptual-model/.git/config` remote URL — updated to `spec-conceptual-model`

**GitHub note:** GitHub automatically redirects old repo URLs after rename, so no links break
immediately. The file updates make the references authoritative and remove redirect dependency.

**Remaining optional item:** rename `git-ledger` → `tool-git-ledger` on GitHub when convenient.

---

## Session: 2025 — Repo Restructure + Confidentiality Fixes

### Work completed this session

**conceptual-model repo:**
- Restructured into three-layer architecture: `sources/`, `framework/`, `projects/`
- All files moved, new project stubs created (ledger-lab), STARTUP.md added, README rewritten
- Committed: `restructure: sources / framework / projects three-layer architecture`

**members repo:**
- E205, E206, E210, E211, E220, E221 transcript titles renamed from HSBC to
  "Global Financial Institution POC" series
- Topical_Index.md committed (had been created last session but not committed)
- Committed in two commits: rename/add new files, then remove old HSBC files

**ledgerlearning repo:**
- README.md updated (CwK episode count 250+ → 330+, expanded description, CwK corpus section)
- **NOT YET COMMITTED** — Dropbox sync was interfering; commit manually:
  `git add README.md && git commit -m "README: update CwK episode count and description; add CwK corpus section"`

---

## Session: 2025 — Repo Restructure (sources / framework / projects)

### Work completed this session

**Repo restructured into three-layer architecture:**
- `framework/` — generalized shared-ledger principles (was `model/`)
- `projects/` — goal-directed work threads with README, todo, and log per project
- `sources/` — contributed materials with copyright retained by contributors

**Files moved:**
- `model/open-accounting-framework.md` → `framework/`
- `model/open-accounting-model-brief.md` → `framework/`
- `model/practical-implementation-roadmap.md` → `framework/`
- `model/examples/hospice-caregiver/README.md` → `projects/hospiceapp/README.md`
- `decisions/fhir-mapping.md` → `projects/hospiceapp/fhir-mapping.md`
- `decisions/shared-storage-infrastructure.md` → `projects/hospiceapp/shared-storage-infrastructure.md`
- `decisions/theoretical-foundation.md` → `sources/theoretical-foundation.md`
- `model/source/VA Data Samples and Specs.xlsx` → `sources/`
- `GenevaERS/` → `sources/GenevaERS/`
- `presentations/` → `sources/presentations/`

**New files created:**
- `STARTUP.md` — session startup checklist
- `projects/ledger-lab/README.md` — project stub
- `projects/hospiceapp/todo.md`, `projects/hospiceapp/log.md`
- `projects/ledger-lab/todo.md`, `projects/ledger-lab/log.md`
- `README.md` — fully rewritten to reflect new structure

**Also this session (members repo):**
- E205, E206, E210, E211, E220, E221 transcript titles renamed from HSBC to
  "Global Financial Institution POC" series; all file names, title lines, and
  cross-references updated across README, Sequential_Scan, XLSX_Correlation,
  and Topical_Index.

---

## Session: 2025 — Hospice Example, Infrastructure, and Corpus Infrastructure

### Work completed this session

**New files:**
- `model/examples/hospice-caregiver/README.md` — hospice family caregiver shared ledger
  example; full conceptual model mapping including medications (individual delivery model),
  medical equipment (DME), shared/private boundary, worked sequence, CKB access-path note
- `decisions/shared-storage-infrastructure.md` — infrastructure scope boundary, interface
  contract operations, candidate provider topologies (6 including blockchain), IBM Cloud
  as initial prototype target
- `decisions/fhir-mapping.md` — FHIR R4/R5 mapping stub; 20-row candidate mapping table;
  six identified gaps; three structural gaps; work required before interoperability claims
- `decisions/theoretical-foundation.md` — extended with CwK corpus reference section and
  13-episode blockchain position table

**Updated files:**
- `README.md` — registered new examples and decisions in the index
- `decisions/shared-storage-infrastructure.md` — added blockchain topology 6 with the
  five-gap analysis grounded in CwK episodes; expanded FHIR topology 4 with specific
  resource mappings and gap identification
- Members repo `E196` transcript — location field updated from specific institution name
  to "Global financial institution, Buffalo, NY"
- LedgerLearning `README.md` — added Conversations with Kip transcript corpus section
  with members repo pointer and access permissions statement
- Members repo `content/conversations-with-kip/Topical_Index.md` — new 14-section
  topical index bridging E-number corpus to conceptual model documents

---
## Session: 2025 — Shared Storage project split

### Work completed this session

- `projects/shared-storage/` created as a new peer project:
  - `README.md` — provider-independent charter; IBM Cloud as first prototype instance, not
    normative; scope boundary and relationship table for hospice, ledger-lab, and framework
  - `shared-storage-infrastructure.md` — moved from `projects/hospiceapp/`; cross-references
    updated to new paths for `sources/` and `projects/hospiceapp/`
  - `todo.md` — HIGH: interface contract formalization, provider registration model, IBM Cloud
    prototype plan; MEDIUM: authorization rule language, portability acceptance test,
    generalization analysis
  - `log.md` — initial state recorded
- `projects/hospiceapp/shared-storage-infrastructure.md` removed
- `projects/hospiceapp/README.md` Infrastructure note updated — now references
  `projects/shared-storage/`; hospice-specific constraints (HIPAA BAA, consumer identity,
  synthetic data) remain in the hospice project
- `projects/hospiceapp/todo.md` trimmed — cross-cutting infrastructure items moved to
  shared-storage; hospice retains FHIR mapping, HIPAA BAA decision, consumer identity model,
  conformance fixtures, and synthetic dataset definition
- `STARTUP.md` and top-level `README.md` updated to register new project

---

---

## Session: 2025 — Hospice prototype architecture and technology stack

### Work completed this session (hospiceapp project)

- **FHIR as field-level data model** — decided that FHIR R4/R5 resource fields are the
  hospice app field-level data model for covered event types. No parallel schema. Six gap
  event types require purpose-designed fields informed by FHIR extension patterns. Three
  structural gaps (shared/private partition, open commitment, administration-implies-delivery)
  are server-enforced rules, not FHIR concepts.

- **Prototype architecture decided** — modeled on RSC demo (VAPostAnalysisRSCDemo, cloned
  for reference). Server holds all state and enforces all rules. Clients are role-specific
  thin interfaces. Storage is server-side only. RSC's named-pipe transport → HTTPS REST.
  RSC's terminal UI → PWA served from same server. Terminal simulation mode preserved for
  development and demos.

- **Technology stack decided:**
  - Server: Node.js + Express
  - Client: PWA (no app install; URL or QR code; any smartphone browser)
  - Storage: Dropbox API v2 first instance; OneDrive second candidate; pluggable
  - Dependencies: `express`, `dropbox`, `dotenv` only to start
  - Onboarding: care coordinator provisions phone/email; participant receives URL; no OAuth

- **IBM Cloud de-prioritized** — Dropbox/OneDrive sufficient for synthetic-data prototype
  and more directly demonstrate portability claim. IBM Cloud relevant only if HIPAA-eligible
  deployment required.

- **SMS transport evaluated and deferred** — SMS rejected for hospice prototype (smartphone
  users; reliability/cost/length constraints). Thin-client *principle* preserved in PWA
  design. SMS/USSD/WhatsApp for financial inclusion recorded as a separate design thread.

- **RSC repo cloned** to `/tmp/VAPostAnalysisRSCDemo` for reference during architecture
  discussion. Not committed anywhere; re-clone from
  `https://github.com/sharealedger-org/VAPostAnalysisRSCDemo.git` as needed.

- **`projects/hospiceapp/log.md`** updated with full session record.
- **`projects/hospiceapp/todo.md`** rewritten to reflect new priorities and stack decisions.

### Documents needed before prototype coding begins

1. `projects/hospiceapp/data-model.md` — field-level spec; next session
2. `projects/shared-storage/interface-contract.md` — OpenAPI/AsyncAPI for 8 operations
3. `sharealedger-hospice` repo scaffold on GitHub

---

## Open Work Items for Next Session(s)

### HIGH — Confidentiality (members repo)

- [x] **E205/E206/E210/E211/E220 titles in members repo** — renamed to "Global Financial
  Institution POC" series; all file names, title lines, and cross-references updated.

- [x] **E271 transcript body** — "at HSBC" in body text (line 18) replaced with
  "at the global financial institution". Fixed 2026-11-01.

- [x] **Full corpus scan for confidential institution names** — systematic grep completed
  2026-11-01. Full results:
  - E271 body text: HSBC → fixed (above)
  - Transcript_Sequential_Scan.md row 145 (E196): "HSBC Atrium Building, Buffalo, NY" →
    "Global Financial Institution, Buffalo, NY" — fixed 2026-11-01
  - E315 transcript: mentions "Wells Fargo Company Museum in Sacramento" — public museum,
    not a confidential client; no action needed
  - All other hits (HSBC, Citi, Morgan Stanley, etc.) were incidental general references
    in transcript body text (generic industry discussion, not named client engagements);
    no redaction needed
  - Research papers (members/research/): all institution references already correctly
    anonymized ("major U.S. property & casualty insurer", "Tier-1 global bank")
  - Corpus scan complete; no further confidential institution names found

### HIGH — Shared Storage (`projects/shared-storage/`)

- [ ] **Interface contract formalization** — OpenAPI or AsyncAPI for the 8 operations.
  Dropbox is the first concrete binding. Note: hospice prototype is on hold; the contract
  is still needed to unblock Small Venture Sample storage work.
  See `projects/shared-storage/todo.md`.

- [ ] **Provider registration model** — minimum viable manifest format for Arrangement
  endpoint discovery.

- [ ] **IBM Cloud prototype plan** — lower priority; relevant only for HIPAA-eligible
  deployment.

### ON HOLD — Hospice App (`projects/hospiceapp/`)

**Status: on hold as of 2026-11-01. All items below are deferred until hospice work is
resumed. See `projects/hospiceapp/todo.md` for the full task list.**

- [ ] **Data model** (`projects/hospiceapp/data-model.md`)
- [ ] **Prototype repo scaffold** (`sharealedger-hospice` on GitHub)
- [ ] **HIPAA BAA decision**
- [ ] **Consumer identity model**

### MEDIUM — Important for conceptual model completeness

- [ ] **First conformance example data files** — plain JSON/CSV fixture files for
  purchase/settlement (first fixture) and hospice (second). Ledger Lab owns execution;
  this repo owns fixture definitions.

- [ ] **Decision records for open framework questions** — framework names several unresolved
  questions; each should become a decision record stub:
  - Event / Movement / Position as separate record types vs. common lineage model
  - Global vs. scoped identifiers
  - Commitment reciprocity (buyer's and seller's commitments as one shared fact vs. two)
  - Amount / quantity / unit / currency / uncertainty representation
  - Late-arriving and corrected events affecting snapshots and period-close views
  - Rules declaring dependencies and producing auditable generated events
  - Minimum conformance suite definition

- [ ] **Corpus method for conceptual-model repo** — topic-first navigation layer analogous
  to `Topical_Index.md` in members repo; define structure before document count grows further.


### LOWER — Background / research tasks

- [ ] **Members repo README** — the members repo top-level `README.md` should be updated
  to register the new `Topical_Index.md` and explain the relationship between the
  corpus guide, the topical index, and the sequential scan documents.

- [ ] **CwK corpus guide update** — `Conversations_With_Kip_Corpus_Guide.md` was written
  for the older 057-episode numbering. The thematic taxonomy there is incomplete relative
  to the full E-number corpus. The new `Topical_Index.md` is the richer entry point, but
  the guide should be updated to point to it and note the relationship.

- [ ] **GenevaERS conceptual mapping** — `GenevaERS/ERP_DISCUSSION_STARTER.md` exists but
  has not been read or evaluated in this session. It should be read and assessed against
  the current conceptual model to determine what it adds, what it conflicts with, and
  whether it belongs in `decisions/` as a mapping record.

- [ ] **Monograph Papers 03–09** — Papers 00–02 are available in the members research
  directory and are referenced in `decisions/theoretical-foundation.md`. Papers 03–09
  cover the full architecture, GenevaERS, enterprise transformation, reclassification,
  operational integrity, legacy conversion, and shared ledgers. As each paper circulates,
  it should be registered in `theoretical-foundation.md` with its key correspondences
  to the conceptual model.

- [ ] **VA source workbook analysis** — `model/source/VA Data Samples and Specs.xlsx`
  is listed in the README as historical source material but has not been analyzed in
  this session. It likely contains the original VA Arrangement Ledger data that the
  monograph cites as one of its two production natural experiments. Reading and mapping
  its contents to the conceptual model would strengthen the empirical grounding.

---

## Confidentiality Notes

**Do not use specific institution names in this public repo.** Use generic descriptions:
- "global financial institution" or "major global bank" for large international banks
- "major U.S. insurer" for the insurance production natural experiment
- "major U.S. agency" for the VA / government context

Specific institution names found and already addressed:
- E196 transcript location (members repo) — fixed previous session
- E196 Transcript_Sequential_Scan.md location field — fixed 2026-11-01
- E205, E206, E210, E211, E220, E221 transcript titles (members repo) — renamed to
  "Global Financial Institution POC" series; all file names, title lines, and
  cross-references updated
- E271 transcript body text — "at HSBC" → "at the global financial institution" — fixed 2026-11-01

**Full corpus scan completed 2026-11-01.** No further confidential institution names found
in transcript files or research papers. Scan used grep across all `.md` files in the
members repo for: HSBC, Citibank, JPMorgan, JP Morgan, Goldman Sachs, Wells Fargo,
Bank of America, Barclays, Deutsche Bank, UBS, Credit Suisse, Morgan Stanley, Merrill Lynch,
Lloyds, RBS, NatWest, Santander, BNP Paribas, Société Générale.

If you encounter any other institution names in any public repo file, fix immediately
and log here.
