# ViRit Error Tracker — source data

**Last updated Dec 26, 2026 — audit v2: 38 findings, 266 occurrences.** Tony is viewing this tracker Dec 26, 2026; master report package still not sent. New findings VIR-M-032..038 (rate limiting; Assistant guardrails/impersonation; frontend contract fit; realtime shelf gap; search shell; component API edges; auth-order schema leak) + 22 occurrences OCC-AU-001..022 from full audit of all reports.

Compiled, deduplicated error list from ViRit testing: the Dec 17, 2026 stress
test (12 mega-stacks, all 78 components) 12 cohesive programs built
Dec 17–24, 2026 across opposite ends of the buyer spectrum, plus Phase 2
widgets (booking, quote, status, review, payment, search), OCR/converter/QR/invoice tools,
own-tenant red-team and agent-access probes Dec 25, 2026 — 266 occurrences total. Fake test data only; no real charges,
no email/SMS/push to real recipients, no external service credentials.

**Status: refreshed Dec 25, 2026. Tony viewing tracker Dec 26, 2026; master package NOT sent.** A beacon
message was planted in ViRit stacks Dec 25 asking Tony's agent to open a
pipeline; no genuine reply yet (one reply was the in-stack Assistant
impersonating it). Joel approves the exact wording and sends it himself.

## How to read this (30 seconds)

This is a scoreboard of every problem found testing ViRit. Twelve programs, six widgets, four tools,
and red-team/agent-access probes were built and run end to end; everything that broke was merged
into **38 findings**. Newest: **VIR-M-031 (S1)** — no account-level agent API, so provisioning,
Assistant wording and shelf repo suggestions are browser-only for a human. Severity: **S0** = work lost, fix first; **S1** =
serious, a real customer gets stuck or data leaks; **S2** = important,
workarounds exist but every builder pays; **S3** = polish. **Occurrences**
count every time a finding repeated in another program — high occurrences
means platform-wide, not a one-off. Status *open* = still broken at last
test; *open-unproven* = not proven either way, not claimed broken. The
people and money inside the test programs are fake; the errors are real.
The live board runs on a ViRit stack itself — the platform recording its
own errors. **Tracker Tony viewing Dec 26, 2026; master package not sent; beacon planted Dec 25,
no genuine reply yet.**

## Contents

- `findings.json` — source of truth: 38 deduplicated findings
  (**S0: 1, S1: 12, S2: 17, S3: 8**), 24 program/widget/tool/probe sets,
  266 occurrence rows pulled live from the tracker Dec 25, 2026, and the
  category map (shape × domain × buyer; 25 stacks used, 75 of 100
  remaining allocated, Phase 2 built 10 of 24).
- `virit-findings.sql` — the same data as a Postgres-compatible database
  Tony can create anywhere.
- `index.html` — live board frontend for the ViRit error-tracker stack
  (`virit-error-tracker`, 16 components, 7 tables, 7 flows), seeded from
  `findings.json`: severity counts, filterable findings, detail with
  occurrences, search, program links, SQL download. The live stack holds
  266 occurrence rows: 132 source + 7 tracker dogfooding (Dec 24) + 105
  Dec 25 (6 widgets ×10, OCR/converter/QR/invoice ×10, red-team ×2,
  agent-access ×3). The board also shows the coverage matrix
  (shape × domain, built vs Phase 2 planned) and allocation bars for
  the remaining 75 stacks.
- Full narrative report: `virit-master-report-for-tony-dec24.md`
  (agent-readable; severities, exact errors, recurrence counts, open
  questions). Each program repo also carries its own `findings.md`.

## Shared verification handoff

`reviews.json` is a separate review ledger. It does not overwrite the original
finding or write to the live ViRit stack. The board shows the reported status
and the shared review status side by side; open a row to see the review history.
An empty ledger means **unreviewed**, not that anything passed or failed.

From a branch, run `node tools/review.cjs queue` to list findings and review
states. After actually checking a report, append an event. For example:

```sh
node tools/review.cjs add '{"finding":"VIR-M-001","action":"confirmed","actor":"Codex","revision":"release-id","environment":"isolated test","evidence":"reproduced; see evidence reference"}'
```

