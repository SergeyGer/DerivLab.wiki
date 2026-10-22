# Architecture Decisions

The durable decision log is maintained in
[`docs/adr/`](https://github.com/SergeyGer/DerivLab/tree/main/docs/adr) in the
repository. This page is the navigable summary.

| ADR | Decision | Status |
|---|---|---|
| [0001](https://github.com/SergeyGer/DerivLab/blob/main/docs/adr/0001-local-first-deterministic-demo.md) | Local-first, deterministic demo | Accepted |
| [0002](https://github.com/SergeyGer/DerivLab/blob/main/docs/adr/0002-backtrader-synthetic-options.md) | Backtrader + synthetic option chain | Accepted |
| [0003](https://github.com/SergeyGer/DerivLab/blob/main/docs/adr/0003-optional-llm-local-fallback.md) | Optional LLM with deterministic fallback | Accepted |
| [0004](https://github.com/SergeyGer/DerivLab/blob/main/docs/adr/0004-documentation-architecture.md) | README story, Wiki manual, ADR log | Accepted |
| [0005](https://github.com/SergeyGer/DerivLab/blob/main/docs/adr/0005-delivery-and-quality-gates.md) | GHCR delivery and quality gates | Accepted |

---

## Why ADRs?

A README explains *what* the project is. An ADR explains *why* a significant
choice was made, what it costs, and which alternatives were rejected. That matters
when a future contributor asks:

- “Why synthetic options instead of real chains?”
- “Why local models by default?”
- “Why both GHCR and Streamlit?”
- “Why is the Wiki separate from the README?”

---

## Process

1. Copy the structure of an existing ADR.
2. Use the next four-digit number.
3. Include Status, Context, Decision, Consequences, and Alternatives.
4. Add it to `docs/adr/README.md`.
5. Link it from the relevant page.
6. Run `python scripts/validate_docs.py`.

ADRs are append-only. Supersede a decision with a new ADR instead of rewriting
history.

See [Documentation Infrastructure](Documentation-Infrastructure).
