# Super Coding Guidelines

This file is the authoritative agent-facing checklist for `brimdata/super`.  
It integrates the detailed guidance in `programmer-guidelines.md`, which was derived from repeated `nwt` review patterns.

## PR Scope And Diff Hygiene

- Keep each PR single-purpose.
- Split cosmetic edits (whitespace, renames, comment-only cleanup) from behavior changes.
- Keep diffs high signal-to-noise and avoid unrelated churn.
- If a test file already covers the feature, add cases there instead of creating a new file.
- Do not remove test lines unless you understand and preserve their unique coverage.

## Code Shape And Naming

- Structure code so the happy path reads straight down; handle failures in early branches.
- Prefer type switches over chains of type assertions when checking multiple concrete types.
- Match established names from nearby code and sibling packages.
- Follow repository style conventions (e.g., `switch default` placement, common local names).
- Extract a helper when the same non-trivial multi-line pattern repeats.
- Keep related helpers/functions together for readability.
- Use idiomatic Go APIs; return concrete types from constructors when practical.

## Correctness, Invariants, And State

- Do not rely on fragile implementation details that may change.
- If a behavior depends on an invariant, document the invariant and why it is safe.
- Avoid package-level mutable state, especially context-derived values.
- Be careful with slice reuse; avoid reuse when callees may retain backing storage.
- If a comment says a value is copied/isolated, ensure the code actually performs that copy.
- Remove dead code, unused imports, and stale helpers in the same PR that makes them obsolete.

## Runtime And Performance Expectations

- Maintain SAM/VAM behavioral parity for semantic behavior changes.
- For runtime behavior changes, validate both runtimes explicitly.
- Add or update regression coverage for each bug fix.
- Prioritize edge-case tests involving `null`, `missing`, and `error`.
- Include `vector: true` for vector-runtime ztests.
- Treat hot paths carefully: avoid unnecessary branches and allocations; justify unavoidable overhead.

## Errors, Comments, And Documentation

- Prefix error messages with the operation/function name when useful (e.g., `map: ...`).
- Keep error text precise, consistent, and user-traceable.
- Keep comments/docstrings synchronized with current signatures and behavior.
- Update docs when APIs/signatures/semantics change.
- Proofread comments and user-facing strings for grammar, typos, and stale references.

## Submission Checklist

- Run `gofmt`/`goimports`.
- Confirm no unused code or imports remain.
- Confirm tests cover the changed behavior and nearby edge cases.
- Self-review the diff for naming consistency, stale docs/comments, and review noise.
