# Project: FPEM Open Source

## What this project is

**FPEM (Financial Period End Management)** is a cloud-native ERP ledger platform originally built by Rakesh Kant at **Svayam Infoware Pvt. Ltd.** It was developed in close collaboration with the Sharealedger community as a working implementation of the open accounting framework concepts: event-based processing, rules-driven journal generation, integrated sub-ledger and GL, and detail-preserving instrument-level reporting.

This project defines the scope and requirements for creating an **open-source version of FPEM** to be hosted and stewarded by Sharealedger. The objective is to give the community a runnable, conformance-tested reference platform that embodies the Sharealedger conceptual model.

## Background

Rakesh Kant and Kip Twitchell have collaborated for 17+ years on the event-based financial systems problem. FPEM was built as a practical proof that the architecture works at the platform level — not just as a measurement harness or prototype, but as a user-facing system with:

- configurable source definitions (record types, field layouts, event-type codes);
- a declarative rules engine that transforms source event codes into journal entries, arrangement records, involved party records, and audit trail records — all in a single pass;
- stream-based file processing with configurable pipelines;
- an integrated environment combining summary GL control structures with contract/vendor/sub-ledger attributes typically maintained only in separate systems;
- a reporting layer that supports drill-down from trial balance to individual instrument (vendor/counterparty) transaction detail.

The original FPEM demo (May 2020, E330 in the Conversations with Kip series) is the foundational record of these capabilities. Rakesh's contributions to the enterprise AI training corpus framing are acknowledged in the Sharealedger research monograph.

## Goal

Produce an open-source version of FPEM that:

1. **Implements the Sharealedger conceptual model** as a running platform — the first end-to-end hosted reference implementation.
2. **Passes the first conformance example** defined in `open-accounting-model-brief.md` and `open-accounting-framework.md`.
3. **Is hosted by Sharealedger** under an appropriate open-source license (Apache 2.0 preferred for code; CC 4.0 for documentation).
4. **Preserves the FPEM architectural identity** while opening the codebase: Svayam Infoware retains acknowledgment and attribution; the open version is a jointly governed community asset.

## Scope definition (first version)

The minimum viable open-source FPEM should demonstrate these layers from the conceptual model:

| Layer | Capability | Conformance target |
|---|---|---|
| Source definitions | Configure record types, field layouts, event-type codes for at least one source system | Processes the first conformance example input file |
| Rules engine | Declarative rules: event code → debit/credit journal entries + arrangement record + involved party record + audit trail record | Produces balanced SJEs with instrument and party linkage |
| Event store | Retained, immutable event record with stable event ID, effective time, instrument reference, and amounts | Satisfies the History invariant |
| Instrument Ledger | Instrument-keyed accumulated balance, derivable from event store | Satisfies the Derivation invariant; reconcilable to source events |
| Reference data | Versioned, effective-dated lookup tables for accounts, parties, dimensions | Supports Switch/Recast semantics |
| Reporting | Trial balance and instrument-level drill-down (at least one perspective) | Traces reported amounts to source events and rules |
| Control | Record count, balance, and instrument reconciliation controls per run | Passes the Balance and Authorization invariants |

Non-goals for the first version:
- Full ERP function replacement
- CKB/GenevaERS batch execution engine (that is Ledger Lab's scope)
- Multi-party shared ledger protocol (that is the Shared Storage and Small Venture scope)
- Revenue or payroll processing beyond stub support

## Architecture alignment

FPEM's design is a natural complement to the other Sharealedger workstreams:

- **Conceptual model (this repo):** FPEM is the hosted platform embodiment of the framework. Each FPEM capability maps to a named concept and invariant.
- **Ledger Lab:** Ledger Lab measures minimum cost curves on batch CKB processing. FPEM is the user-facing platform layer above that engine. FPEM could eventually consume Ledger Lab's CKB output as its event store.
- **Small Venture Sample:** The small-venture conformance fixture (Python, synthetic data) is a candidate test corpus for FPEM's first conformance run.
- **Shared Storage:** FPEM's stream input layer will need the shared partition contract that Shared Storage defines.

## Relationship to Svayam Infoware

The open-source version is distinct from Svayam's proprietary FPEM product. The relationship should be governed by:

- a contributor agreement acknowledging Rakesh Kant and Svayam Infoware as originators;
- clear separation between the open codebase (hosted by Sharealedger, Apache 2.0) and any proprietary Svayam extensions;
- a joint governance arrangement in which Svayam has a named role in the Sharealedger community for this project;
- attribution in all documentation, releases, and conformance reports.

The open-source project should be positioned as: *the community version of the FPEM platform, originated by Svayam Infoware and stewarded by Sharealedger.*

## Open questions

- **Licensing and contribution:** What is the right open-source license structure — Apache 2.0 for code with Svayam as a named contributor, or a co-stewardship arrangement with explicit IP boundaries?
- **Codebase starting point:** Is Svayam willing to contribute an existing FPEM codebase as the starting point, or does the open version start from scratch using the demo and design conversations as the specification?
- **Hosting:** Where does the open FPEM instance run? Options include Sharealedger-managed cloud, a community-contributed environment, or a Svayam-hosted public instance with community governance.
- **Technology stack:** The 2020 demo showed a web-based cloud-native platform. What stack does Svayam use, and is it appropriate for community contribution? If starting fresh, what stack does the community prefer?
- **First conformance example:** Which of the existing Sharealedger fixtures (small-venture synthetic data, Virginia procurement subset) should FPEM process as its first public conformance demonstration?
- **Rules language:** Should the rules engine use a proprietary Svayam DSL, a community-defined declarative format, or a mapping to an existing standard (XBRL formula, GenevaERS logic tables)?
- **Phasing with Ledger Lab:** At what point does FPEM connect to the CKB/GenevaERS processing layer rather than its own internal accumulation engine?

## Relationships

- **Framework:** [`framework/open-accounting-framework.md`](../../framework/open-accounting-framework.md)
- **Model brief:** [`framework/open-accounting-model-brief.md`](../../framework/open-accounting-model-brief.md)
- **Roadmap:** [`framework/practical-implementation-roadmap.md`](../../framework/practical-implementation-roadmap.md)
- **Small Venture Sample:** [`projects/small-venture/README.md`](../small-venture/README.md) — candidate test corpus
- **Shared Storage:** [`projects/shared-storage/README.md`](../shared-storage/README.md) — stream input contract
- **Ledger Lab:** [`projects/ledger-lab/README.md`](../ledger-lab/README.md) — CKB batch processing layer
- **Source material:** [`members/meetings/work-meetings/2020-05_FPEM-Demo-Transcript.md`](../../../meetings/work-meetings/2020-05_FPEM-Demo-Transcript.md) — founding demo
- **Source material:** [`members/content/conversations-with-kip/Transcripts/E330_...`](../../../content/conversations-with-kip/Transcripts/E330_Overview_of_the_Financial_Period_End_Management_FPEM_Platform_3Aq0dfdbH_g.md) — E330 overview video