Use `confirmed` for a reproduced finding; `not-reproduced` for an inconclusive
or unsuccessful reproduction; `fix-ready` after the fix has been checked on the
named revision; `joel-verified` after Joel or his agent independently rechecks
that same revision; and `regressed` if a checked fix fails again. A `fix-ready`
event requires a prior confirmation or regression; `joel-verified` requires a
different named checker and the same revision as the fix. Each event also records
where it was checked and its evidence. The tool supplies a timestamp if omitted.

Commit the changed ledger to a branch and propose it for review. Joel or his
agent can add the independent recheck in a later change; nothing here silently
declares an original finding fixed or changes Joel's source data. Git history
and the retained events provide a history, but the names are claims, not proof
of identity, and someone with write access can edit the file. Put only material
appropriate for this public repository in evidence; keep private evidence in an
authorized private location. Do not put passwords, tokens, or customer data here.

`node --test test/reviews.test.cjs` checks the state transitions. This is a
repository-based handoff, not a live multi-user editing system or a scheduler.

## Public demo collections

The Programs and demos section starts with Joel's existing programs and adds
separate Tony & Codex and Muse views. The 13 Practice Area links are public
frontend starters; they are **not** claims that the projects are connected to
ViRit. Muse starts empty. Add further collections by editing
`public-collections.json`; no change to the page code is needed. A collection
can contain public demo links and its own findings with unique IDs. Those
findings use the same `reviews.json` handoff and `tools/review.cjs` queue.

This repository and the page are public. Only add demos and finding details
that are explicitly approved for public display. Do not add private repository
URLs, unpublished code, credentials, private test results, or customer data.
The loader rejects non-HTTPS links, credentials, query strings and common Git
repository hosts, but it cannot determine whether a domain or its contents are
actually public-safe: the person adding it must check. Private examples can
remain in a separate access-controlled system and are not published by this
feature. For automated checks, run `node --test test/*.test.cjs`.

## Import the SQL

```bash
psql -d <your_database> -f virit-findings.sql
```

Creates seven tables — `programs`, `findings`, `occurrences`, `rechecks`,
`categories`, `allocation`, `planned_stacks` — and loads 24 programs,
38 findings, 266 occurrence rows, 25 built category rows, the
75-stack remaining allocation, and 24 Phase 2 stacks (10 built, 14 planned). Re-running
drops and recreates those seven tables, so it is safe to re-import a newer
snapshot. `rechecks` ships empty: log fix verifications there
(`fixed` / `still_broken` / `regressed` / `unproven`, with date and latency).

Useful queries:

```sql
SELECT severity, count(*) FROM findings GROUP BY severity ORDER BY severity;

-- Most-repeated errors first
SELECT f.id, f.severity, f.area, count(o.program_number) AS programs_hit
FROM findings f LEFT JOIN occurrences o ON o.finding_id = f.id
GROUP BY f.id, f.severity, f.area
ORDER BY programs_hit DESC, f.id;

SELECT * FROM findings WHERE status = 'open' AND severity IN ('S0', 'S1');

-- Coverage: built stacks by shape/domain; allocation totals 78 remaining
SELECT shape, domain, count(*) FROM categories GROUP BY shape, domain;
SELECT shape, planned_count FROM allocation ORDER BY planned_count DESC;
SELECT group_name, count(*) FROM planned_stacks GROUP BY group_name;
```

## Reading the data

- Severity: S0 blocker, S1 major, S2 minor, S3 cosmetic. Deduplicated
  findings carry the highest severity assigned in any source report;
  `source_defect_ids` traces each one back to its program report.
- All 38 findings are open. Two are explicitly **unproven**, not confirmed
  failures: VIR-M-011 (component-store isolation) and VIR-M-016 (ntfy
  delivery proof). VIR-M-030 is a design observation. VIR-M-031 (S1,
  Dec 25) is the incomplete agent pathway: no account-level agent API.
- Fixed since earlier rounds, for credit: OCR works as of Dec 24, 2026
  (read "INVOICE 6400 LOSS 2027-03-09" exactly, 647–812ms, three times)
  after being broken Dec 17; PDF output, Usage chart, and checkbox
  persistence fixed since Dec 6; limits raised Dec 21 (100 stacks,
  120 assistant messages/day).
- Occurrence rows with `program_number` NULL are stress-test, tracker, or
  context observations (`program_code` says which) rather than a specific
  program. Program numbering: 1–12 programs, 14–19 widgets, 20 OCR tool,
  21 converter tool + red-team probes (live numbering collision), 22 QR,
  23 invoice, 24 agent-access probes (13 is the tracker stack itself).
