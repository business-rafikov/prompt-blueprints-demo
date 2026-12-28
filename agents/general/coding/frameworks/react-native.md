# React Native

The rules in `coding/frameworks/react` apply too. Mobile apps in general: `main/mobile`. **MUST:** follow the official guides of [React Native](https://reactnative.dev/docs/getting-started) and [Expo](https://docs.expo.dev/), and OWASP MASVS (`main/standards`).

- New projects with Expo and the new architecture.
- `AsyncStorage` is not encrypted: tokens belong in the Keychain or Keystore through a maintained library. No secrets in the app, none in deep links. Login with OAuth uses PKCE.
- Lists with a virtualized component. Test on real devices of both platforms.
