# Astro

The rules in `coding/javascript`, `coding/typescript` and `coding/html-css` apply too. **MUST:** follow the [documentation](https://docs.astro.build/).

- For websites with much content. JavaScript only where the page needs it: a `client:…` directive is the exception, with the latest suitable moment (`client:visible`, `client:idle`).
- Content in collections with a schema.
- No `set:html` with foreign text.
