# FPEM Open Source — Todo

## HIGH priority

- [ ] **Engage Svayam / Rakesh Kant** — Confirm interest in open-sourcing FPEM and discuss
  the governance model, IP boundaries, and contribution agreement structure.
- [ ] **Define the codebase starting point** — Determine whether Svayam contributes an
  existing codebase or the open version is built from scratch using the demo and design
  conversations as the specification.
- [ ] **Agree licensing and attribution** — Apache 2.0 for code, CC 4.0 for docs, with Svayam
  Infoware and Rakesh Kant as named originators. Draft a contributor agreement.

## MEDIUM priority

- [ ] **Map FPEM capabilities to framework concepts** — Walk through each FPEM module (source
  definitions, rules engine, event store, ledger, reporting, controls) and document which
  Sharealedger concept and invariant it implements. Identify any gaps.
- [ ] **Select the first conformance corpus** — Decide whether the small-venture synthetic
  fixture or a Virginia procurement subset is the best first public demonstration.
- [ ] **Define the rules language** — Decide whether to use Svayam's existing DSL, design a
  community rules format, or map to an existing standard. Document as a decision record.
- [ ] **Identify hosting requirements** — Document what the hosted open FPEM instance needs
  (compute, storage, authentication, CI/CD) and propose a hosting arrangement.

## LOW priority (later phase)

- [ ] **Phase with Ledger Lab** — Sketch the integration point where FPEM consumes a CKB/GenevaERS
  batch output as its event store rather than its own internal accumulation engine.
- [ ] **Shared Storage integration** — Map FPEM's stream input layer against the Shared Storage
  provider-independent interface contract.
- [ ] **Multi-party sharing** — Define what FPEM's shared partition would look like for a
  two-party conformance scenario (buyer + seller perspective on the same events).
