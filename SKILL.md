---
name: deep-audit
description: Use when the user says audit, deep audit, deep review, full review, or production-readiness check on code, or invokes /deep-audit — the DEFAULT for any code-audit request (branch diff, PR, commit range, path, or module) unless the user explicitly names another review tool. Especially AI-written code, or changes touching money, data integrity, delivery, auth, or external integrations.
---

# Deep Audit

Zero-assumption code audit for production code that cannot have mistakes. Core principle: **every claim about code behavior carries a citation to lines read in this audit.** No memory, no "should be fine", no size exemptions. Tuned to the bug classes AI-written code empirically produces most.

## Invocation

`/deep-audit [target] [--security] [--fanout]`

| Arg | Meaning |
|---|---|
| (none) | Current branch diff vs `merge-base` with main — plus full outward trace |
| `target` | Path, PR number, commit range, or module — overrides default |
| `--security` | OFF by default. Adds Pass 3.8 security lens |
| `--fanout` | OFF by default. Fans Pass 3 lenses + Pass 4 verification to subagents; Passes 0–2 and 5 stay inline |

Output is a **report only**. Never edit code during an audit; fixes happen after an explicit go.

## Non-negotiables

1. **Eyes-on rule.** A behavioral claim is valid only if backed by `file:line` read during THIS audit. Prior sessions, memory, and plausibility are not evidence.
2. **Verified-callee rule.** Every function/method the audited code invokes gets read directly and logged — regardless of size. "It's a small helper" is the assumption this skill exists to kill.
3. **Environment-truth rule.** Every external touchpoint (secret name, env var, config key, table/column, endpoint, path, queue) is verified against a working consumer in the repo — grep it, cite it. Names from memory are findings, not facts.
4. **No early exit.** The audit ends when the ledger is complete, not when findings feel sufficient. Finding count is never a stop condition.
5. **Banned phrases** — writing any of these means stop and go read: "should be fine", "likely works", "presumably", "standard implementation", "unlikely to matter", "trivial".
6. **Efficiency = no duplicate reads, never fewer reads.** Each file is read fully exactly once (Pass 1); later passes work from notes plus targeted line-range re-reads. Skipping a callee read to save tokens is the one economy that defeats the audit.

## The Passes

Run in order. Keep a ledger + notes file in the scratchpad (survives compaction). Announce scope in one line before Pass 1.

### Pass 0 — Scope
0.1 Resolve target: default `git fetch origin` then diff vs `merge-base HEAD origin/main`; else the given path/PR/range.
0.2 Parse flags; state which lenses will run.
0.3 Create the **audit ledger** in scratchpad: one row per in-scope file and changed symbol. Rows only leave the ledger with a verdict.
0.4 One-line scope declaration to the user.

### Pass 1 — Map (the only full-read pass)
1.1 Read every in-scope file **end to end** — never just diff hunks; the violated invariant lives 40 lines above the hunk.
1.2 For each changed/new symbol: grep ALL call sites repo-wide. Add every caller to the ledger.
1.3 Enumerate everything the changed code calls; add callees to the ledger, recursing until a framework/stdlib boundary. Record each boundary as an explicit named trust (`trusting: PDO::prepare per PHP docs`), never a silent skip.
1.4 External-touchpoint inventory: secrets, env vars, config keys, tables/columns, endpoints, paths, queues, cron entries. Verify each against a working consumer (grep + cite).
1.5 While reading, take margin notes per file: contracts (inputs/outputs/invariants/units), state touched, error paths, suspicions. These notes are the working set for Pass 3 — this is what makes one full read enough.

### Pass 2 — Trace
2.1 For each entry point into changed code: walk the data end to end — origin → every transform → sink (DB write, response, log, side effect). Cite every hop.
2.2 Callee verification: read each ledger callee, log `symbol — file:line — verdict`. No size exemption.
2.3 Caller contract check: for each caller, confirm the changed code still honors what that caller assumes — types, nullability, error behavior, ordering, units, timezone, encoding.
2.4 State & lifecycle: what persists across calls (rows, caches, globals, files, sessions); who else reads/writes it; what happens under concurrent invocation.
2.5 Log suspicions as raw entries — judged in Pass 4, not here.
2.6 **Byte-identity check** — applies whenever the change claims to preserve anything; skip only when behavior change is the stated intent (then report `n/a`):
   - **Pure-insertion claim** (surgical fix): `git diff --numstat` — every deletion is a violation to explain or a finding.
   - **Moved/extracted code:** moved block byte-identical to its origin; any drift during the move is an unreviewed edit — flag it.
   - **"No behavior change" refactor:** every deleted line mapped to its replacement; each mapping shown equivalent for the same inputs (cite both sides). Unmapped deletion = finding.
   - **Outputs:** where the change claims output stability (serialized formats, API response shapes, generated files, log formats), diff a representative before/after — consumers parse bytes, not intent.
   - **Scope drift:** diff touches only files the task owns; incidental churn in unowned files emits a P3 finding in the report — a coverage-table or watch-item mention is not enough.
