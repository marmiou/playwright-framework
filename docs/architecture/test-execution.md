# Test Execution

## Purpose

This document describes how the standalone Playwright and TypeScript framework is configured, executed and reported. It covers local and CI execution, test selection, parallelism, configuration and execution evidence.

## Execution model

Playwright Test runs the browser tests discovered under `tests/`. The current repository contains browser UI smoke tests under `tests/web/`. Additional test areas should be introduced when there is executable coverage to support them.

Execution is controlled by `playwright.config.ts` and the scripts in `package.json`. Local and CI runs should use the same configuration wherever practical.

## Environments

Tests may run locally, in CI, or against an agreed target test environment. Environment-specific values should be supplied through environment variables or approved configuration. Never commit secrets or expose credentials in logs or reports.

## Test selection

During development, prefer targeted execution. Broader regression execution belongs in CI or other agreed verification stages. Common Playwright selectors include a test file, directory, title pattern or project.

Examples:

```bash
yarn test
yarn playwright test tests/web
yarn playwright test --list
yarn playwright test --grep "test title"
yarn test:debug
yarn test:chromium
```

The supported project names and package scripts are defined by the current Playwright configuration and `package.json`.

## Parallel execution

Playwright supports parallel execution. Configure worker count according to available resources, environment capacity, test-data isolation and external dependency limits.

Tests must not depend on execution order or shared mutable state. If a test cannot safely run in parallel, document the constraint and choose an explicit execution strategy. Reducing parallelism can help diagnose concurrency problems, but must not conceal isolation defects.

## Configuration

The root `playwright.config.ts` controls test discovery, browser projects, retries, workers, reporters and diagnostics. The current projects are Chromium, Firefox and WebKit.

Retries and timeouts must be deliberate and evidence-based. They must not be used to hide unstable tests or application defects. Review configuration changes and verify their effect in both local and CI execution.

## Reporting and evidence

The current configuration produces:

- Playwright HTML reports.
- Allure result files.
- Traces retained on failure.
- Screenshots captured on failure.
- Test outcome and error details in Playwright output.

CI uploads the HTML report and Allure results as workflow artifacts, including after failed runs when files are available. Generated reports and result directories are not source files and should not be committed.

Execution results must accurately represent passed, failed, skipped and interrupted tests. A skipped test is not a passing test, and an incomplete execution must not be reported as successful.

## CI execution

The workflow at `.github/workflows/playwright.yml` runs on pull requests to `main`, pushes to `main`, and manual dispatch. It installs dependencies, runs lint and type checking, installs Playwright browsers and executes the configured test suite.

The workflow uploads the HTML report and Allure results as artifacts. The current workflow does not publish an Allure site or run generic QE evaluation validators; those responsibilities are outside this repository's scope.

## Related files

- `overview.md`
- `../../.github/workflows/playwright.yml`
- `../../playwright.config.ts`
- `../../package.json`
