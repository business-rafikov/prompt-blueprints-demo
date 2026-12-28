# Environment

- **Files used:** <for example `.env.example`, `application.properties`>
- **Real order, the later wins:** <default, file, environment variable>
- **Checked at the start by:** <class or file>
- **Source of secrets in production:** <secret store>
- **Browser values:** <loaded at the start | built in, one build per environment>

## Keys

Without values of secrets.

| Key | Meaning, type, unit | Used by (server, browser, app, build) | Public or secret | Default | Differs between environments |
|---|---|---|---|---|---|

## Apps

| Environment | App identifier | Name | Build variant or scheme | Server |
|---|---|---|---|---|
| Development | <identifier> | <name> | <variant> | <address> |
| Testing | <identifier> | <name> | <variant> | <address> |
| Production | <identifier> | <name> | <variant> | <address> |
