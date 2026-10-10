# legal_authority_system — organelle mapping decisions

Tier C (declared). Reviewed 2026-10-10 under the corrected doctrine
(decompose ACTUAL capabilities; map-or-design per unit, justified).

## What the repo actually contains

Verified at clone (commit `9355033`, "Initial commit"): the repo holds
**exactly two files** — `README.md` (7 lines) and `LICENSE`. There is no
engine code, no scripts, no data. The task brief said "README+LICENSE plus
engine code; mixed" — the engine code does not exist in the repo.

## Capability units found

Zero realized units. The README declares one intended capability:

| Intended unit | Source | Organelle ops | Decision |
|---|---|---|---|
| BC/Canada legal-source engine: official statutes first, provenance always attached, secondary sources ranked, no uncited model output as law | `README.md` | `resolve_source`, `rank_authority`, `attach_provenance`, `cite` | **Tier C declared** (`ls`). Contracts written from the README's own words; valence honestly Candidate; no live registration. |

## Why Tier C, not A/B

Tier A needs Rust computation; Tier B needs computation in some language to
host behind a surface adapter. This repo has no computation. The standard's
Tier C exists exactly for this: "Docs-only / unmigratable. Manifest only,
valence Candidate/Disproven, no live registration." Declaring the contracts
now means a future engine implements against a fixed contract instead of
inventing one later.

## Reference-organelle check (all 12 considered, none adopted)

- `ref-http-fetch`: retrieves bytes over HTTP; the engine's core is
  *adjudicating legal authority*, not fetching pages. Wrong layer.
- `ref-scrape-extract`: extracts text from web pages; says nothing about
  whether a source is an official statute. Wrong computation.
- `ref-json-validate`: checks JSON shape; provenance is a legal-publishing
  property, not a schema. No overlap.
- `ref-ledger-append`, `ref-kv-store`, `ref-hash-seal`, others: no overlap.
- Verdict: the authority-ranking + provenance discipline is domain logic
  with no reference equivalent. Declared purpose-built.

## Execution facts

- No live process: no envelope to enforce, no kill to demonstrate.
  `execution.json` records this explicitly (zero envelope, n/a kill) rather
  than leaving it ambiguous.
- Provenance: build source commit pinned (`9355033`); valence Candidate.
- Codon `ls`: checked unique against all ref organelles and all migrated
  repos (wave 1–6 + refs) — no collision.
- Tests: the repo has no test harness; none added (nothing to test).
  Manifest is machine-validated by the migration worker against
  `organelle-manifest` v1 (schema_version "1", all required fields present,
  write op gated on `tier-c-declared-only`).
