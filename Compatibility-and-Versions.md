# Compatibility & Versions

**Last verified:** 2026-10-23
**Current release:** 1.2.0

The authoritative machine-readable support matrix lives in
[`docs/COMPATIBILITY.md`](https://github.com/SergeyGer/DerivLab/blob/main/docs/COMPATIBILITY.md).
This page is the human-friendly version selector.

---

## Version selector

| Version | Status | Documentation |
|---|---|---|
| `main` | Development | This Wiki + [README](https://github.com/SergeyGer/DerivLab) |
| **1.2.0** | **Current** | [Snapshot](https://github.com/SergeyGer/DerivLab/blob/main/docs/versions/v1.2.0.md) · [Release](https://github.com/SergeyGer/DerivLab/releases/tag/v1.2.0) |
| 1.1.0 | Superseded (security) | [Snapshot](https://github.com/SergeyGer/DerivLab/blob/main/docs/versions/v1.1.0.md) · [Release](https://github.com/SergeyGer/DerivLab/releases/tag/v1.1.0) |
| 1.0.1 | Legacy | [Snapshot](https://github.com/SergeyGer/DerivLab/blob/main/docs/versions/v1.0.1.md) |

---

## Support matrix

| Release | Python | Streamlit | PyArrow | NumPy / SciPy | Plotly | GHCR |
|---|---|---:|---:|---:|---:|---|
| **1.2.0** | 3.10–3.13¹ | 1.54.0 | 23.0.1 | 2.2.6 / 1.15.3 | 5.24.1 | `latest`, `1.2.0` |
| 1.1.0 | 3.10–3.12 | 1.40.2 | 16.1.0 | 1.26.4 / 1.13.1 | 5.24.1 | `1.1.0` |
| 1.0.1 | 3.10–3.12 | 1.40.2 | 16.1.0 | 1.26.4 / 1.13.1 | 5.24.1 | not published |

¹ Docker, CI, and the Dev Container use Python 3.11 as the recommended
production baseline. Streamlit Cloud is compatible with Python 3.10–3.13.

---

## Verified environments

- Docker / Compose — `derivlab:1.2.0`, healthy.
- GHCR — multi-arch `linux/amd64` and `linux/arm64`.
- Streamlit Community Cloud — [live demo](https://derivlab-pavyratzrx7won9iv4zmcg.streamlit.app/).
- Local Python 3.12 — 248 tests.
- CI Python 3.11 — lint, 248 tests, Docker health, Docs.
- CodeQL — 0 open alerts.
- Dependabot — 0 open alerts.

---

## AI model compatibility

| Role | Verified model | Fallback |
|---|---|---|
| AlphaVanguard critic | OpenAI `gpt-4.1` | `derivlab-local-critic-v1` |
| NewsWire | OpenAI `gpt-4.1-mini` | `derivlab-local-newswire-v1` |
| Agent decisions | deterministic local policy | same, no network |

`gpt-5` / `gpt-5-mini` require organization verification on the tested account.

---

## Documentation policy

- The README and Wiki document **`main`**.
- Release snapshots are immutable and live in `docs/versions/`.
- The Docs workflow checks links, anchors, images, Python snippets, ADR structure,
  version snapshots, ownership, and presentation assets.
- The Wiki footer records the last verification date.

[LLM quality & safety](LLM-Quality-and-Safety) ·
[Versioning policy](Versioning) ·
[Documentation infrastructure](Documentation-Infrastructure) ·
[Docs feedback](https://github.com/SergeyGer/DerivLab/issues/new?template=docs-feedback.yml)
