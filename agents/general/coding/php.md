# PHP

- PER Coding Style, `declare(strict_types=1)` in every file, types for all parameters, results and properties.
- A version of PHP that still receives security updates. Use its features: enums, `readonly`, `match`, constructor promotion.
- Composer with a committed `composer.lock`; PSR-4 autoloading.
- Static analysis with PHPStan or Psalm at the highest level the project can hold; it never goes down.
- With a framework, use its own means for validation, database, queues, mail and escaping. Raw SQL only where they are not enough, with a comment.
- Prepared statements always; output is escaped by the template engine.
- Never `eval`, `extract`, `unserialize` on foreign data, or `@` to hide errors. Compare with `===`.
