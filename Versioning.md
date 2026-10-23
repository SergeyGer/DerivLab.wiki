# Versioning & Releases

DerivLab follows **Semantic Versioning 2.0.0**:

```text
MAJOR.MINOR.PATCH
```

- **MAJOR** — incompatible behavior or contract change.
- **MINOR** — new screen, strategy, model role, or backwards-compatible feature.
- **PATCH** — bug fixes, docs, performance, and visual polish.

Current release: **1.2.0**.

---

## Release artifacts

| Artifact | Convention |
|---|---|
| Git tag | `vX.Y.Z` |
| GitHub Release | Theme + highlights + verification |
| GHCR | `ghcr.io/sergeyger/derivlab:latest` and `:X.Y.Z` |
| CHANGELOG | `## [X.Y.Z]` section |
| Wiki | Release Notes updated |
| CI/CodeQL/Docs | Green on the release commit |

The image workflow also publishes `sha-<short>`.

---

## Checklist

1. Update `APP_VERSION`, Dockerfile, Compose image tag.
2. Update `CHANGELOG.md`.
3. Update Wiki Release Notes and setup docs.
4. Run:
   ```bash
   ruff check .
   pytest -q --cov=derivlab --cov-fail-under=80
   coverage json -o coverage.json
   python scripts/update_coverage_badge.py --check
   python scripts/validate_docs.py
   ```
5. Open a pull request; all required checks must pass.
6. Merge, tag, create the GitHub Release.
7. Run **Publish image** with the version input, or push the tag.
8. Verify the one-command Docker run.

Full policy:
[`docs/VERSIONING.md`](https://github.com/SergeyGer/DerivLab/blob/main/docs/VERSIONING.md).

See [Release Notes](Release-Notes) and
[Documentation Infrastructure](Documentation-Infrastructure).

See [Compatibility & Versions](Compatibility-and-Versions) for the support matrix and version selector.
