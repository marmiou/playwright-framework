# Playwright Framework

A standalone TypeScript and Playwright Test foundation for browser-based UI and API automation.

This repository is being separated from the original combined workspace, [`marmiou/playwright-repo`](https://github.com/marmiou/playwright-repo). The source repository remains unchanged.

## Current implementation status

- Playwright Test with Chromium, Firefox and WebKit projects.
- TypeScript strict type-checking.
- ESLint with TypeScript and Playwright recommended rules.
- HTML and Allure Playwright reporters.
- A small public Playwright documentation smoke test.

The source repository currently contains a minimal executable browser smoke suite. Reusable page objects, API clients, shared fixtures and application-specific test coverage will be introduced only when there is real implementation to migrate; this README does not claim those components already exist.

## Requirements

- Node.js 24.14.0 (see `.nvmrc`)
- Corepack
- Yarn 4.18.1 (pinned in `package.json`)

## Setup

```bash
corepack enable
corepack prepare yarn@4.18.1 --activate
yarn install --immutable
yarn playwright install
```

On Linux, install browser system dependencies with `yarn playwright install --with-deps`.

## Commands

| Command | Purpose |
|---|---|
| `yarn test` | Run the configured Playwright projects |
| `yarn test:headed` | Run with visible browser windows |
| `yarn test:ui` | Open Playwright UI mode |
| `yarn test:debug` | Run in debug mode |
| `yarn test:chromium` | Run Chromium project only |
| `yarn test:firefox` | Run Firefox project only |
| `yarn test:webkit` | Run WebKit project only |
| `yarn typecheck` | Run TypeScript checks |
| `yarn lint` | Run ESLint |
| `yarn test:report` | Open the Playwright HTML report |

## Layout

```text
.
├── tests/web/               # Browser UI tests
├── docs/architecture/       # Framework architecture and execution
├── docs/ci-hardening.md     # CI controls and branch-protection guidance
├── LICENSE
├── eslint.config.mjs
├── package.json
├── playwright.config.ts
├── tsconfig.json
└── yarn.lock
```

## Configuration and security

- Browser projects, retries, reporters and diagnostics are configured in `playwright.config.ts`.
- Environment-specific values should be supplied through environment variables.
- Never commit credentials, tokens, `.env` files or browser authentication state.
- Keep web UI and API test concerns separate. Add shared abstractions only when supported by actual reuse.

## Engineering standards

Playwright and TypeScript automation conventions are documented in [Test Automation Standards](docs/quality-engineering/engineering-practices/test-automation-standards.md). Shared QE principles, governance and workflows are maintained in [AI Quality Engineering](https://github.com/marmiou/ai-quality-engineering).

## Reporting

Playwright HTML output is written to `playwright-report/`; Allure result files are written to `allure-results/`. These are generated artifacts and are excluded from Git.

## Relationship to the other repositories

- [AI Quality Engineering](https://github.com/marmiou/ai-quality-engineering) owns reusable QE skills, specialist agents and evaluation assets.
- [Audit QE Framework](https://github.com/marmiou/marmiou-audit-qe-framework) owns independent audit and result-integrity capabilities.

This repository owns Playwright execution and framework-specific automation. It does not own generic QE skills or the independent audit engine.
