# PHP

- PSR-1, PSR-4 and PER Coding Style (the successor of PSR-12), `declare(strict_types=1)` in every file, types for all parameters, results and properties.
- A version of PHP that still receives security updates. Use its features: enums, `readonly`, `match`, constructor promotion.
- Composer with a committed `composer.lock`; PSR-4 autoloading.
- Static analysis with PHPStan or Psalm at the highest level the project can hold; it never goes down.
- **Laravel:** `$fillable` instead of an empty `$guarded`; form requests for validation; policies for rights; `Model::preventLazyLoading()` outside production; `env()` only in configuration files; `{!! !!}` never with foreign text; Pint for format.
- `random_int()` and `random_bytes()`, never `rand()` or `mt_rand()` for anything secret. `password_hash()` for passwords.
- **PHP-FPM:** separate pools for separate applications, not reachable from outside, `pm.max_children` calculated from the real memory, `pm.max_requests` against leaks, log to standard error.
- With a framework, use its own means for validation, database, queues, mail and escaping. Raw SQL only where they are not enough, with a comment.
- Prepared statements always; output is escaped by the template engine.
- Never `eval`, `extract`, `unserialize` on foreign data, or `@` to hide errors. Compare with `===`.
