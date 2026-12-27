# UI

Applies to web, mobile and desktop interfaces, and as far as it makes sense to command-line tools.

- Every screen has defined states: loading, empty, content, error and, where relevant, offline and no permission.
- If data is still being processed or a part of the system is unavailable, the screen says that the result can be incomplete.
- Every action gives feedback at once. An action that takes longer shows progress, cannot be started twice by accident and can be cancelled where possible.
- Entered data is not lost by an error, going back, rotation or an expired session.
- Destructive actions ask for confirmation and name what will be lost, or can be undone.
- Error messages say what happened and what the user can do, without technical details or blame.
- Colours, spacing, fonts and components come from one shared definition. Use an existing component before creating a new one.
- **Accessibility:** WCAG 2.2 level AA for the web and the equivalent platform guidelines elsewhere: keyboard and screen reader, visible focus, contrast, text enlargement, no information by colour alone.
- Layouts work from the smallest supported screen up, with long translations and, if the project needs it, from right to left.
- All texts follow `i18n-l10n`.
- Third-party names appear only as plain text and never suggest a partnership. Logos need approval.
- A visible change is checked by looking at the result, not only by tests.
