# UI

Applies to web, mobile and desktop interfaces, and as far as it makes sense to command-line tools.

## States and feedback

- Every screen has defined states: loading, empty, content, error and, where relevant, offline and no permission.
- If data is still being processed or a part of the system is unavailable, the screen says that the result can be incomplete.
- Every action gives feedback at once. An action that takes longer shows progress, cannot be started twice by accident and can be cancelled where possible.
- Entered data is not lost by an error, going back, rotation or an expired session.
- Destructive actions ask for confirmation and name what will be lost, or can be undone.
- Error messages say what happened and what the user can do, without technical details or blame.

## Look and texts

- Colours, spacing, fonts and components come from one shared definition. Use an existing component before creating a new one.
- Layouts work from the smallest supported screen up, with long translations and, if the project needs it, from right to left.
- All texts follow `main/i18n-l10n`.
- Third-party names appear only as plain text and never suggest a partnership. Logos need approval.
- A visible change is checked by looking at the result, not only by tests.

## Accessibility

- **MUST:** WCAG 2.2 level AA for the web (`main/standards`, *Web*) and the equivalent platform guidelines elsewhere: keyboard and screen reader, visible focus, contrast, text enlargement, no information by colour alone.
- Use the native element (`button`, `a`, `label`, `dialog`) before building one with ARIA. Targets are at least 24 × 24 CSS pixels, dragging has an alternative, and login works without memory tests.
- Automatic checks find only a part of the problems: also test by keyboard and with a screen reader.

## Transactions

For payments, bookings and other changes that must happen exactly once (`data/transactions`):

- After the click the button is blocked and progress is visible, while the page itself stays usable. Blocking helps the user but does not protect against repetition: the server does.
- If the result is not known yet, say exactly that ("We are checking your payment"), continue in the background and inform the user. After a reload the current state is shown.
- A repeated request shows the state of the first one, not an error.
- **NEVER** show an invented state, an invented remaining time or invented scarcity ("successful" before it is). It deceives users and can be illegal, especially with money and towards consumers. An estimated time is called an estimate.
- Before confirming, show the total price, the most important conditions and what cannot be undone.
