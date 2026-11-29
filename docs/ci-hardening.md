# CI Hardening

This document describes the CI controls currently implemented by this repository and the repository settings that should protect its default branch.

## CI workflow

The `.github/workflows/playwright.yml` workflow runs for:

- Pull requests targeting `main`.
- Pushes to `main`.
- Manual workflow dispatch.

The workflow performs the following checks in order:

1. Checks out the repository.
2. Sets up the Node.js version from `.nvmrc` and activates the pinned Yarn release.
3. Installs dependencies with `yarn install --immutable`.
4. Runs ESLint.
5. Runs TypeScript type checking.
6. Installs the Playwright browsers and their Linux dependencies.
7. Runs the configured Playwright projects.

A failure in a required step fails the job. The workflow currently has one combined quality-and-tests job; it does not yet expose a separate aggregate CI summary check.

## Artifacts

The workflow attempts to upload the Playwright HTML report and Allure result files even when the test job fails, provided the corresponding files exist.

- HTML report artifact retention: 7 days.
- Allure results artifact retention: 14 days.

The current workflow uploads Allure result data; it does not generate or deploy a hosted Allure report.

## Action and dependency maintenance

Third-party GitHub Actions in the workflow are pinned to immutable commit SHAs, with release tags recorded in comments. Dependabot is configured for weekly GitHub Actions and npm dependency updates.

Review dependency and action updates before merging. Keep the Yarn lockfile in sync with `package.json` and preserve immutable installation in CI.

## Permissions and concurrency

The workflow uses read-only repository contents permissions. Its concurrency group cancels superseded runs for the same workflow and Git ref.

Do not add write permissions at workflow scope unless a concrete workflow requirement needs them. If future jobs publish reports or modify repository content, grant the minimum required permission only to those jobs.

## Protecting the default branch

Configure a GitHub ruleset or branch-protection rule for `main` to require pull requests and successful CI checks before merging. Once the workflow check is available, require the **Lint, typecheck and Playwright tests** job.

Consider also blocking force pushes and branch deletion. The repository's actual branch-protection state must be verified in GitHub Settings; this document does not claim that protection is already enabled.

## Scope boundaries

This repository's CI owns Playwright framework validation and execution. Generic QE skill checks, evaluation datasets, AI-agent evaluation and independent audit/result-integrity checks belong in the companion repositories:

- [AI Quality Engineering](https://github.com/marmiou/ai-quality-engineering)
- [Audit QE Framework](https://github.com/marmiou/marmiou-audit-qe-framework)

Do not reintroduce combined workflow dependencies on those repositories. Any future integration should use explicit, documented result contracts.
