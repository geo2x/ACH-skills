---
name: python-project
description: >-
  Set up and maintain a Python project like a professional: virtual environments,
  pyproject.toml packaging, type hints, testing with pytest, linting/formatting
  with ruff, and a clean project layout. Use when starting a Python project,
  adding tests, fixing packaging, or cleaning up an existing codebase. Matches the
  AutoHound reference project's conventions.
---

# Python project setup and maintenance

How to structure, test, and ship a Python project so it is reproducible and does
not rot. AutoHound is the reference: `src`-style package, `pyproject.toml`, pytest
with coverage, ruff. Keep that bar.

## Environment (never install into system Python)

```bash
python -m venv .venv && . .venv/bin/activate     # standard, always works
pip install -e '.[dev]'                          # editable install + dev extras
# or uv (faster, modern): uv venv && uv pip install -e '.[dev]'
```
Add `.venv/` to `.gitignore`. On Arch, use `pipx` for standalone CLI tools so they
do not touch the project or system environment.

## Layout

```
myproject/
  pyproject.toml          # single source of config (build, deps, tools)
  src/myproject/          # package code (src-layout avoids import shadowing)
    __init__.py
    __main__.py           # `python -m myproject`
  tests/                  # pytest, mirrors package structure
  README.md
  .gitignore
```

## pyproject.toml

```toml
[project]
name = "myproject"
version = "1.1.0"
requires-python = ">=3.11"
dependencies = ["anthropic>=2.0.0"]

[project.optional-dependencies]
dev = ["pytest", "pytest-cov", "ruff", "mypy"]

[project.scripts]
myproject = "myproject.cli:main"       # console entry point

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
line-length = 100
[tool.pytest.ini_options]
addopts = "--cov=myproject --cov-report=term-missing"
```

## Type hints

Annotate function signatures. Modern syntax: `list[str]`, `dict[str, int]`,
`str | None` (not `Optional`), `from __future__ import annotations` if targeting
older runtimes. Run `mypy src/` to catch type errors before they ship. Types are
documentation that the computer checks.

## Testing with pytest

```python
# tests/test_ingestor.py
import pytest
from myproject.ingestor import parse

def test_rejects_empty():
    with pytest.raises(ValueError):
        parse("")

@pytest.mark.parametrize("bad", ["{", "null", "[]"])
def test_malformed(bad):
    with pytest.raises(ValueError):
        parse(bad)
```
Run `pytest -q`. Aim coverage at the risky code (parsers, edge handling), not a
vanity 100%. Test the failure paths: malformed input, empty input, huge input,
wrong types. `pytest --cov-report=term-missing` shows which lines are untested.

## Lint and format

`ruff check .` (lint) and `ruff format .` (format) replace flake8/black/isort with
one fast tool. Run both before committing. Fix warnings rather than suppressing
them; a `# noqa` should be rare and explained.

## Good habits

Pin or constrain dependencies. Keep functions small and single-purpose. Centralize
magic numbers in a `constants.py` (AutoHound does this). Separate pure logic from
I/O so logic is testable without mocks. Handle errors explicitly; do not
`except: pass`. Write a docstring that says what a function does and what it raises.

## Audit an existing project

Run the tests, read the coverage gaps, run `ruff check`, check `pyproject.toml` for
unpinned or dead dependencies, and look for the untrusted-input entry points
(see `secure-coding`) that lack validation. Fix the highest-risk gap first.
