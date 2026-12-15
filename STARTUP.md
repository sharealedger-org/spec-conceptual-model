# Startup Checklist — Sharealedger Conceptual Model

Read this at the start of every working session before doing anything else.

---

## Every session

1. **Read [`README.md`](README.md)** — repo structure and what lives where
2. **Read [`work-log.md`](work-log.md)** — open items, last session summary,
   confidentiality notes
3. **Ask the user** — "Which project do you want to work on, or is this a
   framework/repo-level session?" Then read only that project's files.

## Only after the user chooses a project

4. **Read `projects/<name>/log.md`** — what was done last session and current state
5. **Read `projects/<name>/todo.md`** — active task list; check HIGH items first
6. **Read `projects/<name>/README.md`** only if you need deeper context

## Active projects

| Project | README | Todo | Log |
|---|---|---|---|
| Hospice App | [`projects/hospiceapp/README.md`](projects/hospiceapp/README.md) | [`todo.md`](projects/hospiceapp/todo.md) | [`log.md`](projects/hospiceapp/log.md) |
| Shared Storage | [`projects/shared-storage/README.md`](projects/shared-storage/README.md) | [`todo.md`](projects/shared-storage/todo.md) | [`log.md`](projects/shared-storage/log.md) |
| Ledger Lab | [`projects/ledger-lab/README.md`](projects/ledger-lab/README.md) | [`todo.md`](projects/ledger-lab/todo.md) | [`log.md`](projects/ledger-lab/log.md) |
| Small Venture Sample | [`projects/small-venture/README.md`](projects/small-venture/README.md) | [`todo.md`](projects/small-venture/todo.md) | [`log.md`](projects/small-venture/log.md) |
| FPEM Open Source | [`projects/fpem/README.md`](projects/fpem/README.md) | [`todo.md`](projects/fpem/todo.md) | [`log.md`](projects/fpem/log.md) |

---

## Repo structure

```
conceptual-model/
├── STARTUP.md          ← you are here
├── README.md           ← full repo guide
├── work-log.md         ← repo-level session log and open items
│
├── framework/          ← generalized principles for shared ledgers
│   ├── open-accounting-framework.md
│   ├── open-accounting-model-brief.md
│   ├── event-ledger-and-posting-architecture.md  ← WHY the instrument ledger; posting trade-offs
│   ├── practical-implementation-roadmap.md
│   ├── perspective-derivation-and-persistence.md
│   └── ledger-types-and-fund-dimensions.md
│
├── projects/           ← goal-directed work threads (what to build)
│   ├── hospiceapp/     ← hospice caregiver shared ledger
│   ├── shared-storage/ ← provider-independent storage contract
│   ├── small-venture/    ← small-scale shared ledger sample (Python, synthetic fixture)
│   ├── ledger-lab/     ← reference implementation spec
│   └── fpem/           ← open-source FPEM platform (Svayam Infoware / Sharealedger)
│
└── sources/            ← contributed materials (copyright retained by contributors)
    ├── theoretical-foundation.md
    ├── VA Data Samples and Specs.xlsx
    ├── GenevaERS/
    └── presentations/
```

---

## Companion repository

**Ledger Lab** (`ledger-lab/`) is the executable measurement counterpart to this conceptual model. It runs cost-curve experiments on a Virginia state procurement corpus (~133M transactions) to test core architectural claims: that an instrument-keyed CKB posting architecture costs less to operate than a GL-keyed architecture, and that the event-native substrate preserves information the posted substrate permanently discards. The framework documents here — especially `event-ledger-and-posting-architecture.md` — record the conceptual claims that Ledger Lab is testing. The repo lives separately at `ledger-lab/` and is not imported here; this workspace has a `projects/ledger-lab/` folder that holds the spec and coordination files.

---

## Confidentiality rule

Do not use specific institution names in this public repo. Use generic descriptions:
- "global financial institution" or "major global bank"
- "major U.S. insurer"
- "major U.S. agency" for VA / government context

See `work-log.md` for the full confidentiality notes and history of fixes.
