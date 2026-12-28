# Accessibility

The product can be used by people who see, hear, move or understand differently, on the web and in mobile apps. It also helps everybody else: in the sun, with one hand, with a slow network, in a foreign language. Design in general: `main/ui`.

## Which standard

- **MUST:** [WCAG 2.2](https://www.w3.org/TR/WCAG22/) **level AA** for web pages, apps, documents and e-mails, for complete pages and in every size of display. WCAG 3 is a draft and not used.
- Own components follow the [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/). Apps additionally follow the guides of [Android](https://developer.android.com/guide/topics/ui/accessibility) and [Apple](https://developer.apple.com/design/human-interface-guidelines/accessibility).

**Law** (state: December 2026). The agent collects facts, the user decides (`dev/auditing`, *Legal audit*):

| Region | Usual basis |
|---|---|
| **EU** | European Accessibility Act, in force since 28 June 2025, for shops, banking, e-books, tickets, telephone services and others that are offered to consumers. Technical standard EN 301 549: version 4.1.1 of September 2026 demands WCAG 2.2, but presumed conformity depends on its publication in the Official Journal of the EU: check this. Public authorities have a law of their own |
| **USA** | ADA and Section 508. For states and municipalities WCAG 2.1 AA, from 26 April 2027 (50,000 people and more) and 26 April 2028 (smaller). Private companies are sued regularly, although no rule names a standard for them |
| **Other countries** | Many have laws of their own, mostly based on WCAG, for example the United Kingdom, Canada, Japan, South Korea, India and Israel. Clarify each country of sale |

- Where the law demands it, the product has a statement on accessibility with known gaps and a way to report barriers. It states only what was tested.
- **NEVER** use an *overlay* that promises automatic accessibility. It does not repair the page and often disturbs screen readers.

## Rules for web and apps

### Seeing

- **Contrast:** text at least 4.5 : 1, large text (from 24 px, or 18.66 px bold) 3 : 1, icons, borders of fields and the focus 3 : 1. It applies in light **and** dark display, on images, and for text within fields.
- **No information by colour alone:** also a word, sign or pattern. This applies to errors, links in text, charts and states.
- **Text can be enlarged to 200 %** without loss, and pages work at a width of 320 px without scrolling in two directions. No text as a picture.
- Images with a meaning have a text that replaces them: what does the image say **here**? Decoration has an empty one. Charts also have a table or summary (`features/data-visualization`).

### Hearing

- Videos have subtitles that were checked by a person; automatic ones are a draft. Important pictures are described by sound or text; recordings have a transcript.
- No sound starts by itself. Signals can also be seen or felt.

### Operating

- **Everything works without a mouse and without gestures:** keyboard on the web, switch and voice control in apps. No trap out of which the keyboard does not come.
- **The focus is always visible,** is not covered by fixed bars, and follows the order of reading.
- **Size of targets:** on the web at least 24 × 24 CSS pixels, for touch 44 × 44 points (iOS) and 48 × 48 dp (Android), with space between them.
- Dragging, swiping, shaking and long pressing have a simple alternative (button, menu).
- **Movement** can be switched off, and the setting of the system is respected (`prefers-reduced-motion`). Nothing flashes more than three times per second. What moves by itself for longer than 5 seconds can be stopped.
- **Time limits** can be extended, with a warning beforehand. Exceptions: auctions and the like.

### Understanding

- Language of the page and of foreign parts is stated (`lang`), so that the screen reader pronounces correctly.
- Short sentences, usual words, explained abbreviations. Headings and buttons say what follows: "Delete invoice", not "OK".
- The same function has the same name and place everywhere; help is always in the same place.
- **Forms:** every field has a visible, lasting label; an example within the field does not replace it. Errors stand at the field in words, with a proposal, and are announced. Data entered once is not demanded again in the same process.
- **Login** without puzzles or tests of memory: pasting and password managers are permitted, codes can be copied.
- Before orders, contracts and deletion: check, correct, confirm.

### For assistive programs

- Each element has a **name, a role and a state** that a program can read. Changes (loading, error, new message, result of a search) are announced without moving the focus.
- What is hidden is hidden for all, and what is visible is reachable for all.
- Reading order corresponds to the order on the screen, also from right to left (`main/i18n-l10n`).

## Web

- **HTML first:** `button` for actions, `a` with `href` for addresses, `label`, `fieldset`, `dialog`, `details`, `table` with `th`. **No ARIA is better than wrong ARIA.**
- One `h1`, headings without gaps, areas (`header`, `nav`, `main`, `footer`), a link "To the content" as the first element.
- `:focus-visible` is designed clearly, **never** `outline: none` without replacement.
- **Dialogs:** the focus goes in, stays in, and returns to the button that opened it; `Esc` closes.
- Changed pages without loading (single-page applications): new title, and the focus goes to the main heading.
- `autocomplete` for name, address, e-mail and codes; suitable `inputmode`; errors connected by `aria-describedby` and `aria-invalid`.
- Messages in a `role="status"` area that already exists, `role="alert"` only for urgent matters.
- Zooming is never forbidden (`user-scalable=no`). The page also works with forced colours (*high contrast*).

## Mobile apps

- **Both platforms:** use the elements of the platform; own ones get name, role, state and actions. Belonging parts are read as one. Fonts grow with the setting of the system (`sp`, *Dynamic Type*), up to at least 200 %, and the layout wraps instead of cutting off. Portrait and landscape both work.
- **Android (TalkBack, Switch Access):** in Compose `contentDescription` for images with a meaning and `null` for decoration, `Modifier.semantics` with `role`, `stateDescription` and `heading()`, `mergeDescendants` for cards, `minimumInteractiveComponentSize`. In views `labelFor` and `importantForAccessibility`.
- **iOS (VoiceOver, Voice Control):** `accessibilityLabel`, `accessibilityValue`, traits, `accessibilityHint` only if needed, actions for hidden gestures, text styles instead of fixed sizes, `accessibilityReduceMotion`. In the App Store, the supported functions can be declared as *Accessibility Nutrition Labels*: only what was tested through all main functions.
- **React Native, Flutter:** `accessible`, `accessibilityRole`, `accessibilityState`; `Semantics`. Test on both platforms, because the result differs.
- Vibration supports a message but does not replace it.

## Documents and e-mails

- PDF with tags, title, language and order of reading (PDF/UA), created from a source with real headings. If this is impossible, offer the content as a page too.
- E-mails with headings, text for images, and a version in simple text.

## Tests

**Programs find only about a third to a half of the problems.** All three levels are necessary:

1. **Automatic,** with every change: axe-core with Playwright on every important page and state, rules of the linter (`eslint-plugin-jsx-a11y`, `eslint-plugin-vuejs-accessibility`), checks of accessibility in Compose and in `XCTest` (`performAccessibilityAudit`).
2. **By hand,** for every new screen:
   - [ ] Main functions only with the keyboard, or with switch control
   - [ ] With a screen reader: NVDA with Firefox or Chrome, VoiceOver with Safari, TalkBack
   - [ ] Text at 200 %, page at 400 %, largest font of the phone
   - [ ] Dark display, forced colours, reduced movement, shades of grey
   - [ ] Errors, loading, empty state, expired session
3. **With people who depend on it,** before the first release of a large product and after a large redesign. The user organizes this.

- An agent can carry out level 1 and prepare level 2, but **never** claims that a screen reader was tried if it was not.
- Barriers in a main function (login, purchase, contact, deletion of the account) have the severity *high* at least (`dev/auditing`, *Rules for all audits*).
