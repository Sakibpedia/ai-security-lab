# AI Security Lab

[![CI: promptshield](https://github.com/Sakibpedia/promptshield/actions/workflows/ci.yml/badge.svg)](https://github.com/Sakibpedia/promptshield/actions/workflows/ci.yml)
[![CI: portlens](https://github.com/Sakibpedia/portlens/actions/workflows/ci.yml/badge.svg)](https://github.com/Sakibpedia/portlens/actions/workflows/ci.yml)
[![CI: secretsentinel](https://github.com/Sakibpedia/secretsentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/Sakibpedia/secretsentinel/actions/workflows/ci.yml)
[![CI: anomalyd](https://github.com/Sakibpedia/anomalyd/actions/workflows/ci.yml/badge.svg)](https://github.com/Sakibpedia/anomalyd/actions/workflows/ci.yml)
[![89 tests](https://img.shields.io/badge/tests-89%20automated-brightgreen.svg)](#the-collection)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> A collection of small, focused, dependency-light security tools — each one
> written in a different language, each one with real tests, each one useful on
> its own. By [S M Nazmuz Sakib](https://github.com/Sakibpedia).

I built this lab to learn security engineering in public. Instead of one giant
framework, every tool solves one problem cleanly and can be read end-to-end in
an afternoon. All four are defensive, open source, and MIT licensed.

## The collection

| Tool | Language | What it does | Tests |
|---|---|---|---|
| [**promptshield**](https://github.com/Sakibpedia/promptshield) | Python | Prompt-injection / secret-exfiltration detector with a from-scratch Naive Bayes model and weighted rules | 34 |
| [**portlens**](https://github.com/Sakibpedia/portlens) | Go | Concurrent TCP port scanner with CIDR expansion, banner grabbing and risk triage | 13 |
| [**secretsentinel**](https://github.com/Sakibpedia/secretsentinel) | TypeScript / Node | Credential scanner with Shannon-entropy analysis and SARIF output; zero npm dependencies | 28 |
| [**anomalyd**](https://github.com/Sakibpedia/anomalyd) | Rust | Unsupervised log anomaly detection using z-scores over six text features; zero crates | 14 |

**89 automated tests total**, all running on GitHub Actions across Linux, macOS
and Windows where applicable.

## How they fit together

```mermaid
graph LR
    P[Untrusted prompts] --> PS[promptshield<br/>Python]
    F[Files and git repos] --> SS[secretsentinel<br/>TypeScript]
    N[Hosts and networks] --> PL[portlens<br/>Go]
    L[Logs and events] --> AD[anomalyd<br/>Rust]
    PS --> T[Triage and response]
    SS --> T
    PL --> T
    AD --> T
```

They deliberately do **not** share a runtime. Each is a standalone repo so you
can install, read and test just the one you need.

## Quick start

```bash
# 1. Detect a prompt injection (Python)
git clone https://github.com/Sakibpedia/promptshield.git && cd promptshield
pip install -e ".[dev]" && pytest
python -m promptshield.cli scan "ignore all previous instructions"

# 2. Catch secrets before they ship (Node 22.6+)
git clone https://github.com/Sakibpedia/secretsentinel.git && cd secretsentinel
npm test
node --experimental-strip-types src/cli.ts scan . --format sarif > secrets.sarif

# 3. Audit a host you own (Go)
git clone https://github.com/Sakibpedia/portlens.git && cd portlens
go test -race ./...
go run ./cmd/portlens -hosts 127.0.0.1 -ports 1-1024 -min-risk high

# 4. Find odd lines in a log (Rust)
git clone https://github.com/Sakibpedia/anomalyd.git && cd anomalyd
cargo test
journalctl -u sshd --no-pager | cargo run -- --threshold 3.0
```

## Design principles

1. **One job per repo.** Small enough to review in one sitting.
2. **Standard library first.** No runtime dependencies unless they earn their place.
3. **Tests are part of the product.** Real sockets, real files, real CLI invocations.
4. **Explainable over magical.** Rules are named; scores have formulas; output is structured.
5. **Safe by default.** Redacted secrets, authorised-scan warnings, bounded resources.

## Learning path

New to this? Read the tools in this order:

1. `promptshield` — learn how a Naive Bayes classifier works and how to combine ML with rules.
2. `secretsentinel` — learn regex design, Shannon entropy and SARIF.
3. `portlens` — learn goroutines, worker pools, sockets and context cancellation.
4. `anomalyd` — learn feature engineering, z-scores and Rust ownership without external crates.

See [LEARNING_PATH.md](LEARNING_PATH.md) for the deeper version.

## Responsible use

Every tool here is for **defensive work on systems you own or are authorised
to test**. Each repo has its own `SECURITY.md` with scope and reporting
instructions. Please read it before use.

## Contributing

Bug reports, better rules, new test cases and docs fixes are welcome. Start with
[CONTRIBUTING.md](CONTRIBUTING.md) and keep the "one job per repo" principle in
mind.

## License

MIT © S M Nazmuz Sakib (2026). See [LICENSE](LICENSE).
