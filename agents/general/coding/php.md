# PHP

**MUST:** follow PSR-1, PSR-4 and PER Coding Style (the successor of PSR-12), and for a framework its own guides.

## Basics

- `declare(strict_types=1)` in every file, types for all parameters, results and properties. Compare with `===`.
- A version of PHP that still receives security updates. Use its features: enums, `readonly`, `match`, constructor promotion.
- Composer with a committed `composer.lock`; PSR-4 autoloading.
- Static analysis with PHPStan or Psalm at the highest level the project can hold; it never goes down.
- With a framework, use its own means for validation, database, queues, mail and escaping. Raw SQL only where they are not enough, with a comment.

## Security

- Prepared statements always; output is escaped by the template engine.
- Never `eval`, `extract`, `unserialize` on foreign data, or `@` to hide errors.
- `random_int()` and `random_bytes()`, never `rand()` or `mt_rand()` for anything secret. `password_hash()` for passwords.

## Operation

- **PHP-FPM:** separate pools for separate applications, not reachable from outside, `pm.max_children` calculated from the real memory, `pm.max_requests` against leaks, log to standard error.
- OPcache is on. Workers that run for a long time are restarted after a number of jobs and after every release.

## Frameworks and libraries

- **Frameworks:** `coding/frameworks/laravel`, `coding/frameworks/symfony`, `coding/frameworks/yii`, `coding/frameworks/codeigniter`, `coding/frameworks/cakephp`, `coding/frameworks/slim`
- **Content management systems:** `coding/cms/wordpress`, `coding/cms/drupal`
- **Libraries:** `coding/libs/php`
