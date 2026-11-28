# Learning path

A suggested route through the four repos if your goal is to learn the craft,
not just use the tools.

## Stage 1 — Classification with no magic (promptshield, Python)

Read `promptshield/model.py`. You will see Laplace smoothing, log probabilities
and JSON persistence implemented in about 100 lines with no libraries. Then read
`patterns.py` and `detector.py` to see how a learned score and hand-written
signals are combined.

**Exercise:** add your own training examples to `corpus.py` and measure how the
verdict changes on the same input.

## Stage 2 — Scanner engineering (secretsentinel, TypeScript)

Read `entropy.ts` (Shannon entropy in ten lines), then `rules.ts`, then
`scanner.ts`. Notice how the scanner never stores a raw secret — only a masked
form — and how every rule has a stable ID for SARIF.

**Exercise:** write a new rule for a token format you use, with a test in
`test/scanner.test.ts`.

## Stage 3 — Concurrency and sockets (portlens, Go)

Read `internal/scan/scan.go`. The worker pool is the interesting part: a channel
of jobs, a `sync.WaitGroup`, results written by index, then a sort. Nothing
spawns unbounded goroutines, and `context.Context` reaches every dial.

**Exercise:** add a test that binds a local listener and checks the banner is
cleaned correctly.

## Stage 4 — Numerical modelling in Rust (anomalyd)

Read `features.rs`, then `model.rs`. There are no crates: arrays, `f64`, a
variance floor, and a mean absolute z-score. This is a good place to learn how
Rust handles ownership without fighting a framework.

**Exercise:** add a seventh feature and update `Features::as_slice()`,
`names()` and the model's array sizes together.

## What you should take away

- A "model" can be a few dozen lines; the engineering around it is the work.
- Structured output (JSON, SARIF, CSV) is what makes a tool composable.
- Tests that use real sockets and real files catch what mocks hide.
- Safety properties (redaction, timeouts, bounds) belong in the design, not in a
  later patch.
