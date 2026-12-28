# Symfony

The rules in `coding/php` apply too. **MUST:** follow the [best practices](https://symfony.com/doc/current/best_practices.html) and [coding standards](https://symfony.com/doc/current/contributing/code/standards.html).

- Structure of the standard application, services with autowiring and constructor injection, `final` and private by default. Attributes for routes and validation.
- Thin controllers that extend `AbstractController`; forms or `#[MapRequestPayload]` for input; voters for rights; secrets with the vault of Symfony; Messenger for work in the background.
