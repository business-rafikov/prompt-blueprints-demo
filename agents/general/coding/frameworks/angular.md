# Angular

The rules in `coding/javascript`, `coding/typescript` and `coding/html-css` apply too. **MUST:** follow the [style guide](https://angular.dev/style-guide) and the [security guide](https://angular.dev/best-practices/security).

- Always with TypeScript, `strict` and strict templates. Rules with `angular-eslint`.
- Standalone components, signals for state, `inject()`, `@if` and `@for` with `track`. Not for new code: `NgModule`, `*ngIf`, `*ngFor`.
- New parts with `ng generate`, new versions with `ng update`.
- **NEVER** use `bypassSecurityTrust…` with foreign text.
- Guards help the user, but the server checks the rights.
