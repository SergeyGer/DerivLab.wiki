# DerivLab

> **The institutional trading floor you can hold in your hand.**
> Learn options and futures by making decisions — not by memorising formulas.

DerivLab is a local-first, cinematic strategy simulator. It combines real market
history, synthetic option chains, a live decision game, and three autonomous AI
desks that trade against you and explain what they saw.

[**Try the offline demo**](https://derivlab-pavyratzrx7won9iv4zmcg.streamlit.app/) ·
[Watch the 80-second demo](https://github.com/SergeyGer/DerivLab/blob/main/docs/demo/derivlab-ai-arena.mp4) ·
[README](https://github.com/SergeyGer/DerivLab) ·
[Getting Started](Getting-Started)

<p align="center">
  <img src="https://raw.githubusercontent.com/SergeyGer/DerivLab/main/docs/demo/poster.png" alt="DerivLab AI Arena leaderboard, AlphaVanguard verdict, and model stack" width="100%">
</p>

---

## What is inside

| Layer | What it does |
|---|---|
| **Strategy Deck** | Five field-guide playbooks: basis, covered call, cash-secured put, long straddle, iron condor. |
| **Backtest Lab** | Payoff, equity, drawdown, cycles, Greeks, and institutional KPIs on historical data. |
| **AI Arena** | Three autonomous rival desks, a four-desk leaderboard, a three-section critic report, and a cyberpunk NewsWire. |
| **Hold the Position** | A live, one-day-per-second risk game with alerts, roll/hold/liquidate decisions, and a debrief. |
| **Data Vault** | Fourteen instruments, local cache, bundled seed, provenance, and refresh controls. |
| **Field Guide** | The language of derivatives, without the fog. |

---

## Choose your path

| I want to… | Time | Outcome | Start |
|---|---:|---|---|
| **See it working** | **2 min** | A live AI Arena, one cycle, a verdict and a news wire | [Live demo](https://derivlab-pavyratzrx7won9iv4zmcg.streamlit.app/) · [Feature Tour](Feature-Tour) |
| **Learn the strategies** | **20 min** | Covered calls, straddles, condors, basis — and the risk behind each | [Strategy Library](Strategies) · [Feature Tour](Feature-Tour) · [Game Mode](Game-Mode) |
| **Run or deploy it** | **30 min** | Local terminal, GHCR one-liner, or hosted widget | [Getting Started](Getting-Started) · [Deployment](Deployment) · [Compatibility](Compatibility-and-Versions) |

> **New here?** Start with the 2-minute path. It needs no key, no account, and no market-data subscription.

## Reference map

| If you want to… | Go to… |
|---|---|
| Understand the simulation engine | [Architecture](Architecture) · [Backtest Engine](Backtest-Engine) |
| Understand the AI desks and the async bridge | [AI Agents](AI-Agents) |
| Pick a model for the critic and the wire | [AI Model Guide](AI-Model-Guide) |
| Understand how LLM quality and safety are enforced | [LLM Quality & Safety](LLM-Quality-and-Safety) |
| Deploy it for a team | [Deployment](Deployment) |
| Run the tests and inspect CI | [Testing & CI](Testing-and-CI) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Check versions and compatibility | [Compatibility & Versions](Compatibility-and-Versions) |
| Understand the documentation system | [Documentation & ADRs](Documentation-Infrastructure) |
| Plan a release | [Versioning](Versioning) |
| See what is planned | [Roadmap #17](https://github.com/SergeyGer/DerivLab/issues/17) |

## Repository health

- [CI workflow](https://github.com/SergeyGer/DerivLab/actions/workflows/ci.yml) — lint, 248 tests, Docker build, and container health.
- [CodeQL workflow](https://github.com/SergeyGer/DerivLab/actions/workflows/codeql.yml) — Python code scanning on push, pull request, and a weekly schedule.
- [Code scanning results](https://github.com/SergeyGer/DerivLab/security) — CodeQL alerts (currently zero).
- [Docs workflow](https://github.com/SergeyGer/DerivLab/actions/workflows/docs.yml) — link checking, ADR validation, versioning, and presentation assets.
- **Coverage:** 85% with an 80% CI gate; the generated badge lives in `docs/badges/coverage.svg`.
- **One command:** `docker run --rm -p 8501:8501 ghcr.io/sergeyger/derivlab:latest` ([GHCR package](https://github.com/SergeyGer/DerivLab/pkgs/container/derivlab)).
- `main` is protected by the **Protect Main** repository ruleset with required checks, required PRs, strict branch freshness, and no bypass actors:
  - `Python 3.11 · lint + tests`
  - `Docker image and health`
  - `Analyze Python`
  - `Docs · links + ADR`

---

## What it is not

DerivLab is an **educational simulator**, not a broker or an execution system.
Option chains are synthesized with Black-Scholes, the basis trade uses an
idealized convergence hedge, and the AI commentary can be wrong. Nothing in
this repository is investment advice.

---

**Explore the documentation using the sidebar →**
