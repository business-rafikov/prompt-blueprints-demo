# Python libraries

The rules for all of them: `coding/general-rules`, *Frameworks and libraries*. An entry is not a permission: each new library needs approval.

| Name | Used for | Standard to keep |
|---|---|---|
| Pydantic | Validation, settings | Documentation of the current major version; no methods of version 1 |
| SQLAlchemy, Alembic | Database, migrations | Style of version 2 (`select()`, `Mapped[]`), not the old `Query` |
| Celery | Work in the background | Tasks can be repeated, have time limits, receive identifiers instead of objects |
| NumPy, pandas, Polars | Calculations, tables | Operations on whole columns instead of loops; NumPy docstrings |
| PyTorch, scikit-learn | Machine learning | Official guides; scikit-learn: `Pipeline`, so that test data does not influence training |
| HTTPX, Requests | HTTP | Always a time limit; one client that is reused |
| pytest | Tests | Fixtures instead of `setUp` classes; [good practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html) |
