# PHP libraries

The rules for all of them: `coding/general-rules`, *Frameworks and libraries*. An entry is not a permission: each new library needs approval.

| Name | Used for | Standard to keep |
|---|---|---|
| Doctrine, Eloquent, Active Record | Database | Documentation of the ORM; migrations with its own tool |
| Twig, Blade | Templates | Automatic escaping stays on; no business logic in templates |
| PHPUnit, Pest | Tests | Official documentation; one of the two in a project |
| Guzzle, Symfony HttpClient, Monolog | HTTP, logs | Interfaces PSR-7, PSR-18, PSR-3 |
