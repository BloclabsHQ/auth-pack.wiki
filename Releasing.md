# Releasing

## Version Tracking

Version is maintained in two places (keep in sync):

| File | Field |
|------|-------|
| `pyproject.toml` | `version = "X.Y.Z"` |
| `blockauth/__init__.py` | `__version__ = "X.Y.Z"` |

## Release Process

```bash
# 1. Bump version in both files
# 2. Commit
git add pyproject.toml blockauth/__init__.py
git commit -m "chore: bump version to 0.4.0"

# 3. Tag and push
git tag v0.4.0
git push origin dev
git push origin v0.4.0
```

## What Happens on Tag Push

The `publish.yml` GitHub Actions workflow:

1. Validates tag version matches `pyproject.toml` (fails if mismatch)
2. Runs `uv build` (produces sdist + wheel)
3. Creates a GitHub Release with artifacts attached
4. Auto-generates release notes from commits

## Consumer Installation

After release, consumers update their dependency:

```bash
# uv (recommended)
uv add "blockauth @ https://github.com/BloclabsHQ/auth-pack/releases/download/v0.4.0/blockauth-0.4.0-py3-none-any.whl"

# pip
pip install https://github.com/BloclabsHQ/auth-pack/releases/download/v0.4.0/blockauth-0.4.0-py3-none-any.whl
```

## Versioning Policy

We use [Semantic Versioning](https://semver.org/):

- **MAJOR** (1.0.0): Breaking changes to public API
- **MINOR** (0.3.0): New features, backward-compatible
- **PATCH** (0.2.1): Bug fixes, backward-compatible

Breaking changes include:
- Renamed classes or functions in public API
- Changed method signatures
- Removed settings keys
- Changed trigger context fields
