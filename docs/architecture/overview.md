# Playwright Framework Architecture

## Purpose

This repository owns browser automation and Playwright Test execution. It is intentionally independent of reusable AI Quality Engineering skills and the audit framework.

## Current implementation

The migrated source currently provides Playwright Test configuration with Chromium, Firefox and WebKit projects, TypeScript strict mode, ESLint configuration, HTML and Allure reporters, and a small public Playwright documentation smoke suite.

There are no application-specific page objects, API clients or custom fixtures in the source snapshot being migrated. Those should be added when concrete application coverage requires them, not created as empty abstractions.

## Boundaries

- `tests/web/`: executable browser scenarios and assertions.
- `src/web/`: reserved for reusable browser-facing abstractions when introduced.
- `tests/api/` and `src/api/`: may be introduced for API automation with clear ownership.
- `src/fixtures/`: only reusable Playwright fixtures with a real lifecycle purpose.
- `src/shared/`: only genuinely shared configuration, data or utilities.

The web UI and API layers must not depend on each other's implementation. Tests may compose them when a scenario requires it.

## External quality-engineering systems

- Generic QE skills, agent prompts and evaluation datasets belong in [ai-quality-engineering](https://github.com/marmiou/ai-quality-engineering).
- Independent Maker–Checker audit logic, evidence/provenance validation and audit reporting belong in [marmiou-audit-qe-framework](https://github.com/marmiou/marmiou-audit-qe-framework).

Integration should use documented contracts and generated test/evaluation results. This repository must not import implementation details from either repository.

## Design rules

1. Keep test intent in test files and reusable technical interactions in focused helpers.
2. Prefer Playwright fixtures for lifecycle and dependency setup, not business assertions.
3. Keep configuration and secrets outside source code.
4. Avoid arbitrary waits, brittle selectors and retries that hide product or automation defects.
5. Record significant structural changes as architecture decisions.
6. Report only checks that were actually executed.
