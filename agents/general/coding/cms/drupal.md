# Drupal

For websites, modules and themes. The rules in `coding/php` apply too, and those in `coding/frameworks/symfony` for shared components. **MUST:** follow the [coding standards](https://www.drupal.org/docs/develop/standards) with PHP_CodeSniffer and the rule sets `Drupal` and `DrupalPractice`, **instead of** PSR where they differ. Licence GPL-2.0 or later: `business/legal`, *Web projects*.

## Versions

- State in December 2026: 12 is new and needs PHP 8.5, 11 is maintained, **10 receives no corrections any more.** Check dates in the official [schedule](https://www.drupal.org/about/core/policies/core-release-cycles/schedule).
- Upgrade one major version at a time, from the newest minor version of the old one. First remove deprecated calls (`phpstan-drupal`, module *Upgrade Status*), then check that every module has a fitting version.

## Code

- First configuration and existing modules, then own code. Changes only in own modules and themes, **NEVER** in the core or in foreign modules; a needed correction is a patch applied by Composer, with a link to its issue.
- Services through dependency injection, not `\Drupal::service()` inside classes. Attributes instead of annotations for plugins, `#[Hook]` in classes instead of functions in `.module`.
- Content through the Entity API. **Every entity query states `accessCheck(TRUE)`** or, with a reason, `FALSE`.
- Queries with the Database API and placeholders, never joined text.
- **Rights:** every route has a requirement (`_permission`, `_entity_access`, `_custom_access`); `_access: 'TRUE'` only for public pages. Changes through forms of the Form API or with a CSRF token on the route.
- **Output:** Twig escapes by itself. `|raw`, `Markup::create()` and `#markup` never with foreign text; the text format "Full HTML" only for administrators.
- **Every output states its cache data:** `#cache` with *tags*, *contexts* and *max-age*. A missing context (`user.permissions`, language) shows one user the contents of another.
- Texts through `t()` with placeholders: `@` escapes, `:` for addresses. Never `!` or joined text.
- Long work through the Queue or Batch API.

## Operation

- Installation only with Composer from `drupal/recommended-project`: the public folder is `web/`, and `composer.lock` is in version control.
- **Configuration is code:** export with `drush config:export`, check, import when deploying. Never change it directly in production. Different values per environment and secrets in `settings.php` from the environment (`environment/environment`), not in the exported files.
- Order when deploying: backup, maintenance mode, `drush deploy` (database updates, configuration, cache), check.
- `trusted_host_patterns` set, error messages hidden, private files outside `web/`, no running of PHP in the folder for files.
- **Security notices** (`drupal.org/security`) are subscribed; corrections for critical gaps are installed within hours, because attacks follow quickly. Only modules covered by the security team.
- Tests with PHPUnit: *Unit*, *Kernel*, *Functional*; own rights are always tested with a user without the right.
