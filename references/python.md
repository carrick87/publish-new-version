# Python version bump

## Canonical sources (check in order)

1. `pyproject.toml` → `[project].version` (PEP 621)
2. `setup.cfg` → `[metadata].version`
3. `setup.py` → `version=` argument (legacy)
4. `__version__` in the package's `__init__.py` — only if that is the project's documented source of truth

Do **not** bump multiple independent version strings unless the repo already keeps them in sync (e.g. `bump2version` / `hatch` config).

## Tooling-aware projects

| Tool | Location |
|------|----------|
| Poetry | `pyproject.toml` `[tool.poetry].version` |
| Hatch | `pyproject.toml` `[project].version` |
| setuptools-scm | version derived from git tags — remind user to tag instead of editing files |

## Find current version

```bash
python -c "import tomllib; print(tomllib.load(open('pyproject.toml','rb'))['project']['version'])"
# or grep/read setup.cfg
```

## Sanity check

```bash
pytest
# or
python -m pytest
# or project-specific: make test, tox, etc.
```

## Changelog

Update `CHANGELOG.md` or README version section following existing repo convention.
