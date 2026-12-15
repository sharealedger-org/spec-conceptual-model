# Event Ledger and Posting Architecture

**Status:** Working conceptual document for community review. Not a ratified standard, implementation specification, or product commitment.

## Purpose

This document explains *why* the event-native instrument-ledger architecture is structured the way it is. The framework documents define *what* the concepts are; this document addresses the information-theoretic motivation for preserving events, the design trade-off at the heart of any posting architecture, and the principle by which reporting completeness can be decoupled from posting cost.

---

## Posting as lossy compression

A posting process transforms a richer event record into a narrower balance representation. The transformation is intentional and useful — it pre-computes answers to anticipated questions at a known cost. But it is also irreversible and selective. Information that was present in the event record but not represented in the posting key is permanently discarded.

This is not a defect in poorly designed systems. It is the structural property of any posting architecture:

> The balance record answers the questions whose dimensions were encoded in the posting key at posting time. It cannot answer questions whose dimensions were absent from that key, regardless of how capable a later analytical or AI system is.

A concrete example: an ordering system posts expenditures to an account key. The order date, the commodity purchased, and the vendor lifecycle status were all present in the source event. After posting, the balance knows the account total. No model — however capable — can recover from the balance alone which vendors stopped doing business with the state, what seasonal pattern agency orders followed, or how commodity mix changed over a fiscal year. Those facts were not encoded in the balance; they were discarded by the posting transformation.

**A consequent boundary on AI:** A model trained on posted data cannot answer questions whose signal was destroyed at posting time. This is not a limitation of the model's capability or its training volume. It is a structural ceiling imposed by the substrate. Net Income, for example, is not a fact about the world; it is a fact about how an organization chose to classify and accumulate the world through its chart of accounts and posting rules. That classification lives in the posting layer. A model that cannot access the posting rules and reference data cannot derive Net Income from events alone, no matter how much event data it has seen.

### The encoder analogy

JPEG compression offers a useful analogy. Having established that JPEG discards information, one does not need to test for specific visual problems — shadows, fine text, gradients — by trying each in turn. What the encoder discards is known from its design: the quantization table defines which frequencies are thrown away. Comparing the raw image against the decoded result shows what JPEG compression can never do, without needing to enumerate every failure mode.

Posting is an encoder with a known map:

- **The posting key is the quantization table.** It groups events by key and keeps the sum. Everything that varies *within* a key group is discarded.
- **Three nested levels of resolution:** The General Ledger (account key only) discards the most — vendor identity, instrument, sequence, date, all gone. The Instrument Ledger (instrument-keyed) is finer — vendor identity and sequence preserved, finer classification possible. The standardized event stream (SJE level) is the raw signal — nothing discarded.
- **The degree of loss is computable per cell without a predefined question.** A GL cell that collapses 1,000 distinct vendor-instrument-sequence combinations into one number has measurably higher information loss than a cell that covers 2 events on 1 instrument. That distortion measure does not require knowing *which* question the collapsed information would have answered.

This encoder framing clarifies the two independent claims:

1. **What was discarded** is known from the posting key's design. This is a logical argument, not an experiment. A constructed collision proves it.
2. **Whether the discarded signal matters for a given task** is empirical. It requires a task, a baseline, a measurement, and evidence that the difference exceeds noise.

The first claim can be established from the architecture. The second requires measurement.

### The Insight Score concept

The encoder framing leads to a useful analytical concept: a per-cell **Insight Score** — a dimensionless measure, computed from the cell's structure alone, that estimates how much more the event sequence or the CAR attributes would show than the posted cell does.

The score is a pointer, not a diagnosis. A cell with high Insight Score says *"look here — this cell collapsed more distinguishable events than the typical cell."* It does not say what the events mean or what question they answer. A cell that came through posting unchanged (one event, one instrument, identical result at every level) cannot hide anything; its Insight Score is zero.

The Insight Score decomposes into two components:

- **Event Insight:** from restoring the event sequence — for example, the gross-versus-net ratio, the count of distinct instruments per cell, or the ratio of the largest single event to the total. A cell that shows net 10,000 but represents 100 offsetting events on a single instrument has high Event Insight.
- **Pivot Insight:** from restoring the CAR attributes — how many distinct attribute values describe the instruments in the cell, and how spread out they are across the attribute space.

