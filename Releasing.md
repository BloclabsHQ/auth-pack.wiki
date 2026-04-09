# Releasing

## Merge Strategy

auth-pack uses a **PR-per-release** workflow:

```
feature branch → PR to dev → accumulate → PR dev→main → tag → release
```

### Step by step

1. **Feature work** happens on branches off `dev` (e.g., `feat/62-view-tests`)
2. **PRs merge to `dev`** — CI runs on each PR
3. **When ready to release:** create a PR `dev → main` with release notes
4. **After merge to main:** tag and push

```bash
# Bump version in both files (keep in sync)
# pyproject.toml → version = "X.Y.Z"
# blockauth/__init__.py → __version__ = "X.Y.Z"

git checkout main && git pull
git tag vX.Y.Z
git push origin vX.Y.Z
```

5. **Tag push triggers `publish.yml`** → validates version match → builds sdist + wheel → creates GitHub Release
6. **Docs auto-deploy** on push to main when `docs/` or `mkdocs.yml` change

## Version Files

Keep these two in sync:

| File | Field |
|------|-------|
| `pyproject.toml` | `version = "X.Y.Z"` |
| `blockauth/__init__.py` | `__version__ = "X.Y.Z"` |

The publish workflow validates they match the tag.

## Versioning

Follow [SemVer](https://semver.org/):

- **PATCH** (0.4.1): Bug fixes, doc updates
- **MINOR** (0.5.0): New features, backward-compatible
- **MAJOR** (1.0.0): Breaking changes

## Install from Release

```bash
pip install git+https://github.com/BloclabsHQ/auth-pack.git@v0.4.0
```

Or from wheel:

```bash
pip install https://github.com/BloclabsHQ/auth-pack/releases/download/v0.4.0/blockauth-0.4.0-py3-none-any.whl
```
