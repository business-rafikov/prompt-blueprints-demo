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

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Laravel | Web applications, APIs | [Documentation](https://laravel.com/docs) with its structure and names; Pint, Larastan. Section below |
| Symfony | Web applications, APIs, single components | [Best practices](https://symfony.com/doc/current/best_practices.html), [coding standards](https://symfony.com/doc/current/contributing/code/standards.html). Section below |
| Yii 2 | Web applications | [Guide](https://www.yiiframework.com/doc/guide/2.0/en), [core code style](https://github.com/yiisoft/yii2/blob/master/docs/internals/core-code-style.md). Section below |
| Yii 3 | New applications with Yii | [Documentation](https://yiisoft.github.io/docs/). Section below |
| CodeIgniter, CakePHP, Slim | Web applications, small APIs | User guide of the installed version; CakePHP has its own coding standards and names |
| WordPress | Websites, plugins, themes | [Coding standards](https://developer.wordpress.org/coding-standards/) with PHP_CodeSniffer, **instead of** PSR: escape on output, `$wpdb->prepare()`, nonces, own prefix |
| Doctrine, Eloquent, Active Record | Database | Documentation of the ORM; migrations with its own tool |
| Twig, Blade | Templates | Automatic escaping stays on; no business logic in templates |
| PHPUnit, Pest | Tests | Official documentation; one of the two in a project |
| Guzzle, Symfony HttpClient, Monolog | HTTP, logs | Interfaces PSR-7, PSR-18, PSR-3 |

## Laravel

- Form requests for validation, policies for rights, `$fillable` instead of an empty `$guarded`.
- `{!! !!}` never with foreign text. `env()` only in configuration files.
- `Model::preventLazyLoading()` outside production. Pint for format, Larastan for static analysis.

## Yii

- **State the generation:** Yii 2 and Yii 3 are different frameworks. Yii 3 consists of packages with dependency injection and PSR interfaces, and has no `Yii::$app`. **NEVER** mix examples of the two. Yii 1.1 is not for new code.
- **Yii 2, code:** generated with Gii as the start; validation in `rules()` with scenarios; components in the configuration instead of own global objects; Active Record or Query Builder with bound values; `with()` against queries in loops.
- **Yii 2, security:** rights with `AccessControl` and RBAC; in views `Html::encode()` for text and `HtmlPurifier` for HTML; CSRF validation stays on. In production `YII_DEBUG` is off, and Gii and the debugger are not installed.
- **Yii 3:** dependencies through the constructor, configuration in the folders of the application template, middleware as in PSR-15, small services instead of large controllers.

## Symfony

- Structure of the standard application, services with autowiring and constructor injection, `final` and private by default. Attributes for routes and validation.
- Thin controllers that extend `AbstractController`; forms or `#[MapRequestPayload]` for input; voters for rights; secrets with the vault of Symfony; Messenger for work in the background.

## Operation

- **PHP-FPM:** separate pools for separate applications, not reachable from outside, `pm.max_children` calculated from the real memory, `pm.max_requests` against leaks, log to standard error.
- OPcache is on. Workers that run for a long time are restarted after a number of jobs and after every release.
