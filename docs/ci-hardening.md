# CI Hardening

This document describes the CI controls implemented by this repository and the repository settings that should protect its default branch.

## CI workflow

The `.github/workflows/playwright.yml` workflow runs for:

- Pull requests targeting `main`.
- Pushes to `main`.
- Manual workflow dispatch.

It exposes three jobs with an intentional dependency order:

1. **Lint** and **Typecheck** run independently and in parallel.
2. **Playwright tests** starts only after both Lint and Typecheck succeed.

This keeps the checks separately visible in GitHub while avoiding browser installation and test execution when basic quality checks already fail. GitHub reports separate status checks named **Lint**, **Typecheck**, and **Playwright tests**.

Each job has its own timeout. Dependency installation has a 10-minute step timeout, browser installation has a 15-minute step timeout, and Playwright test execution has a 30-minute step timeout. The Playwright test job has a 45-minute overall timeout so report uploads can still run after test execution.

## Reliability and concurrency

The workflow cancels superseded runs for the same workflow and Git ref. This prevents older commits on the same branch from continuing to consume runner capacity after a newer run starts.

Job-level and step-level timeouts limit stuck installs, browser setup, and test execution. Adjust these limits only when observed CI durations justify it.

## Artifacts

The Playwright test job attempts to upload the Playwright HTML report and Allure result files even when the tests fail, provided the corresponding files exist.

- HTML report artifact retention: 7 days.
- Allure results artifact retention: 14 days.

The workflow uploads Allure result data; it does not generate or deploy a hosted Allure report.

## Action and dependency maintenance

Third-party GitHub Actions in the workflow are pinned to immutable commit SHAs, with release tags recorded in comments. The local composite setup action also pins `actions/setup-node` to an immutable SHA. Dependabot is configured for weekly GitHub Actions and npm dependency updates.

Review dependency and action updates before merging. Keep the Yarn lockfile in sync with `package.json` and preserve immutable installation in CI.

## Caching

No additional dependency or browser cache is introduced by this hardening change. The workflow currently favors reproducible immutable installs; caching should be added only after CI timings show a meaningful bottleneck and the cache key/invalidation strategy can be validated. In particular, avoid introducing a large or frequently invalidated browser cache without evidence that it improves end-to-end runtime.

## Permissions

The workflow uses read-only repository contents permissions. Do not add write permissions at workflow scope unless a concrete workflow requirement needs them. If future jobs publish reports or modify repository content, grant the minimum required permission only to those jobs.

## Protecting the default branch

Configure a GitHub ruleset or branch-protection rule for `main` to require pull requests and successful CI checks before merging. Require all three checks:

- **Lint**
- **Typecheck**
- **Playwright tests**

The repository's actual branch-protection state must be verified in GitHub Settings; this document does not claim that protection is already enabled.

Consider also blocking force pushes and branch deletion.

## Scope boundaries

This repository's CI owns Playwright framework validation and execution. Generic QE skill checks, evaluation datasets, AI-agent evaluation and independent audit/result-integrity checks belong in the companion repositories:

- [AI Quality Engineering](https://github.com/marmiou/ai-quality-engineering)
- [Audit QE Framework](https://github.com/marmiou/marmiou-audit-qe-framework)

Do not reintroduce combined workflow dependencies on those repositories. Any future integration should use explicit, documented result contracts.
