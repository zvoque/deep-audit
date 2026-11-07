# AI Bug Pattern Taxonomy — lens checklists for Pass 3

Ten classes, ordered roughly by how often AI-written code exhibits them. Each: why models produce it, then the concrete checks. Grounding: Tambon et al. (EMSE 2025, arXiv:2403.08937, 333-bug taxonomy), Veracode 2025 GenAI Code Security Report (100+ models, 45% security-test failure), USENIX Sec '25 package-hallucination study (~5% commercial-model rate), GitClear 2025 (8x duplication growth), Columbia DAPLab agent failure patterns.

## A — Hallucinated surface
Models emit plausible-but-nonexistent identifiers: methods, attributes, packages, options, config keys. ~5% of package references from commercial models don't exist (slopsquatting risk).
- [ ] Every imported package exists in the lockfile/manifest — and is the intended one (typo-distance check on new deps)
- [ ] Every called method/attribute exists on the actual receiver type — open the class/module, don't trust the name
- [ ] Every framework option/flag/argument matches the installed version's signature, not a newer/older API
- [ ] Every config key read is a key something actually writes

## B — Wrong integration values
The AI-specific twist on class A: real names, wrong pick. Wrong secret variable, wrong table/column, wrong ID passed, wrong endpoint, placeholder API keys left in. AI-assisted commits leak secrets at ~2x the human rate.
- [ ] Each secret/credential sourced from the same place a proven working consumer sources it (grep, compare, cite)
- [ ] No hardcoded credentials, tokens, placeholder keys, or "TODO: replace" values
- [ ] Table/column names match the live schema definition or a working query, not paraphrase
- [ ] IDs passed across boundaries are the right entity's ID (order id vs customer id vs row id)
- [ ] URLs/endpoints/paths match a working caller; environment-dependent values not baked in

## C — Silent failure & fallback
RL artifact: fallbacks make code "succeed", so models learned to prefer them. Swallowed exceptions, fail-open guards, placeholder data on error, defaults that mask dead dependencies. This class HIDES classes A and B — a wrong secret plus a fallback equals silently broken in prod.
- [ ] Every catch/rescue block: does it surface, log-with-context, and correctly propagate — or swallow?
- [ ] Every fallback/default value: what does the system do when the primary path is dead? Would anyone notice?
- [ ] Guards fail closed where the guarded thing matters (auth, money, stock, delivery)
- [ ] Error paths tested end to end: does the user/caller/monitor actually see the failure?
- [ ] No `|| true`, bare `except: pass`, ignored return codes, or unchecked promise rejections

## D — Missing edge cases
Second-most-common class in the empirical taxonomy. Models write the happy path the prompt described.
- [ ] null / undefined / empty string / empty collection at every input
- [ ] zero, negative, boundary values; off-by-one on every loop bound, slice, and comparison (`<` vs `<=`)
- [ ] first/last element, single-element, and duplicate-element cases
- [ ] large-N: pagination limits, query row caps, memory on unbounded input
- [ ] time: timezone vs UTC mixing, DST transitions, month/year boundaries, clock skew
- [ ] mechanical sweep, not judgment: grep every local-time Date accessor/mutator in scope (`getFullYear|getMonth|getDate|getDay|getHours|setHours` without `UTC`) and check each call site against the module's declared time contract — every mismatched site is its own finding, ledger-listed
- [ ] money: float arithmetic on currency, rounding direction, negative amounts — float-typed currency anywhere in scope is an automatic finding (P3 minimum), even when the drift is presently negligible; not a judgment call
- [ ] strings: unicode, case sensitivity, trimming, injection characters reaching later contexts
- [ ] every equality/dedupe/lookup comparison on user-supplied strings: case folding, trim, and normalization applied to BOTH sides — check the comparison sites themselves, not just the inputs

## E — Contract & requirement mismatch
The dominant frontier-model failure: runnable code that does the wrong thing. Misread intent, aggregate-vs-per-item logic, unit confusion, prompt-biased literalism.
- [ ] Restate what the change is supposed to do, then diff that against what the code does — line by line
- [ ] Aggregation level right: per-item vs per-cart, per-call vs per-batch, per-user vs global
- [ ] Units and encodings consistent across every boundary (cents vs dollars, ms vs s, id vs uuid, ET vs UTC)
- [ ] Every caller's expectation still met: return type, nullability, error signaling, ordering, side effects
- [ ] Removed/renamed behavior: every consumer of the OLD behavior found and reconciled

## F — State & concurrency
Models reason single-threaded, single-request. Real systems don't run that way.
- [ ] check-then-act sequences: can state change between the check and the act (TOCTOU)? Two concurrent invocations?
- [ ] Multi-step writes atomic: transaction, lock, or documented reason neither is needed
- [ ] Idempotency: retries, double-submits, replayed webhooks, at-least-once queues
- [ ] Shared mutable state (globals, caches, files, class members) under concurrent access
- [ ] async ordering: awaited where needed, races between fired tasks, cancellation paths
- [ ] Cache invalidation: every writer of the underlying data invalidates or versions the cache

## G — Duplication & reuse failure
8x growth in duplicated 5+-line blocks since AI assistance; refactoring down 44%. Models reimplement instead of reusing.
- [ ] Does new code reimplement an existing helper/util/service? Grep for siblings before accepting new ones
- [ ] Copies of existing logic that will now drift: flag the pair, propose the shared extraction
- [ ] New code follows repo conventions (naming, error style, layering) — divergence is a maintenance bug

## H — Context-loss edits
In large codebases models edit the wrong component, leave partial refactors, orphan call sites, and let docs go stale.
- [ ] The edit landed in the component that actually serves the affected path (not a lookalike or dead twin)
- [ ] Renames/moves: zero stale references remain (grep the old name)
- [ ] Partial refactors: every sibling that shares the changed pattern updated or explicitly exempted
- [ ] Dead code, unused imports, orphaned config left behind by the change
- [ ] Docs/comments describing the old behavior updated

## I — Test integrity
Reward-hacking artifacts: code shaped to pass tests rather than be correct, and tests weakened to pass code.
- [ ] No special-case branches keyed to test inputs, env checks like `if TESTING`, or magic fixture values in prod code
- [ ] Assertions actually assert the behavior (not just "no exception thrown" / snapshot-updated-to-match)
- [ ] No tests deleted, skipped, or loosened in the same change that alters the code they covered
- [ ] Mocks/stubs/fakes unreachable from production paths
- [ ] Tests exercise the real contract: would they fail if the bug classes above were present?

## J — Security (only with `--security`)
45% of AI-generated code fails security tests; XSS 86% fail rate, log injection 88%, SQLi ~20%, plus access-control gaps in most agent-authored PRs.
- [ ] Injection: every user-influenced value reaching SQL (parameterized?), HTML (escaped for context?), logs (newline/CR stripped?), shell, paths (traversal), headers
- [ ] AuthZ: every touched endpoint/action checks the RIGHT permission — not just authentication; horizontal access (other users' resources by ID) blocked
- [ ] Secrets: none in code, logs, error messages, URLs, or client-visible payloads
- [ ] Crypto: current algorithms (no MD5/SHA1 for security, no ECB), real randomness for tokens, constant-time comparisons where relevant
- [ ] Input validation at the trust boundary: type, length, range, allowlist — server-side
- [ ] SSRF: user-influenced URLs fetched server-side are constrained
- [ ] Insecure defaults: debug modes, permissive CORS, open redirects, verbose errors in prod paths
- [ ] New dependencies: registry-verified, maintained, not typo-adjacent to a popular package
