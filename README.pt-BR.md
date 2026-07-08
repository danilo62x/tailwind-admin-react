# Tailwind Admin / React

[Read in English](./README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE) ![Free](https://img.shields.io/badge/price-free-brightgreen)

Template de admin e landing page feito com React 19, TypeScript (modo strict), Vite 6 e Tailwind CSS v4 com a configuração CSS-first (`@theme`). São 25 páginas divididas em chunks por rota com `React.lazy`, um sistema de temas em runtime persistido com Zustand, interface em três idiomas e PWA instalável. A autenticação é um mock no cliente: rotas protegidas redirecionam para o login e voltam para a página solicitada após entrar.

Preview ao vivo: https://template.dev.br/preview/tailwind-admin-react/

## Páginas incluídas

25 páginas em `src/pages/`, cada uma carregada sob demanda como chunk próprio.

Rotas públicas:

- `/` LandingPage: página de marketing com seções de hero, recursos, preços, FAQ e contato
- `/login` LoginPage: formulário de login apoiado no store de auth mock
- `/register` RegisterPage: formulário de criação de conta
- `/forgot-password` ForgotPasswordPage: solicitação de redefinição de senha
- `/reset-password` ResetPasswordPage: formulário para definir nova senha
- `/maintenance` MaintenancePage: aviso de manutenção
- `/coming-soon` ComingSoonPage: página de pré-lançamento
- `*` NotFoundPage: 404 catch-all

Rotas autenticadas (envolvidas por `RequireAuth` e renderizadas dentro do `AppLayout`):

- `/dashboard` DashboardPage: cards de KPI, visão de receita e atividade recente
- `/charts` ChartsPage: analytics com ApexCharts (barra, donut, área)
- `/tables` TablesPage: TanStack Table com filtros e seleção de linhas
- `/forms` FormsPage: validação com Formik e Yup, datepicker, upload com dropzone
- `/components` ComponentsPage: botões, badges, modais, dropdowns e indicadores de progresso
- `/ui-advanced` UiAdvancedPage: breadcrumbs, abas, acordeões, tooltips, etapas, avaliação, entrada de tags, avatares e skeletons
- `/typography` TypographyPage: escala tipográfica, pesos, cores e alinhamento
- `/integrations` IntegrationsPage: bibliotecas de terceiros integradas ao template
- `/pricing` PricingPage: planos e tabela comparativa
- `/inbox` InboxPage: layout de e-mail com lista de mensagens e painel de leitura
- `/files` FileManagerPage: árvore de pastas e listagem de arquivos
- `/gallery` GalleryPage: grade de galeria de imagens
- `/invoice` InvoicePage: fatura pronta para impressão
- `/billing` BillingPage: plano atual, forma de pagamento e histórico de cobrança
- `/docs` DocumentationPage: documentação do template
- `/profile` ProfilePage: perfil do usuário
- `/settings` SettingsPage: paletas de tema, color pickers, largura do menu e tamanho de fonte

## Stack

Dependências de runtime (do `package.json`):

- `react` ^19.0.0 e `react-dom` ^19.0.0
- `react-router-dom` ^7.1.1
- `zustand` ^5.0.2 com o middleware `persist`
- `@tanstack/react-table` ^8.21.3
- `apexcharts` ^5.13.0 e `react-apexcharts` ^2.1.0
- `formik` ^2.4.9 e `yup` ^1.7.1
- `i18next` ^26.3.0, `react-i18next` ^17.0.8, `i18next-browser-languagedetector` ^8.2.1
- `react-datepicker` ^9.1.0
- `react-dropzone` ^15.0.0
- `slate` ^0.124.1, `slate-react` ^0.124.2, `slate-history` ^0.113.1 (editor rich text)

Ferramental: `typescript` ^5.7.2, `vite` ^6.0.7, `tailwindcss` ^4.0.0 com `@tailwindcss/vite`, `@vitejs/plugin-react` ^4.3.4 e `vite-plugin-pwa` ^1.3.0.

## Requisitos

Node.js 18 ou mais recente e npm.

## Como rodar

```bash
npm install
npm run dev
```

Credenciais demo (mock, apenas no cliente):

```
admin@template.com / admin123
user@template.com  / user123
```

## Build de produção

```bash
npm run build     # tsc --noEmit e depois vite build -> dist/
npm run preview   # serve o build de produção localmente
```

O build tem alvo ES2020, separa cada página em um chunk com hash, remove chamadas de `console` e `debugger` e gera o service worker do PWA. O Workbox faz precache de js, css, html, svg, png e woff2, com `/api` excluído do fallback de navegação.

## Estrutura do projeto

```
src/
├── main.tsx                 ponto de entrada
├── App.tsx                  rotas, guard RequireAuth, fallback do Suspense
├── assets/styles/app.css    entrada do Tailwind v4: tokens @theme, variante dark
├── components/
│   ├── landing/             hero, recursos, preços, FAQ, contato, nav, footer
│   ├── layout/              AppLayout, AppHeader, AppSidebar, FooterBar
│   └── ui/                  24 componentes: DataTable, ModalBase, ToastStack,
│                            RichTextEditor, FileDropzone, DatePickerInput,
│                            FormikField, Tabs, Steps, Tooltip, Skeleton, ...
├── hooks/                   usePageTitle
├── i18n/                    setup do i18next + locales (pt-BR, en, es)
├── pages/                   25 páginas, um arquivo cada
└── stores/                  auth.ts, menu.ts, ui.ts (Zustand)
```

Os imports usam o alias `@/`, que aponta para `src/` (configurado em `vite.config.ts` e `tsconfig.json`).

## Tema e customização

Os design tokens ficam em `src/assets/styles/app.css` sob `@theme`: a pilha de fontes Outfit, breakpoints extras (`2xsm` 375px, `xsm` 425px, `3xl` 2000px), tamanhos de título e as escalas de cor brand, gray e semânticas. A variante `dark` é declarada com `@custom-variant` e controlada pela classe `.dark` no `<html>`.

O tema em runtime é responsabilidade de `src/stores/ui.ts` e fica exposto na página de configurações:

- 6 paletas pré-definidas (Indigo, Esmeralda, Violeta, Tangerina, Rosa, Ciano)
- color pickers para as 18 CSS custom properties de `THEME_DEFAULTS` (tokens de marca, semânticos, sidebar, superfícies e texto), escritas direto no `<html>`
- alternância de modo escuro
- largura do menu lateral, arrastável de 200 a 360 pixels (padrão 290)
- 4 tamanhos base de fonte, de 13 a 16 pixels

Tudo persiste no localStorage via middleware `persist` do Zustand. Os toasts e o banner de consentimento de cookies vivem no mesmo store.

## Internacionalização

i18next com detecção do idioma do navegador. Os arquivos de locale são `src/i18n/locales/pt-BR.json`, `en.json` e `es.json`, e o componente `LanguageSwitcher` no header troca o idioma em runtime.

## Templates relacionados

Esta é a edição React da família Tailwind Admin, que também existe para Vue 3, Angular 19 e HTML estático com as mesmas telas e o mesmo design. A edição HTML estática também é gratuita: https://github.com/danilo62x/tailwind-admin-html. O catálogo completo, com templates grátis e pagos, está em https://template.dev.br.

## Apoie o projeto

Este template é gratuito sob a licença MIT. Se ele economizou seu tempo, você pode apoiar o desenvolvimento com uma doação de qualquer valor em https://template.dev.br/doar?template=tailwind-admin-react.

## Licença

MIT, veja [LICENSE](./LICENSE). Copyright (c) 2026 Danilo Quinelato.
