# UI

How interfaces look and behave: web, mobile and desktop, and as far as it makes sense command-line tools. For people with disabilities: `main/accessibility`. Speed: `main/performance`. Texts and languages: `main/i18n-l10n`.

## Principles

1. **Clear before beautiful.** On every screen it is evident within a few seconds: where am I, what can I do here, what is the most important next step?
2. **Usual before original.** People know other products. The usual place, sign and behaviour of the platform wins; a deviation needs a reason.
3. **The same everywhere.** Same thing, same word, same look, same place.
4. **Less.** Every element must earn its place. Rare functions stand one level deeper, not on the first screen.
5. **Forgiving.** Mistakes are prevented, can be undone, and are explained without blame.
6. **Honest.** No tricks (*Forbidden patterns*).

## Before designing

- State the main tasks of the users, in order of frequency, and the device and situation. The most frequent task needs the fewest steps.
- Draw the way through the screens first, then the single screen. For a new product or a large change, the user sees a sketch or a simple clickable version **before** it is built (`dev/planning`).
- Look for an existing pattern in the project, then in the guide of the platform: [Material Design 3](https://m3.material.io/) for Android, [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) for Apple.

## Visual design

### Common definitions

- **MUST:** colours, spacing, font sizes, corners, shadows and durations are named values in **one** place (*design tokens*), named by purpose (`color-text-muted`, `space-md`), not by look (`grey-500`). No single values in screens.
- Use an existing component before creating a new one. A component shows all its states in one overview: normal, pointed at, focused, pressed, disabled, loading, error.
- A ready system of components is preferred to an own one, adapted through its values and not by overriding its styles.

### Layout

- **Spacing in fixed steps** (4 or 8 px). Near things belong together, distance separates: prefer empty space to lines and boxes.
- A grid with few alignment lines. Text begins at the same edge.
- **One main action per screen,** recognizable by size and colour. Others are quieter; dangerous ones look different and do not stand directly beside it.
- Lines of text have about 45 to 80 characters, line height about 1.5.
- **From small to large:** begin with the smallest display. Break points follow the content, not certain devices. Large displays show more, not only larger things. Respect cut-outs, folding devices, windows of any size, and the keyboard on the screen.

### Text and colours

- At most two font families and about six sizes. Hierarchy by size, weight and distance, not by many colours. Body text at least 16 px on the web.
- Few colours: neutral ones for surfaces and text, one main colour for actions, and fixed ones for success, warning, error and information, used only for this.
- **Light and dark display** are both designed, not calculated by inverting. The setting of the system is the default.
- Numbers in tables are right-aligned, with digits of equal width and the unit.

### Icons, images, movement

- One family of icons. An icon without text only if everybody knows it (search, close); otherwise with a word.
- Movement explains (where from, where to) and is short: 100 to 300 ms. It never makes people wait and can be switched off (`main/accessibility`).
- Third-party names appear only as plain text and never suggest a partnership. Logos need approval.

**Signs of a careless generated design:** colour gradients and emojis everywhere, a box around everything, three equal cards with icons, empty advertising sentences, decoration without function, a different look on each page. Avoid them.

## Navigation

- 3 to 7 main areas, named after the things of the users and not after departments. The present place is visible.
- On phones the most important areas at the bottom, on large displays on the side or at the top.
- **"Back" always works** and keeps scroll position, filters and entries. Every screen worth sharing has an address of its own, on the web and as a link into the app.
- More than about 20 contents: search. It forgives typing errors, shows what was searched, and helps if nothing is found.
- No dead ends: also errors and empty screens offer a next step.

## States and feedback

- **MUST:** every screen has defined states: loading, empty, content, error and, where relevant, offline and no permission.
- **Empty** explains what will be here and offers the first action. **Loading** shows the outline of the content if it takes longer than about 0.5 s.
- If data is still being processed or a part of the system is unavailable, the screen says that the result can be incomplete.
- Every action gives feedback at once. An action that takes longer shows progress, cannot be started twice by accident and can be cancelled where possible.
- **Messages:** short confirmations disappear by themselves, errors remain until they are read. Important things do not stand only in a message that disappears.
- Entered data is not lost by an error, going back, rotation or an expired session.
- **Undo is better than asking.** Where undoing is impossible, the question names what will be lost, and the button names the action ("Delete 3 invoices"), not "Yes".
- Error messages say what happened and what the user can do, without technical details or blame. A number for support may be added.

## Forms

- Ask only what is needed now. One column, logical order, long forms in steps with visible progress and saving in between.
- The label stands above the field and stays visible. Optional fields are marked if most are required, otherwise the required ones.
- **The right field for each kind:** suitable keyboard, selection for few values, search for many, date by typing **and** calendar. Known values are filled in, the most frequent is preselected if this is harmless.
- **Accept what people write:** spaces in numbers, small and capital letters, different forms of telephone numbers. The program puts it in order (documented formats: `coding/general-rules`, *Broken results*).
- Check a field after leaving it, not while typing; after sending, go to the first error. The rules (length of the password) stand there **before** the mistake.
- The button to send is not disabled without explanation: rather let people press it and show what is missing.
- Entries and drafts are saved where losing them would hurt.

## Lists and tables

- The most important columns first; the user can sort, filter, search. Active filters are visible and can be removed singly.
- Number of results, pages or loading more with preserved position. State what is shown if not everything is.
- Actions for several entries at once, with their number and undo.
- On small displays, tables become cards or scroll with a fixed first column. Values are not simply left out.
- Charts: `features/data-visualization`.

## Texts in the interface

- All texts follow `main/i18n-l10n`. Short, active, in the words of the users (terms in `business/product`); no abbreviations or names of tables and errors from inside.
- Buttons say what happens: verb and object. Headings say what is there.
- One form of address and one tone in the whole product. No jokes in errors.

## Notifications

- Only what the person needs or wanted. Ask for permission at a suitable moment, with the benefit, not at the first start.
- Settings by kind; advertising is separate and off by default (`security/personal-data`).

## Platforms

- **Web:** address, back, new tab, zoom, copy and the search of the browser work as usual. Printing gives a useful page where somebody will print.
- **Android, iOS:** movements, sharing, permissions and the way back as on the platform; the main action within reach of the thumb; no copy of the look of the other platform.
- **Desktop:** short keys for frequent actions, several windows, dragging files with an alternative.
- **Command line:** `--help` with examples, understandable errors, exit codes, no colours if the output goes to a file, trial mode for dangerous commands.

## Transactions

For payments, bookings and other changes that must happen exactly once (`data/transactions`):

- After the click the button is blocked and progress is visible, while the page itself stays usable. Blocking helps the user but does not protect against repetition: the server does.
- If the result is not known yet, say exactly that ("We are checking your payment"), continue in the background and inform the user. After a reload the current state is shown.
- A repeated request shows the state of the first one, not an error.
- Before confirming, show the total price, the most important conditions and what cannot be undone.

## Forbidden patterns

They deceive people and are illegal in many countries, especially with money and towards consumers:

- **NEVER** an invented state, remaining time or scarcity ("successful" before it is, "only 2 left"). An estimated time is called an estimate.
- **NEVER** preselected paid extras or consents, hidden costs, or a refusal that is harder to find than the agreement.
- **NEVER** cancelling that is harder than ordering, shaming texts ("No, I do not want to save money"), or advertising that looks like content.

## Checking

- **MUST:** a visible change is looked at in the running product, not only tested: smallest and largest display, light and dark, longest language, right to left if offered, empty, full, error.
- Compare with neighbouring screens: spacing, words, position of buttons.
- With a new main function, 3 to 5 people outside the project solve a task without help. The user organizes this; an agent prepares the tasks.
