# WordPress

For websites, plugins and themes. The security rules in `coding/php` apply too. **MUST:** follow the [coding standards](https://developer.wordpress.org/coding-standards/) with PHP_CodeSniffer, **instead of** PSR.

- Check input on arrival, escape on output (`esc_html()`, `esc_attr()`, `esc_url()`), `$wpdb->prepare()` for queries.
- Every action that changes something checks a nonce **and** the right (`current_user_can()`). A nonce alone proves no right.
- All own names have a prefix of their own.
- Changes only in plugins and themes (child theme for foreign ones), **NEVER** in the core.
- Scripts and styles are added with `wp_enqueue_script()` and `wp_enqueue_style()`.
