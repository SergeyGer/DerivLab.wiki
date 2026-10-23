# Release Notes

## 1.2.0 — Security update

[GitHub release v1.2.0](https://github.com/SergeyGer/DerivLab/releases/tag/v1.2.0)

- **Streamlit 1.54.0** fixes the cache-hash collision and Windows SSRF/NTLM advisories.
- **PyArrow 23.0.1** fixes the IPC use-after-free advisory.
- **pytest 9.0.3** fixes the tmpdir handling advisory.
- All seven Dependabot alerts resolved.
- Docker, CI, Dev Container, Makefile, and docs use Python 3.11 as the production baseline.
- The application remains compatible with Python 3.10–3.13 for hosted deployments.
- Streamlit Cloud dependency installation fixed by using NumPy 2.2.6 / SciPy 1.15.3 wheels across Python 3.10–3.13.
- Version bumped to 1.2.0; Compose and GHCR publish defaults updated.

## 1.1.0 — AI Arena

- Added the **AI Arena** with AlphaVanguard AI, VoltHawk AI, and BasisDyne AI.
- Added pre-simulation market context and deterministic policies with no look-ahead.
- Added the strict three-section AlphaVanguard report and cyberpunk NewsWire.
- Added optional OpenAI-compatible and Anthropic support, per-role models,
  validation, automatic local fallbacks, and visible model names.
- Added `AIAgentBridge` with `STRIKE_BREACH` / `ASSIGNMENT` events and asyncio
  dispatch.
- Added arena scoring, trigger extraction, model stack, and the four-desk UI.
- Added CodeQL and CI status checks; `main` is protected.
- Added a 25-second demo film, GIF, and poster.
- Moved technical documentation into this Wiki; the README is now the story.
- Added GHCR one-command delivery, a Streamlit one-click deploy badge, generated
  coverage badge (85%), social preview asset, Docs link/ADR workflow, ADRs, and a
  versioning policy.

### Verified model configuration

- OpenAI `gpt-4.1` (critic) and `gpt-4.1-mini` (news) — HTTP 200.
- GPT-5 family requires organization verification on the test account.

## 1.0.1 — Frontend stability

- Fixed the `removeChild` React error in **Hold the Position**.
- Fixed Plotly identities, constant fragment timing, and browser translation
  opt-out.

## 1.0.0 — Initial release

- Five strategies, 14 instruments, synthetic option chains.
- Backtrader event loop, portfolio ledger, KPIs, and trade ledger.
- Hold the Position game, Data Vault, Field Guide, Docker, and Dev Containers.

---

- [GitHub release v1.2.0](https://github.com/SergeyGer/DerivLab/releases/tag/v1.2.0)
- [GitHub release v1.1.0](https://github.com/SergeyGer/DerivLab/releases/tag/v1.1.0)
- [Full changelog](https://github.com/SergeyGer/DerivLab/blob/main/CHANGELOG.md)
- [Pull Request #1](https://github.com/SergeyGer/DerivLab/pull/1)
