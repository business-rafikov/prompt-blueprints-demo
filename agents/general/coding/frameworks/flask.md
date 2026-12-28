# Flask

The rules in `coding/python` apply too. **MUST:** follow the [documentation](https://flask.palletsprojects.com/), above all *Security Considerations*.

- For small applications: application factory (`create_app`) and one blueprint per subject.
- **NEVER** use `render_template_string` with foreign text in the template. Automatic escaping stays on.
- `SECRET_KEY` comes from the configuration. Cookies of the session are signed, not encrypted: no secrets in them.
- The built-in server and the debugger are only for development.
