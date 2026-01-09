## Repro: SSR + ng serve + root template change causes duplicated layout after refresh (Angular 20.3.7)

### Environment
- Angular CLI: 20.3.7
- Node: 22.20.0
- npm: 11.6.2
- OS: Windows (win32 x64)

### Install
npm ci

### Run
ng serve

### Steps to reproduce
1) Open the app in the browser.
2) Edit `src/app/app.html` (root component template) — add a comment or whitespace, save.
3) Refresh the browser.
4) Observe duplicated layout (header/footer). DevTools shows `app-shell` rendered twice under a single `app-root`.

### Notes
- Does not reproduce in a non-SSR project.
