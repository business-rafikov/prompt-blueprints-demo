# Python

- **Django:** `manage.py check --deploy` without warnings; `DEBUG = False` and `ALLOWED_HOSTS` in production; secure cookies; ORM instead of raw SQL; no `|safe` or `mark_safe` with foreign text.
- Docstrings follow PEP 257. Absolute imports in three groups: standard library, foreign, own.
- `secrets` for tokens, never `random`.
- PEP 8, enforced by a formatter and linter (for example Ruff). Type hints on all public functions, checked by mypy or Pyright.
- A supported version of Python, an isolated environment, `pyproject.toml` and a lock file.
- `pathlib` for paths, `with` for resources, `dataclass` or a validation library for structured data, `Decimal` for money.
- Always give `encoding="utf-8"` when opening text files, and use time zone aware `datetime`.
- No changeable default arguments, no bare `except:`, no `import *`.
- `subprocess` with a list of arguments, never `shell=True` with foreign input. No `pickle` or unsafe YAML loading of foreign data.
- `logging` instead of `print` outside command-line output.
