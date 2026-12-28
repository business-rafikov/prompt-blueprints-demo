# Slim

The rules in `coding/php` apply too. **MUST:** follow the [documentation](https://www.slimframework.com/docs/) and PSR-7, PSR-11 and PSR-15.

- For small APIs. If login, forms and database are needed, ask whether a complete framework fits better.
- Tasks that concern many routes are middleware. Routes call classes, received through the container, not long functions in the route file.
- The error middleware shows no details in production.