2.7 **Main-drift check (merge skew)** — the diff vs merge-base is blind to what landed on main after the branch was cut. Run `git log --oneline <merge-base>..origin/main -- <in-scope files + files holding traced callers/callees>`; read every hit and check it against the branch's changes for semantic conflict: renames/deleted symbols the branch still uses, new callers of behavior the branch altered, sibling logic that drifted. Each unreconciled interaction is a finding. Zero hits is also a result — the report states it either way.
2.8 **PR hygiene** — when the target is a PR, or the audited branch has an open PR (`gh pr view`), audit the PR text like a mini-PRD (tag findings `pr-hygiene`):
   - **Description truth:** every claim in the title/body verified against the actual diff — feature list matches what changed, scope statement matches files touched, byte-identity/scope claims match `numstat`, cited verification evidence actually exists. Stale text from an earlier revision of the branch = finding.
   - **Undisclosed changes:** anything in the diff the description doesn't mention (mirror of scope drift, from the reviewer's side).
   - **Gate completeness:** derive the gates the diff itself requires and check the PR states them — schema/data migration steps and their ordering; environment-confirmation gates for every new external touchpoint (secret, env var, table, endpoint); deploy-order constraints (must land with/after X, run script before enable, feature ships OFF); on-box verification steps; a rollback that actually reverses the change. Each missing needed gate = finding with paste-ready gate text for the PR body.

### Pass 3 — Hunt
**Load `references/ai-bug-patterns.md` now** and run each lens as its own sweep over the ledger, using the Pass 1–2 notes plus targeted line-range re-reads. One lens at a time; each candidate finding gets `file:line` + the lens's class tag.
3.1 Logic & contracts — wrong behavior in runnable code (class E, A-adjacent).
3.2 Edges & boundaries — nulls, zero, off-by-one, TZ, money math (class D).
3.3 State & concurrency — races, TOCTOU, idempotency, transactions (class F).
3.4 Error handling & silent failure — swallowed errors, fail-open fallbacks (class C).
3.5 Hallucination & integration — every identifier, package, key, column proven to exist (classes A, B).
3.6 Reuse & duplication — reimplemented helpers, divergent copies, convention breaks (classes G, H).
3.7 Test integrity — special-casing, weakened asserts, mocks reachable in prod (class I).
3.8 **`--security` only:** security lens (class J) — injection, authz, secrets, crypto, input validation.

### Pass 4 — Verify (adversarial)
4.1 For each candidate finding: attempt to REFUTE it — re-read the exact lines fresh and try to construct the concrete state/inputs that trigger it.
4.2 Refuted → drop with a one-line note in the ledger. Trigger constructed → `CONFIRMED`. Unrefuted but not concretely reproducible → keep as `PLAUSIBLE` with what's missing stated. Never silently drop.
   Two refutations that don't count:
   - **Spec silence.** For identity/dedupe/lookup comparisons, missing canonical-form normalization (email case, phone formatting, trim) is at least PLAUSIBLE — established data conventions stand in where the spec says nothing. "Unspecified" refutes nothing.
   - **Test-environment tolerance.** Concurrency and durability hazards are judged against the real deployment target the code models (database, queue, multi-worker), never against the single-threaded stub or in-memory stand-in it runs on today. A money/data-path race is a finding regardless of the current store.
4.3 Coverage audit: every ledger row has a verdict. A gap means return to the pass that owns it — not proceed to report.

### Pass 5 — Report
5.1 **Fix validation** — before writing the report, mini-audit every proposed fix against the Pass 1–2 map: does it hold for every caller already traced? Does it introduce any class from the taxonomy (a fix adding a silent fallback is a new finding, not a fix)? A fix that fails validation gets rewritten or downgraded to a described problem with `Fix: needs design — <why>`.
   **Fix minimality** — a fix is the smallest change that makes the finding's failure scenario impossible. Test each fix: does every line of it serve THIS finding? Refactors, restructuring, "better" designs, and neighboring cleanups the defect doesn't require are stripped from the fix and recorded as separate P3 findings or Gotcha follow-ups — never smuggled into the fix. A fix whose diff would exceed the defect's footprint gets rewritten or downgraded to `needs design`.
5.2 **Citation recheck** — re-open every cited `file:line` in the surviving findings; confirm the line numbers and quoted anchors are exact. A stale citation makes the finding non-actionable.
5.3 **Blind readback** — reread the draft as an agent with zero context from this audit: every symbol has a path, every fix locates itself by anchor, nothing references "the function above" or conversation history. Fix what fails.
5.4 Emit exactly the schema below. No code edits. Apply fixes only on explicit go.
5.5 **Verdict first, everywhere.** The report's first line is the verdict, and the reply to the user starts with the same verdict word before anything else. See Verdict rules.

## Verdict rules

Exactly one of three words, decided mechanically from what survived Pass 4:

