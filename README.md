# Tailwind Admin / React

[Leia em português](./README.pt-BR.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE) ![Free](https://img.shields.io/badge/price-free-brightgreen)

Admin template and landing page built with React 19, TypeScript (strict mode), Vite 6 and Tailwind CSS v4 with its CSS-first configuration (`@theme`). It has 25 pages split into route-level chunks with `React.lazy`, a runtime theme system persisted with Zustand, interface text in three languages and an installable PWA. Authentication is a client-side mock: protected routes redirect to the login and back to the requested page after sign-in.

Live preview: https://template.dev.br/preview/tailwind-admin-react/

## Pages included

25 pages under `src/pages/`, each lazy-loaded as its own chunk.

Public routes:

- `/` LandingPage: marketing page with hero, features, pricing, FAQ and contact sections
- `/login` LoginPage: sign-in form backed by the mock auth store
- `/register` RegisterPage: account creation form
- `/forgot-password` ForgotPasswordPage: password reset request
- `/reset-password` ResetPasswordPage: form to set a new password
- `/maintenance` MaintenancePage: maintenance notice
- `/coming-soon` ComingSoonPage: pre-launch page
- `*` NotFoundPage: 404 catch-all

Authenticated routes (wrapped in `RequireAuth` and rendered inside `AppLayout`):

- `/dashboard` DashboardPage: KPI cards, revenue overview and recent activity
- `/charts` ChartsPage: analytics with ApexCharts (bar, donut, area)
- `/tables` TablesPage: TanStack Table with filtering and row selection
- `/forms` FormsPage: Formik and Yup validation, datepicker, dropzone upload
- `/components` ComponentsPage: buttons, badges, modals, dropdowns and progress indicators
- `/ui-advanced` UiAdvancedPage: breadcrumbs, tabs, accordions, tooltips, steps, rating, tag input, avatars and skeletons
- `/typography` TypographyPage: type scale, weights, colors and alignment
- `/integrations` IntegrationsPage: third-party libraries wired into the template
- `/pricing` PricingPage: plans and comparison table
- `/inbox` InboxPage: mail layout with message list and reading pane
- `/files` FileManagerPage: folder tree and file listing
- `/gallery` GalleryPage: image gallery grid
- `/invoice` InvoicePage: printable invoice
- `/billing` BillingPage: current plan, payment method and billing history
- `/docs` DocumentationPage: template documentation
- `/profile` ProfilePage: user profile
- `/settings` SettingsPage: theme palettes, color pickers, sidebar width and font size

## Tech stack

Runtime dependencies (from `package.json`):

- `react` ^19.0.0 and `react-dom` ^19.0.0
- `react-router-dom` ^7.1.1
- `zustand` ^5.0.2 with the `persist` middleware
- `@tanstack/react-table` ^8.21.3
- `apexcharts` ^5.13.0 and `react-apexcharts` ^2.1.0
- `formik` ^2.4.9 and `yup` ^1.7.1
- `i18next` ^26.3.0, `react-i18next` ^17.0.8, `i18next-browser-languagedetector` ^8.2.1
- `react-datepicker` ^9.1.0
- `react-dropzone` ^15.0.0
- `slate` ^0.124.1, `slate-react` ^0.124.2, `slate-history` ^0.113.1 (rich text editor)

Tooling: `typescript` ^5.7.2, `vite` ^6.0.7, `tailwindcss` ^4.0.0 with `@tailwindcss/vite`, `@vitejs/plugin-react` ^4.3.4 and `vite-plugin-pwa` ^1.3.0.

## Requirements

Node.js 18 or newer and npm.

## How to run

```bash
npm install
npm run dev
```

Demo credentials (mock, client-side only):

```
admin@template.com / admin123
user@template.com  / user123
```

## Build for production

```bash
npm run build     # tsc --noEmit, then vite build -> dist/
npm run preview   # serve the production build locally
```

The build targets ES2020, splits each page into its own hashed chunk, strips `console` and `debugger` calls and generates the PWA service worker. Workbox precaches js, css, html, svg, png and woff2 assets, with `/api` excluded from the navigation fallback.

## Project structure

```
src/
├── main.tsx                 entry point
├── App.tsx                  routes, RequireAuth guard, Suspense fallback
├── assets/styles/app.css    Tailwind v4 entry: @theme tokens, dark variant
├── components/
│   ├── landing/             hero, features, pricing, FAQ, contact, nav, footer
│   ├── layout/              AppLayout, AppHeader, AppSidebar, FooterBar
│   └── ui/                  24 components: DataTable, ModalBase, ToastStack,
│                            RichTextEditor, FileDropzone, DatePickerInput,
│                            FormikField, Tabs, Steps, Tooltip, Skeleton, ...
├── hooks/                   usePageTitle
├── i18n/                    i18next setup + locales (pt-BR, en, es)
├── pages/                   25 pages, one file each
└── stores/                  auth.ts, menu.ts, ui.ts (Zustand)
```

Imports use the `@/` alias, which points to `src/` (configured in `vite.config.ts` and `tsconfig.json`).

## Theming and customization

Design tokens live in `src/assets/styles/app.css` under `@theme`: the Outfit font stack, extra breakpoints (`2xsm` 375px, `xsm` 425px, `3xl` 2000px), title sizes and the brand, gray and semantic color scales. The `dark` variant is declared with `@custom-variant` and driven by a `.dark` class on `<html>`.

Runtime theming is handled by `src/stores/ui.ts` and exposed on the settings page:

- 6 predefined palettes (Indigo, Emerald, Violet, Tangerine, Rose, Cyan)
- color pickers for the 18 CSS custom properties in `THEME_DEFAULTS` (brand, semantic, sidebar, surface and text tokens), written directly on `<html>`
- dark mode toggle
- sidebar width, draggable from 200 to 360 pixels (default 290)
- 4 base font sizes, from 13 to 16 pixels

All of it persists in localStorage through the Zustand `persist` middleware. Toasts and the cookie consent banner live in the same store.

## Internationalization

i18next with browser language detection. Locale files are `src/i18n/locales/pt-BR.json`, `en.json` and `es.json`, and the `LanguageSwitcher` component in the header changes the language at runtime.

## Related templates

This is the React edition of the Tailwind Admin family, which also exists for Vue 3, Angular 19 and static HTML with the same screens and design. The static HTML edition is free as well: https://github.com/danilo62x/tailwind-admin-html. The full catalog, free and paid, is at https://template.dev.br.

## Support this project

This template is free under the MIT license. If it saves you time, you can support development with a donation of any amount at https://template.dev.br/doar?template=tailwind-admin-react.

## License

MIT, see [LICENSE](./LICENSE). Copyright (c) 2026 Danilo Quinelato.
