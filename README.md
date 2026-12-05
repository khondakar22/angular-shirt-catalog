# Angular Shirt Catalog

A storefront prototype for browsing men's shirts and building a shopping list. Open a shirt's detail page to add its categories to the list. Signed-in users can also create and edit catalog entries.

## How it works

| Feature | Implementation |
| --- | --- |
| Catalog | A lazy-loaded Angular module contains the shirt list, detail views, and reactive edit form. Route guards control navigation to the create and edit screens. |
| Shopping list | The detail screen dispatches an NgRx action. The shopping-list component reads the updated state from the store. |
| Accounts | NgRx effects handle email and password sign-up and sign-in through Firebase Authentication. |
| Persistence | Catalog effects use Angular's HTTP client to communicate with Firebase Realtime Database. |

## Explore the source

- [Catalog module](src/app/men-shirts/) — product screens, routes, and feature state.
- [Shopping list](src/app/shopping-list/) — list editing, actions, and reducers.
- [Authentication effects](src/app/auth/ngrx-store/auth.effects.ts) — Firebase sign-up and sign-in.
- [Application store](src/app/ngrx-app-store/app.reducers.ts) — root state and reducers.

## Local development

The project uses Angular 5.2, Angular CLI 1.7.4, NgRx 5, TypeScript 2.5, and Bootstrap 3. Use a Node.js and npm environment compatible with this older toolchain.

For a separate demo deployment, configure your own Firebase project, enable email/password sign-in, and use your project's web configuration in [the root component](src/app/app.component.ts). Point the database URLs in [the catalog effects](src/app/men-shirts/ngrx-store/men-shirts.effects.ts) to your own Realtime Database and configure its access rules.

From the repository root:

```bash
npm install
npm start
```

Open `http://localhost:4200` for the development server. The project also defines `npm test` for Karma unit tests and `npm run build` for a production build.
