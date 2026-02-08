# CLAUDE.md

## Build & Test Commands

This is a Go project. The main binary is `super` (built from `./cmd/super`).

```bash
# Build
make build                # builds all commands into ./dist
go build ./cmd/super      # build just the super binary
make install              # go install the super binary

# Test (common)
go test ./...             # run all tests
go test -short ./...      # run unit tests only (skip slow tests)
go test ./path/to/pkg     # run tests for a specific package

# Test (via Makefile)
make test-unit            # go test -short ./...
make test-system          # build + run system-level ztests
make test-heavy           # build + run heavy/mdtest tests
make test-ci              # fmt + tidy + vet + generate + unit + system + heavy (full CI)

# Run a single ztest
make TEST=TestSPQ/ztests/suite/cut/cut test-run

# Lint & format
make vet                  # go vet ./...
make fmt                  # gofmt -s -w . (and check for diffs)
make tidy                 # go mod tidy (and check for diffs)

# Code generation
make generate             # go generate ./...
make test-generate        # generate + check for diffs

# Parser
make peg                  # regenerate compiler/parser/parser.go from .peg grammar
```

## Coding Guidelines

When writing code in this project, follow these practices:

1. **Structure code so the happy path reads straight down.** When handling success and error, indent the error/failure branch. The mainline logic should not be nested inside conditionals.

2. **Use type switches over type assertion chains.** When checking multiple possible types, a `switch typ.(type)` is clearer than a sequence of `if _, ok := typ.(X)` blocks.

3. **Match existing names.** Before naming a variable, type, or function, check sibling packages and similar code for established conventions. If the vector package calls it `scalarAggregate`, the sequential package should too. If similar functions use `vecs`, don't use `args`. If a parameter follows an `x/xType` pattern, don't switch to `inType`.

4. **Prefix error messages with the function or operator name.** Write `"map: expected array or set value"`, not `"expected array or set value"`. Users need to trace errors back to their source.

5. **Don't rely on implementation details that could change.** If your code only works because a certain type is never wrapped in a Dict today, it will break tomorrow. Write code that is correct by construction. If you must rely on an invariant, document it with a comment explaining why it's safe.

6. **Be careful with slice reuse.** If you pass a slice to a function that may retain a reference to its backing array, do not reuse that slice. If reuse is safe because the result doesn't escape a scope, add a comment explaining why.

7. **Test both runtimes.** Before submitting vector runtime changes, verify that the vector and sequential runtimes produce identical output for the same input. Run the command both ways and compare.

8. **Don't remove test cases without understanding what they uniquely cover.** Before deleting a test line, check whether it's the only case exercising a particular type, edge case, or code path. If it is, keep it or replace it with equivalent coverage.

9. **Add tests to existing files.** If there's already a test file covering the same function or feature, add your new cases there rather than creating a new file.

10. **Keep PRs focused.** Don't move, rename, or reorganize files that aren't related to the PR's stated purpose. If you notice unrelated cleanup opportunities, put them in a separate PR.

11. **Extract helpers when a pattern repeats three or more times.** If you find yourself writing the same multi-line sequence repeatedly (e.g., report error + return sentinel values), factor it into a function.

12. **Remove dead code.** If a refactor makes a function, field, or import unused, delete it in the same PR. Don't leave it for someone else to clean up.

13. **Update docs when you change signatures.** If you modify a function's parameters or behavior, update the corresponding documentation (markdown docs, comments, usage strings) in the same PR.

14. **Proofread your comments.** Check for typos ("it's" vs "its"), grammatical errors ("an user" vs "a user"), trailing double periods, and stale references to variables no longer in scope.

15. **Avoid package-level mutable state.** Don't store context-derived values in package-level variables. Keep state scoped to the struct or function that owns it. If you need a sentinel value, make it a constant or construct it at the point of use.

16. **When a comment says "copy," actually copy.** If you write a comment like "copy X so that mutating one doesn't affect the other," make sure the code beneath it actually performs the copy.

17. **Add `vector: true` to vector tests.** Even if a vector test is currently skipped, include the `vector: true` flag so the test infrastructure knows what it is.

18. **Self-review before submitting.** Read your own diff as if you were the reviewer. Check for unused code, inconsistent names, missing test cases, and stale docs.

## Code Review Guidelines

When reviewing PRs (e.g., via `/review-pr`), follow these practices:

1. **Label your nits.** If a comment is cosmetic or stylistic rather than a correctness issue, prefix it with "Nit:" so the author knows the severity and can prioritize accordingly.

2. **Don't just describe the problem -- provide the fix.** Use GitHub's suggestion blocks or inline diffs to show exactly what the code should look like. This removes ambiguity and makes it easy for the author to accept.

3. **Prove bugs with evidence.** When you find a correctness issue, demonstrate it with actual command-line output showing the wrong behavior. Don't just say "I think this is wrong" -- show the inputs, the current output, and what the output should be.

4. **Guard test coverage.** Before approving a removal or change to a test file, check whether the deleted case was the only one covering a particular scenario. Push back if it was. When adding a bug fix, ask for a test that covers it.

5. **Keep tests organized.** Prefer adding test cases to existing files over creating new ones. If a test belongs with a family of related tests, say so.

6. **Watch for unsafe assumptions about internal invariants.** If code relies on an implementation detail that could change (e.g., "this type is never wrapped in a Dict"), flag it. Code should be correct by construction, not by coincidence.

7. **Enforce naming consistency.** When a variable, type, or function has an established name in a sibling package or similar context, the new code should match it. Call out divergences.

8. **Keep the happy path at the top level.** When a condition handles success and error, structure the code so the error/failure case is indented and the success path reads straight down.

9. **Look for repeated patterns that want a helper.** If you see the same multi-line sequence appearing three or more times, suggest extracting it -- but only when the abstraction is obvious and stable, not speculative.

10. **Keep docs in sync with code.** When a function signature changes, check whether the documentation (comments, markdown docs, usage strings) still matches. Flag it if not.

11. **Prefix error messages with their origin.** Error messages from a named function or operator should include that name so users can trace the source (e.g., `"map: expected array or set value"` not `"expected array or set value"`).

12. **Scope your approval.** If you're approving a PR but have outstanding nits, say so explicitly, so the author knows the approval is real and the remaining items are optional cleanups.

13. **Match PR scope to PR title.** If a PR moves, renames, or changes files that aren't related to its stated purpose, push back. A PR titled "Enable X tests" shouldn't also reorganize unrelated test files.

14. **Question package-level and global state.** If new code stores context-derived values in package-level variables or singletons, flag it as dubious and suggest a scoped alternative.
