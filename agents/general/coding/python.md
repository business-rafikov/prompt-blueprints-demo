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

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Django | Web applications | [Coding style](https://docs.djangoproject.com/en/stable/internals/contributing/writing-code/coding-style/), [deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/). Section below |
| Django REST Framework | APIs with Django | [Documentation](https://www.django-rest-framework.org/): serializers for all input, permission classes as a default for everything |
| FastAPI | APIs | [Documentation](https://fastapi.tiangolo.com/), *Bigger Applications*. Section below |
| Flask | Small applications | [Documentation](https://flask.palletsprojects.com/): application factory, blueprints, *Security Considerations* |
| Pydantic | Validation, settings | Documentation of the current major version; no methods of version 1 |
| SQLAlchemy, Alembic | Database, migrations | Style of version 2 (`select()`, `Mapped[]`), not the old `Query` |
| Celery | Work in the background | Tasks can be repeated, have time limits, receive identifiers instead of objects |
| NumPy, pandas, Polars | Calculations, tables | Operations on whole columns instead of loops; NumPy docstrings |
| PyTorch, scikit-learn | Machine learning | Official guides; scikit-learn: `Pipeline`, so that test data does not influence training |
| HTTPX, Requests | HTTP | Always a time limit; one client that is reused |
| pytest | Tests | Fixtures instead of `setUp` classes; [good practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html) |

## Django

- `manage.py check --deploy` without warnings; `DEBUG = False` and exact `ALLOWED_HOSTS` in production; secure cookies.
- ORM instead of raw SQL; `select_related` and `prefetch_related` against queries in loops; no `|safe` or `mark_safe` with foreign text.
- Structure in applications by subject; business rules in models or services, not in views; every change of a model with its migration; own user model from the beginning.

## FastAPI

- `APIRouter` per subject, Pydantic models for input **and** output (`response_model` or return type), so that no internal fields get out.
- Dependencies with `Annotated[…, Depends(…)]` for login, rights and database sessions. Start and end with `lifespan`, not `on_event`.
- `async def` only if everything inside waits without blocking; otherwise `def`.
