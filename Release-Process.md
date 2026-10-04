How a version gets from `main` to [PyPI](https://pypi.org/project/corollary/). This is for maintainers; contributors only need [CONTRIBUTING.md](https://github.com/gabe-santana/corollary/blob/main/CONTRIBUTING.md).

## Versioning

Corollary follows [Semantic Versioning](https://semver.org/). Until 1.0, minor versions may contain breaking changes. Alphas are numbered `0.1.0a1`, `0.1.0a2`, ... and published as **pre-releases**, so `pip install corollary` needs `--pre` while only alphas exist. A version number can never be reused on PyPI, even after deleting a release.

## Releasing

1. **Make sure `main` is green.** CI (lint, type check, tests on Python 3.10 to 3.14 and three operating systems) and the Docs build must pass.
2. **Bump the version** in `src/corollary/_version.py`.
3. **Date the changelog.** In `CHANGELOG.md`, move the entries under **Unreleased** into a new `## [X.Y.Z] - YYYY-MM-DD` section, and update the comparison links at the bottom. Credit outside contributors by GitHub handle and PR number.
4. **Commit** as `Release X.Y.Z` on `main`, push, and fast-forward `develop`.
5. **Optional dry run.** Actions → Release → Run workflow publishes to [TestPyPI](https://test.pypi.org/p/corollary).
6. **Publish a GitHub release** at [releases/new](https://github.com/gabe-santana/corollary/releases/new): tag `vX.Y.Z` (created on publish, target `main`), title `vX.Y.Z`, notes taken from the changelog section. Check **Set as a pre-release** for alphas, betas and release candidates.
7. **Watch the [Release workflow](https://github.com/gabe-santana/corollary/actions/workflows/release.yml).** It runs the tests, checks that the tag matches `_version.py`, builds and checks the distribution, publishes it to PyPI, and attaches the wheel and source archive to the GitHub release.
8. **Check** that the version appears on PyPI and installs: `pip install --pre corollary==X.Y.Z`.

## How publishing is authorized

There is no PyPI token in the repository. The workflow uses [trusted publishing](https://docs.pypi.org/trusted-publishers/): PyPI accepts uploads only from this repository's `release.yml` workflow, running in the `pypi` environment. The publisher is configured on PyPI with:

| Field | Value |
|---|---|
| Owner | `gabe-santana` |
| Repository | `corollary` |
| Workflow | `release.yml` |
| Environment | `pypi` (`testpypi` for the dry run) |

If the repository is ever renamed or moved, update the publisher on PyPI to match, or publishing fails.

## When something goes wrong

- **The tag doesn't match the version.** The build job fails before anything is published. Delete the release and its tag, fix `_version.py` or the tag, and publish again.
- **The tests fail.** Nothing is published. Fix `main`, then delete and recreate the release.
- **Publishing to PyPI fails.** Check the trusted publisher settings above. Re-run the failed job once fixed.
- **A broken version reached PyPI.** It can't be replaced. [Yank it](https://pypi.org/help/#yanked) on PyPI and release a new version with the fix.

## The documentation site

The [documentation](https://gabe-santana.github.io/corollary/) is built by the Docs workflow on every push to `main` that touches `docs/`, `src/` or `mkdocs.yml`, and deployed to GitHub Pages (Settings → Pages → Source: GitHub Actions). It is independent of releases: the site always shows `main`.
