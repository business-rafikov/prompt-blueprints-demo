# Django

The rules in `coding/python` apply too. **MUST:** follow the [coding style](https://docs.djangoproject.com/en/stable/internals/contributing/writing-code/coding-style/) and the [deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/).

- `manage.py check --deploy` without warnings; `DEBUG = False` and exact `ALLOWED_HOSTS` in production; secure cookies.
- ORM instead of raw SQL; `select_related` and `prefetch_related` against queries in loops; no `|safe` or `mark_safe` with foreign text.
- Structure in applications by subject; business rules in models or services, not in views; every change of a model with its migration; own user model from the beginning.

## Django REST Framework

- Follow its [documentation](https://www.django-rest-framework.org/).
- Serializers for all input, with a named list of fields, never `fields = "__all__"`.
- Permission classes are set as a default for everything; open endpoints are the named exception.
