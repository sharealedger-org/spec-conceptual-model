# Personal journal capture — portability use case

**Status:** Proposed working example for the Shared Storage project, not a ratified standard or a product commitment. 2026-12-26.

## Purpose and repository boundary

A personal journal is an owner-private narrative record of observations and interpretations, with separately identifiable evidence. It is not a double-entry financial journal and need not balance. It is an application of the same principles of portable records, independent storage, data/code separation, and provenance.

Use this existing project to specify the owner-private storage subset and test portability. Application-specific journal workflow is a reference application, not a new normative ledger model. No new repository is required for this specification. Keep the reference implementation staged separately until its deployment and maintenance boundary is agreed; do not put general application code in the conceptual-model repo or broaden the financial accounting engine without a deliberate decision. If several such tools emerge, consider one general tools monorepo rather than one repository per application, following community registration policy.

## Logical records and boundaries

| Record | Meaning | Custody |
|---|---|---|
| Capture | Original selected text, stable ID, capture time, original message time and author if reliably known, optional evidence references | Owner-private |
| Draft | Editable owner wording or AI-assisted proposal with source/engine attribution | Owner-private, not authoritative |
| Installment | Owner-approved dated text (new entry or continuation), with author, local time/zone and optional location | Annual journal |
| Enrichment | Proposed attribution or evidence linkage, with provenance and uncertainty; original wording preserved | Owner-private until reviewed |
| Annual manifest | Explicit owner certification/closure, optional word count and content digest | Journal package |

Represent annual files in UTF-8 Markdown; keep ordinary files for evidence, sources and the manifest. A captured source can occur inside an installment as a readable quotation with stable, invisible begin/end markers. Its original capture stays independent. Export must remain useful without the original app, AI provider or storage vendor. Do not infer authors or timestamps from a flattened conversation. A device-local message adapter can later match the captured wording and propose authors only where the evidence is unambiguous; a screenshot is not a required source. All fixtures must be fictional.

## Portable architecture

- Presentation: phone/web or desktop editor, formatted/raw reader, capture, cancellation, explicit approval. No deployment identity assumed.
- Domain: validate annual structure and dates; preview new or continued text, insert selected source at the writing point, preserve unrelated content, prevent certification by draft.
- Storage port: read a configured annual document returning text, bytes and opaque revision; create an independent backup of those bytes; conditional replace against the observed revision; read back and verify. Provider enforces configured resource scope and ownership. Do not assume Git, Dropbox, a database or any specific cloud.
- Capture port: accept text explicitly selected by the owner; store stable identifiers and original wording; allow deliberate retrieval and insertion. A later local enrichment adapter uses only authorized source material. No broad automatic import.
- AI port: accept an explicit brief/context and return body Markdown, engine attribution and evidence references. No write credentials, no automatic commit; human review required. The core works without AI. Start with manual file exchange or injected provider function; an authenticated MCP or REST bridge may expose the same bounded draft operations.
- Host services: identity/session, secret custody, consent, logging and persistence; independent from the domain. A Dropbox binding can use securely stored renewable credentials per authenticated owner, with revocation and strictly scoped operation paths. Real account authorization requires implementation/security review; never publish credentials or private journal content.

## Relationship to the existing eight-operation shared-storage contract

The narrow annual-document port is a physical binding, not a claim of conformance to the entire shared-event interface. It exercises authorized read/write, concurrency and portability for a single owner; it does not provide event-level multi-party authorization, commitment status, calculated positions, reference versions or read audit. Model installment events and source references before extending this into multi-party arrangements. A personal journal can contribute authorized evidence to a shared relationship, never by sharing the entire private book.

## Conformance and implementation ladder

1. Extract a provider-neutral domain core from a working prototype, replacing hardcoded author, years, hosting identity and storage revision format. Use a fictional in-memory adapter; verify exact continuation/new-entry behavior, backup-before-write, rejection of stale revisions, and read-back mismatch.
2. Implement a durable local file binding with atomic replacement, serialization and explicit recovery; test conflicting writers and retries. The layer must not treat local sync as a distributed lock.
3. Extract the existing remote storage binding, independent of host identity; add persistent renewable connection and revocation with appropriate owner-scoped secret store; validate live behavior in a private deployment.
4. Build a common API and optional AI engine interface. Test distinct provider adapters and manual/no-AI mode. Stage research output for explicit review.
5. Package device capture and later author enrichment as optional adapters. Preserve original text and fail closed on ambiguous matches.
6. Demonstrate export/reimport across at least two durable independent storage bindings, provenance, lossless backups, and offline/no-AI manual work. Define retry-safe installment IDs and manifest closure semantics before any conformance claim.

## Open decisions

- Where executable implementations should live after the reference implementation is sufficiently portable: broaden an existing tool repository only if coherent; otherwise register one shared tools repository when justified.
- Identity and credential storage for independent hosts; secure local capture transport and optional attachment support.
- Use of stable event IDs and reconciliation with existing human-authored annual Markdown.
- Privacy-preserving evidence sharing and independent participant perspectives; certification and audit semantics.
- Whether the narrow document interface suggests a reusable storage profile for other owner-private applications.

No private journal, message, user identifiers, deployment URL, credentials, or production configuration belong in this public specification.
