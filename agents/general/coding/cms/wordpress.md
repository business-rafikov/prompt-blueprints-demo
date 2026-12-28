# WordPress

For websites, plugins and themes. The security rules in `coding/php` apply too. **MUST:** follow the [coding standards](https://developer.wordpress.org/coding-standards/) with PHP_CodeSniffer, **instead of** PSR. Licence GPL-2.0 or later: `legal/licenses`, *Web projects*.

## Code

- Check input on arrival, escape on output (`esc_html()`, `esc_attr()`, `esc_url()`), `$wpdb->prepare()` for queries.
- Every action that changes something checks a nonce **and** the right (`current_user_can()`). A nonce alone proves no right.
- Own routes of the REST interface always have a `permission_callback` that really checks; `__return_true` only for public data.
- All own names have a prefix of their own.
- Changes only in plugins and themes (child theme for foreign ones), **NEVER** in the core.
- Functions belong in a plugin, appearance in the theme, so that a change of theme loses nothing.
- Scripts and styles are added with `wp_enqueue_script()` and `wp_enqueue_style()`.
- `WP_Query` with a limit, never `posts_per_page => -1`. Many own records get own tables, not additional fields of posts.

## Operation

- **Foreign plugins are the most frequent way in for attackers:** few, maintained, approved and with checked licence. Delete unused ones, not only deactivate them.
- Core, plugins and versions are fixed and installed by a program (Composer or WP-CLI), not by hand in production. Security updates at once.
- `DISALLOW_FILE_EDIT` on, `WP_DEBUG_DISPLAY` off, keys and salts from the environment, no running of PHP in `uploads`.
- Second factor for administrators, limit for login attempts, `xmlrpc.php` closed if it is not used.
- Tasks through the real `cron` with WP-CLI instead of WP-Cron on visits.