| Verdict | When | Meaning to the user |
|---|---|---|
| **FIX** | At least one finding, any severity P0-P3, that needs a change | Do not merge yet; apply the fixes. Say how many and the worst severity: `FIX: 1 P1, 2 P3`. |
| **SHIP WITH NOTES** | Zero findings; one or more Gotchas & Watch Items (deploy order, box gates, hazards to watch) | Nothing to change in the code. Merge is fine; read the notes. |
| **SHIP** | Zero findings and nothing worth a note | Clean. |

- A finding always carries a fix. Anything that needs no change is a note under Gotchas & Watch Items, never a finding. So a P3 that needs a change is FIX, and a hazard with nothing to change is a note.
- Never write "SHIP WITH FIXES", "ship with fixes (P3 only)", "DO NOT SHIP" or any other hybrid. Severity lives in the count after FIX, not in the verdict word.
- A finding marked `Fix: needs design` or awaiting an outside fact (a box check) is still FIX: something must change before merge.

## Report Schema

Every audit produces this shape — all fields required, findings ordered P0 → P3. **The report is written for a blind agent**: someone with none of this audit's context must be able to execute every fix and verify it, using only the report and the repo.

```markdown
**Verdict: FIX | SHIP WITH NOTES | SHIP** — <FIX: count and worst severity, e.g. "1 P1, 2 P3"; otherwise one sentence why>

# Deep Audit — <target>

**Scope:** <files/symbols audited, diff base, LOC read> · Lenses: <core | core+security> · Mode: <inline | fanout>
**Byte identity:** <pure insertion verified (numstat 0 deletions) | moved code identical | deletions accounted N/N | output stability verified | VIOLATED — see DA-x | n/a — behavioral change intended>
**Main-drift:** <clean — 0 commits on main since merge-base touch in-scope files | N commits examined, no semantic conflict | CONFLICT — see DA-x | n/a — target is not a branch diff>
**PR hygiene:** <accurate, gates complete | DEFECTS — see DA-x | n/a — no PR exists>

## Findings

### DA-1 · P0 · <Class> · CONFIRMED
- **Where:** `path/file.ext:123`
- **Problem:** <one-sentence defect statement>
- **Trace:** <evidence chain with file:line hops showing how bad state reaches the defect>
- **Failure scenario:** <concrete inputs/state → concrete wrong outcome>
- **Fix:**
  - *Anchor:* `path/file.ext:123` — exact existing code quoted, enough to locate unambiguously
  - *Change:* exact replacement code, or an instruction precise enough to admit only one implementation
  - *Verify:* command or concrete check proving the fix landed and the traced callers still hold

### DA-2 · P1 · <Class> · PLAUSIBLE
- (same fields, plus:) **Unverified because:** <what would confirm/refute it>

## Gotchas & Watch Items
- <non-bug hazards: deploy ordering, migration needs, config prerequisites, perf cliffs>

## Coverage
| Item | Status |
|---|---|
| `file.ext` | traced fully |
| `helper()` | read, verified — file.ext:45 |
| `<anything skipped>` | SKIPPED — <reason> |

Trust boundaries declared: <list>
Refuted candidates: <count> (details in ledger)
```

Severity: **P0** data loss / money / outage / silent corruption · **P1** wrong behavior on a realistic path · **P2** edge case or latent hazard · **P3** hygiene, maintainability, drift.

## Rationalizations — each means STOP and read the code

| Excuse | Reality |
|---|---|
| "3-line function, obviously fine" | Off-by-ones and wrong attributes live in 3-line functions. Reading it costs seconds. |
| "That's framework code" | Then declare the trust boundary in the ledger by name. Anything in-repo gets read. |
| "Small diff — whole-file read is waste" | Diff hunks hide the invariant above them. Full file, once. |
| "I know this file from before" | Memory is not eyes. Read it in this audit. |
| "Found 5 bugs already, report now" | Incomplete ledger = incomplete audit. Keep going. |
| "The secret/config name looks right" | Wrong-integration-values is a top AI bug class. Grep a working consumer. |
| "Tests pass, so the logic is right" | Tests were often written by the same process with the same blind spots. Check the tests too (lens 3.7). |
| "This lens won't find anything here" | Lenses run unconditionally. Cheap when clean, decisive when not. |
| "The refactor is obviously equivalent" | Equivalence is proven — byte identity, or every deletion mapped to its replacement. Never asserted. |
| "While fixing this, might as well restructure the module" | The fix ends where the failure scenario ends. Improvements beyond the defect are separate findings, not riders on the fix. |
| "The PR description is close enough" | The description is claims — a deployer acts on it. Wrong scope, missing migration step, or absent gate misleads exactly the person merging to prod. Verify it like code. |
| "The comment says it's intentional" | A comment is a claim, not sign-off. A fail-open or hazard on a money/auth/data path stays a severity-ranked finding — record the claimed intent inside the finding, don't demote it to a watch item. |