These are complementary to a residual or anomaly score (which asks where the books' account of a cell is unsettled) and to a label-match score (which asks which labels relate to what a user typed). The Insight Score answers a prior question: *where would more detail show the most that the posted view hides?* It fires on dense, collapsed cells even when the accounting is perfectly balanced. A residual-failure score fires on gaps; the Insight Score fires on information density.

The Insight Score has no units and no acceptance threshold. It is a cold-start ranking signal: before any interaction or task-specific evidence is available, the cells with the highest information density are the best candidates for investigation. As interaction and task-specific signals accumulate, they supplement rather than replace it.

---

## The TDS / Instrument-Ledger design axis

Two broad posting architectures exist. Both retain every source event as a permanent auditable record. The distinction is what structure carries the system-of-record forward between runs.

### Transaction Data Store (TDS) pattern

The transform processes each day against *today's activity only*. Standardized events are loaded into the TDS as a side effect of repeated daily loads; the transform itself has no concept of history. Because every standardized transaction is retained, the full balance history can always be reconstructed from inception by summing TDS records. This approach is feasible at moderate transaction volumes where TDS re-scans remain within the available run window.

### Instrument Ledger (IL) pattern

At very high transaction volumes, summing all transactions from inception to answer every balance query is not feasible within a run window. The Instrument Ledger accumulates a pre-computed balance forward in time:

1. Read today's new transactions (new events);
2. Read the prior period's balance (the Ledger);
3. Merge and accumulate → write the new Ledger balance.

The Ledger is an O(1) optimization over the transaction record for balance queries, not a replacement for it. The underlying events are always available for audit and reconstruction; the Ledger answers operational balance queries without rescanning them.

**What both patterns share:** Raw input, standardized events, and accumulated balances are all retained permanently. The architecture choice governs what is *processed* each run, not what is *kept*.

---

## The posting-key trade-off and the interior minimum

Any Instrument Ledger design must choose a **posting key**: the set of dimensions encoded in each balance record. This choice is the central cost-design decision in a posting architecture.

### Too narrow a key

A narrow key produces few balance records with low maintenance overhead. But reports requiring dimensions absent from the key must fall back to rescanning the event history — an O(events) operation rather than an O(balances) operation. The fallback is always available, but its cost scales with transaction volume.

### Too wide a key

A wide key pre-materializes many reporting dimensions into the balance. Reports are cheap. But balance record count grows combinatorially with each additional key dimension, and every new dimension creates a new reconciliation obligation — a new reference master that must stay synchronized with the balance history. Many enterprises have arrived at this condition through decades of "add a new reporting dimension by widening the posting key" decisions: balance structures simultaneously expensive to maintain and still incomplete for outlying queries.

### The interior minimum

The minimum-cost balance design is where:

> (marginal cost of widening the key by one dimension)
> =
> (marginal cost of the event-fallback for the outlying reports that dimension would have answered)

In practice: design the key to answer the bulk of operational reporting directly from the balance. Accept an event fallback for infrequent queries whose cost does not justify permanent key widening.

---

## The Contract Attributes Record and the decoupling principle

The Instrument Pivot principle changes the terms of the posting-key trade-off. Instead of encoding reporting dimensions into the balance key, attributes are carried in a **Contract Attributes Record (CAR)** — a normalized, effective-dated reference record keyed by stable Instrument ID.

At query time, attributes are joined to the balance on the shared Instrument ID. This join is O(1) per balance record — a hash lookup on a stable key. It carries no storage cost (no new balance records), no reconciliation obligation (no new master file to maintain), and covers all historical balance records back to inception without reposting.

The consequence:

> Every attribute added to the CAR is a free additional reporting dimension over the entire accumulated balance history.

This decouples reporting completeness from posting key width. The cost curve's key-explosion term is removed. The event fallback remains available for true audit and edge cases, but the operational path for any question answerable through a CAR attribute is a cheap, pre-accumulated balance plus a single attribute lookup.

---

## Single-pass universality

A direct consequence of the CAR design is that a single accumulation pass can support every reporting perspective — General Ledger, risk, management accounting, regulatory, and operational — without maintaining separate balance stores for each. This is **single-pass universality**: the same event stream, posted once to an Instrument-keyed balance, plus declarative reference-data joins, answers the full declared question space.

Single-pass universality is an architectural claim, not an assumption. It is testable:

- If adding additional reporting capabilities beyond a baseline posting pass costs approximately zero additional processing, single-pass universality holds.
- If additional capabilities require additional sort boundaries, independent accumulation passes, or significant new processing, the divergence and its cause are the finding.

Measurement of this claim requires a controlled cost experiment: establish a baseline (minimum posting pass), add each capability layer, record the marginal cost, and determine whether the final full-capability point is approximately equal in cost to the baseline.

---

## The canonical vs. analytical persistence rule

Not every generated record should become permanent ledger state. The following decision rule applies:

| Record type | Canonical storage? | Rationale |
|---|---|---|
| Source events | Always | Permanent auditable facts |
| Standardized journal entries (SJE) | Always | Auditable transform output; event fallback basis |
| Instrument Ledger balances | Always | Pre-computed operational state |
| Allocation and revaluation SJEs | Always | Explicit accounting events with instrument anchors |
| Perspective-only aggregates | No canonical copy needed | Derivable on demand from canonical state |
| Dashboard and report totals | No canonical copy needed | Derivable on demand; not accounting state |

A perspective aggregate (a reporting view) must remain reconcilable to canonical state. It may be materialized for performance, but materialization is an implementation choice, not a promotion to accounting fact. A report does not become a ledger by being written to disk.

Storing a derived aggregate as though it were canonical ledger state is the same error as widening the posting key: it creates a reconciliation obligation between the stored aggregate and the canonical events, with no mechanism for the aggregate to stay correct when the canonical record is later corrected or amended.

---

## Multi-process topology

A large enterprise or inter-enterprise system is not a single posting process. It is a graph of business processes, each with its own appropriate posting key, state, rules, and consumers:

- **Procurement:** keyed by vendor/counterparty and purchase instrument;
- **Payroll:** keyed by employee and payroll instrument;
- **Revenue:** keyed by customer and revenue instrument;
- **Tax and regulatory:** keyed by jurisdiction-specific requirements.

Each process is a distinct CKB flow with declared inputs, state limits, outputs, and downstream consumers. A common key is any set of attributes appropriate to the process's workload — it is not automatically the same key across processes. Sharing an attribute value (e.g., a date) does not establish business-process equivalence.

Allocations connect separate processes through explicit rules: a proposed relationship, source and destination populations, basis, weights, effective dates, and version. An allocation emits balanced journal entries consumed by existing ledger processes; it does not create a new independent balance store. Perspectives aggregate results across processes; they do not generate accounting transactions.

---

## Relationship to the information-destruction claim

The two observations — posting discards signal, and the CAR design recovers completeness without reposting — are two facets of the same architectural insight:

1. The fixed-posting-key architecture (GL, sub-ledger, data warehouse, data mart) is not a minimal-cost design. It pre-answers a fixed question set at combinatorial balance cost, while destroying the signal needed for unanticipated questions.

2. The Instrument Ledger with CAR attributes answers the same anticipated question set at lower balance cost, retains the event signal for unanticipated questions, and provides event-native substrate for AI and advanced analytics as a natural by-product — not an additional cost.

The claim that event-native data improves model performance remains empirical. The claim that a fixed-posting-key substrate structurally cannot answer questions whose dimensions it discarded is not empirical — it is a logical consequence of how the posting transformation works. These two claims must remain distinct in any empirical experiment or paper.

---

## The Yahoo vs. Google framing

A second analogy addresses why event-native architecture matters for AI specifically, beyond the posting trade-off.

**Yahoo** (1990s) built a manually curated directory. Every answer was pre-categorized by human editors. Fast to query. Cannot answer the question nobody thought to ask. The index is the product, not a window into the underlying documents.

**Google** indexed the raw documents. The index is derived from the source, not a substitute for it. It answers the eleventh question — the one nobody anticipated — because the raw content is preserved.

The same transition applies to enterprise finance:

- **Balance-first systems** (the dominant architecture) post business events into GL balances. The event detail — instrument identity, order date, commitment sequence, amendment history — is destroyed by posting. The system answers the questions its architects anticipated. It cannot recover what was discarded.
- **Business event repositories** retain the pre-posting events. The instrument ledger keeps every event keyed by instrument. Net Income is still answerable — it comes from the posting layer. But so are questions whose signal the GL permanently discarded, because the raw event sequence is preserved.

The analogy is imprecise in one important way: Yahoo's directory was not an *encoder* — it was a manual curation. Posting *is* an encoder. What it discards is determined by the posting key's design, not by editorial judgment. This makes the information loss more tractable: it can be computed from the architecture rather than discovered empirically case by case.

## Open questions

- What is the minimum set of dimensions that the posting key must retain to make an event-fallback unnecessary for declared operational reporting?
- How should partial-history scenarios (truncated event records, legacy migrations) affect the information-preservation claim?
- Can the CAR join principle generalize to inter-enterprise shared reference data, so that each participant enriches balances with its own CAR without disclosing proprietary classifications?
- What controls ensure that a materialized perspective aggregate stays reconcilable when canonical events are corrected after the aggregate was written?
- What is the right grain for the Insight Score in an inter-enterprise shared ledger — per shared event, per instrument, or per period? Who computes it, and is the score itself a shared or private fact?

---

*This document consolidates concepts developed in the Ledger Lab measurement programme (see the `ledger-lab` repository) and belongs in the Sharealedger framework as the information-theoretic motivation for the event-native architecture.*
