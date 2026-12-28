# Express

The rules in `coding/javascript` and `coding/typescript` apply too. **MUST:** follow the guides on [security](https://expressjs.com/en/advanced/best-practice-security.html) and [performance](https://expressjs.com/en/advanced/best-practice-performance.html).

- Helmet, limits for the size of the body, `x-powered-by` off, `trust proxy` set exactly to the real proxies.
- The error handler is the last one and gives no internal details to the outside.
- Version 5 passes rejected promises to the error handler; in version 4 every asynchronous handler does this itself.
- One router per subject; input is checked with a schema.
