# Methodology

How CTL knows what it claims to know. This page indexes the public methodology summaries in the flagship repository's [`methodology/`](https://github.com/culturetechlens/culturetechlens/tree/main/methodology) folder. Standards are cited by ID, never restated loosely — if this page and the methodology folder ever differ, the folder governs.

## The methodology set

- **CTL-MTH-001 — Evidence Grading**
- **CTL-MTH-002 — Verification**
- **CTL-MTH-003 — Source Hierarchy**
- **CTL-MTH-004 — Canonical Counts**
- **CTL-MTH-005 — Verification & Provenance**
- **CTL-MTH-006 — Metrics & Audit Evidence**
- **CTL-MTH-007 — Release Gate**

## The evidence ladder (CTL-MTH-001)

Every claim in every CTL dataset carries one grade:

- **VERIFIED FACT** — established by a primary or authoritative source, fetched and read in full.
- **STRONG EVIDENCE** — supported by credible sourcing that falls short of primary confirmation.
- **REASONABLE INFERENCE** — a labeled conclusion drawn from verified facts; the reasoning is shown.
- **HYPOTHESIS** — a stated conjecture, published only as a question to be tested.

A claim is never published at a higher grade than its source supports, and UNRESOLVED is never asserted as settled (CTL-GOV-004).

## Verification stamps and the snapshot rule

In the knowledge graph, an entity carries a **stamp** when its record has passed verification (VERIFIED or STRONG EVIDENCE). The public graph is exactly the stamped slice of the master record; UNVERIFIED seed-standard rows are never published, labeled or not (CTL Phase 0, snapshot-only, founder ruling 2026-10-19). The current stamped counts are generated into [`counts.json`](https://github.com/culturetechlens/culturetechlens/blob/main/counts.json) — this page deliberately prints none.

## Canonical counts (CTL-MTH-004)

Every number in the repository is **generated, never typed**: `counts.json` is computed from the master data by the scripts in [`tools/`](https://github.com/culturetechlens/culturetechlens/tree/main/tools), and any hand-entered count found in a draft is a defect. Registers — not prose — are the authority for counting.

## Corrections

Errors, when found, are corrected in the open: datasets carry their corrections with them, superseded public snapshots keep their errata attached, and nothing is silently rewritten. See the site's [Corrections](https://culturetechlens.com/corrections) page.