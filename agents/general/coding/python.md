# Python

**MUST:** follow PEP 8, PEP 257 and PEP 484, and for a framework its own guides.

## Basics

- A formatter and linter enforce PEP 8 (for example Ruff). Type hints on all public functions, checked by mypy or Pyright.
- A supported version of Python, an isolated environment, `pyproject.toml` and a lock file.
- `pathlib` for paths, `with` for resources, `dataclass` or a validation library for structured data, `Decimal` for money.
- Always give `encoding="utf-8"` when opening text files, and use time zone aware `datetime`.
- No changeable default arguments, no bare `except:`, no `import *`.
- `logging` instead of `print` outside command-line output.
- Docstrings for public parts. Absolute imports in three groups: standard library, foreign, own.
- Threads do not make calculations faster in the usual interpreter: `asyncio` for much waiting, processes for much calculating. No blocking calls inside `async` functions.

## Security

- `subprocess` with a list of arguments, never `shell=True` with foreign input. No `pickle` or unsafe YAML loading of foreign data.
- `secrets` for tokens, never `random`.

## Django

- `manage.py check --deploy` without warnings; `DEBUG = False` and exact `ALLOWED_HOSTS` in production; secure cookies.
- ORM instead of raw SQL; `select_related` and `prefetch_related` against queries in loops; no `|safe` or `mark_safe` with foreign text.
