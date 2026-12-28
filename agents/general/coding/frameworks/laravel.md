# Laravel

The rules in `coding/php` apply too. **MUST:** follow the [documentation](https://laravel.com/docs) of the installed version with its structure and names.

- Form requests for validation, policies for rights, `$fillable` instead of an empty `$guarded`.
- `{!! !!}` never with foreign text. `env()` only in configuration files.
- `Model::preventLazyLoading()` outside production. Pint for format, Larastan for static analysis.
