# I'm new to github/docs. How is this repository organized, and where should I start to understand ho…

**User:** @DavidStevensonVtex

## @DavidStevensonVtex

I'm new to github/docs. How is this repository organized, and where should I start to understand how the site is built?

## Copilot

I’m tracing the repository’s top-level structure and primary build entry points so I can give you a practical reading order.

The high-level shape is clear: Markdown supplies authored pages, while `src/` supplies the Next.js application, middleware, rendering, and feature-specific implementations.

The repository has two main concerns:

- **`content/`** contains authored documentation as Markdown with YAML frontmatter, Liquid variables, and reusable content from `data/`.
- **`src/`** contains the Node/Express and React/Next.js application that loads, renders, and serves that content.

**Start here**

1. [`README.md`](file:///workspaces/docs/DavidStevensonVtex/docs/README.md) — repository purpose and public vs. internal contribution model.
2. [`content/README.md`](file:///workspaces/docs/DavidStevensonVtex/docs/content/README.md) — Markdown frontmatter and content conventions.
3. [`src/README.md`](file:///workspaces/docs/DavidStevensonVtex/docs/src/README.md) — explains the subject-folder architecture.
4. [`src/frame/README.md`](file:///workspaces/docs/DavidStevensonVtex/docs/src/frame/README.md) — server startup, Express middleware, layouts, and shared infrastructure.
5. [`src/pages/README.md`](file:///workspaces/docs/DavidStevensonVtex/docs/src/pages/README.md) — Next.js routing; most route files re-export implementations from subject folders.
6. [`src/content-render/README.md`](file:///workspaces/docs/DavidStevensonVtex/docs/src/content-render/README.md) — turns Liquid and Markdown into HTML.

**Important directories**

- `src/pages/` — route definitions in the legacy Next.js pages router.
- `src/app/` — newer Next.js app-router code; migration is ongoing.
- `src/frame/` — server and cross-cutting UI infrastructure.
- `src/landings/` — homepage and product/category landing pages.
- `src/content-render/` — Liquid and Markdown rendering pipeline.
- `src/rest/`, `src/graphql/`, `src/webhooks/`, `src/search/` — feature-specific implementations.
- `data/variables/`, `data/features/`, `data/reusables/` — shared values, feature flags, and reusable snippets.
- `assets/` — images and static assets.
- `contributing/` — contributor-facing documentation.
- `.github/workflows/` — CI, linting, content pipelines, synchronization, and deployment automation.
- `config/` — Kubernetes and deployment configuration.

For a normal page request, the flow is roughly: route matches in `src/pages/` → Express middleware builds context → a Markdown file is selected from `content/` → version, language, and data are resolved → `src/content-render/` renders it → a subject layout and components display it.

A practical mental model is to inspect `src/pages/index.tsx`, `src/landings/pages/home.tsx`, and [`content/index.md`](file:///workspaces/docs/DavidStevensonVtex/docs/content/index.md) for the homepage, then choose a subject with its own `README.md` for a focused area. Local development starts with `npm run dev`; most feature folders also contain nearby `tests/` directories and README guidance.

## @DavidStevensonVtex

In /package.json, which scripts look relevant for validating a change, and what command does each run?

## Copilot

| Script | Runs |
|---|---|
| `npm run lint` | `eslint '**/*.{ts,tsx}'` |
| `npm run prettier-check` | `prettier -c "**/*.{ts,tsx,scss,yml,yaml}"` |
| `npm run tsc` | `tsc --noEmit` |
| `npm run lint-content` | `tsx src/content-linter/scripts/lint-content.ts` |
| `npm test -- <path>` | Runs Vitest for a specific test file or directory |
| `npm run test:fixtures` | Runs fixture tests with fixture and translation environment variables |
| `npm run fixture-test -- <path>` | Runs a fixture-root test target, defaulting to `src/fixtures/tests/` |
| `npm run test:landings` | Runs landing-page tests using fixture content |
| `npm run test:article-api` | Runs Article API tests with restricted Vitest workers |
| `npm run test:languages` | Runs language tests against Elasticsearch |
| `npm run test:search` | Runs search tests against Elasticsearch |
| `npm run build` | `next build --webpack` |
| `npm run playwright-test` | Runs Playwright end-to-end tests in Chrome |

For a Markdown-only change, start with `npm run lint-content -- --paths <file-path>`. For code changes, use `npm run tsc`, `npm run lint`, `npm run prettier-check`, and targeted tests from `npm test -- <path>`.
