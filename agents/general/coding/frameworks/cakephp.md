# CakePHP

The rules in `coding/php` apply too. **MUST:** follow the [documentation](https://book.cakephp.org/) and its own [coding standards](https://book.cakephp.org/5/en/contributing/cakephp-coding-conventions.html).

- Its conventions for names connect tables, models, controllers and templates: keep them exactly instead of configuring exceptions.
- New parts are created with `bake` as the start.
- Entities name the fields that may be set from a form (`$_accessible`), never all of them.
- Output with `h()`. CSRF and form protection stay on.
