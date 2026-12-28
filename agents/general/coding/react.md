# React

The rules in `coding/javascript`, `coding/typescript` and `coding/html-css` apply too. **MUST:** follow the official [Rules of React](https://react.dev/reference/rules) and the documentation on react.dev for the installed version. Interface: `main/ui`. Security: `main/security`, *Web*.

## Basics

- New projects use a framework with React support or a build tool such as Vite, chosen with the user. **Create React App is deprecated.**
- Function components with TypeScript. `<StrictMode>` is on.
- Components and hooks are pure: the same input gives the same output, no changes of props, state or outside values while rendering.
- Hooks are called only at the top level of components and other hooks, never in conditions, loops or after an early `return`.
- `eslint-plugin-react-hooks` in its current recommended setting, as an error. **NEVER** suppress `exhaustive-deps`: change the code.

## State

- Keep as little as possible: what can be calculated from props or state is calculated while rendering.
- State lives in the nearest common parent. Context for values that rarely change. A state library only for a need that these do not cover.
- Data from a server is not copied into own state: use the loader of the framework or an established library for it, which handles caching, repetition and races.
- Update without changing the old object. If the new value depends on the old one: `setCount(c => c + 1)`.
- Reset a component with a different `key`, not with an effect.
- `key` in lists is a stable identifier of the data, never the index if the order can change, never a random value.
- Filters, pages and tabs that a user may want to share belong in the address.

## Effects

- `useEffect` only for connecting with something outside React (browser interface, connection, foreign library). Not for calculating values, not for reactions to a click: that belongs in the event handler.
- Every effect that opens something closes it in its return function, and can run twice without damage.
- Own loading of data in an effect needs protection against outdated answers (`AbortController`).
- External stores: `useSyncExternalStore`.

## Performance

- With the React Compiler, new code does without `useMemo`, `useCallback` and `memo` except for precise control. Existing ones are not removed without tests. Without the compiler, use them only after measuring.
- Load large parts late (`lazy` with `Suspense`), show long lists only partly (virtualized), and measure before and after.

## Forms and errors

- Native form elements with labels; `useActionState` and `useFormStatus` or an established form library. Validation in the browser helps the user; the server decides.
- Protection against double sending: `main/ui`, *Transactions*.
- Error boundaries around independent areas. Server errors reach the user as a clear message.

## Security

- React escapes text, but not everything: `dangerouslySetInnerHTML` only with a maintained sanitizer (for example DOMPurify) in one place of the project. Foreign addresses in `href` and `src` are checked (`https:` and permitted others, never `javascript:`). No foreign objects as props (`{...data}`).
- Variables of the build with a public prefix are visible to everyone: `main/environment`, *Web applications*.
- **Server Functions are public endpoints:** every call checks login, right and input, even if no button leads to it. Bound and hidden values come from the user too.
- Code and data for the server are marked with `server-only`. Only the needed fields go to Client Components, because all props are visible in the browser.
- **Server Components had critical weaknesses in December 2025 (CVE-2025-55182 and following).** Keep React and the framework at the newest corrected version and watch their security announcements, also if no Server Functions are used.
- The first output on server and client is equal. `suppressHydrationWarning` only for single values such as a time.

## Outdated, not for new code

`propTypes` and `defaultProps` of functions, `forwardRef` (pass `ref` as a prop since React 19), string refs, legacy context, `ReactDOM.render`, `findDOMNode`, class components except for error boundaries, `react-test-renderer`, `react-dom/test-utils`, enzyme.

## Frameworks and standard libraries

The rule for all of them: `coding/general-rules`, *Frameworks and libraries*.

| Name | Used for | Standard to keep |
|---|---|---|
| Next.js | Applications with a server | [Documentation](https://nextjs.org/docs) with the *App Router*, guides *Production checklist* and *Data security*: Server Components first, `"use client"` as far down as possible, rights checked at every data access and in every Server Function |
| React Router | Routing, applications | [Documentation](https://reactrouter.com/) of the chosen mode: loaders and actions for data |
| TanStack Query | Data from a server | [Documentation](https://tanstack.com/query/latest): keys in one place, invalidation after changes; no copy into other state |
| Zustand, Redux Toolkit | Shared state | Redux only with the Toolkit and its [style guide](https://redux.js.org/style-guide/) |
| React Hook Form | Forms | Documentation, together with a validation schema |
| Testing Library | Tests | [Guiding principles](https://testing-library.com/docs/guiding-principles): test what the user sees |
| React Native, Expo | Mobile apps | Section *React Native*, `main/mobile` |

## Tests

- Testing Library: find elements as a user does (role, label), act with `user-event`, test visible behaviour. Network with an imitation at the boundary (for example MSW).

## React Native

- Follow the official guides of React Native and Expo; new architecture; OWASP MASVS (`main/standards`).
- `AsyncStorage` is not encrypted: tokens belong in the Keychain or Keystore through a maintained library. No secrets in the app, none in deep links. Login with OAuth uses PKCE.
- Lists with a virtualized component. Test on real devices of both platforms.
