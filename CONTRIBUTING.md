# Contributing to AI Security Lab

Thanks for taking an interest. The best contributions here are small and sharp.

## Where to start

- **A false positive or false negative** in a detector: open an issue with the
  exact input, expected verdict and actual verdict. Redact real secrets first.
- **A missing test case**: every repo has a test suite; adding a case is a great
  first contribution.
- **Docs and examples**: if something was hard to understand, fix the wording.

## Ground rules

1. Open an issue before a large change so we can agree on scope.
2. Keep each repo dependency-light — propose a new crate/package only with a clear reason.
3. Add tests for behaviour changes. CI must be green.
4. Never commit real credentials, real log data with PII, or scan results from
   systems you do not own.
5. Security fixes: report privately via the repo's `SECURITY.md` before opening
   a public issue.

## Pull request checklist

- [ ] Tests added or updated, and passing locally
- [ ] `README.md` updated if behaviour or flags changed
- [ ] No new runtime dependency without justification
- [ ] Commit messages describe *why*, not just *what*

## Style

- Python: `pytest`, type hints, standard library where practical
- Go: `gofmt`, `go vet`, `go test -race ./...`
- TypeScript: erasable type syntax, explicit `.ts` import extensions, `node:test`
- Rust: `cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`

## Code of conduct

Be respectful, assume good faith, and keep discussions technical. See
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
