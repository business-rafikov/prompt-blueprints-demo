# NestJS

The rules in `coding/javascript` and `coding/typescript` apply too. **MUST:** follow the [documentation](https://docs.nestjs.com/).

- One module per subject. Controllers only accept and answer; the rules are in providers.
- Input as DTO with a global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`).
- Rights with guards, forbidden by default.
- Circular dependencies are a mistake in the structure: do not hide them with `forwardRef`.
