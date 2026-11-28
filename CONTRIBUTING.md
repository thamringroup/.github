# Contributing to Thamrin Group Repositories

Thank you for contributing to Thamrin Group repositories. This guide outlines the default engineering, CI, and pull request conventions shared across our public GitHub repositories.

## 1. Proposing a New Web Application

Before requesting a new repository, use the [New Web App Proposal](.github/ISSUE_TEMPLATE/new-web-app.yml) issue template to evaluate whether the requirement can already be handled by an existing BI dashboard or portal, and document the business justification and planned data storage.

## 2. Package Manager & Code Quality

- **`pnpm` only:** Use `pnpm` (`pnpm install --frozen-lockfile`) for JavaScript/TypeScript repositories. Do not commit `package-lock.json` or `yarn.lock`.
- **Biome:** Use Biome (`pnpm lint` running `biome check .`) for linting and formatting with 0 errors.
- **Local verification before opening a PR:**
  ```bash
  pnpm typecheck && pnpm lint && pnpm test && pnpm build
  ```

## 3. Reusable Web CI

Repositories can call the shared [`web-ci.yml`](.github/workflows/web-ci.yml) workflow from `.github/workflows/ci.yml`:

```yaml
jobs:
  ci:
    uses: thamringroup/.github/.github/workflows/web-ci.yml@main
```

- All required checks (`typecheck`, `lint`, `test`, `build`, and `docker` when enabled) must pass cleanly—do not use `continue-on-error: true` to mask failing checks.
- Web services should include a multi-stage `Dockerfile` running as a non-root user with an HTTP healthcheck endpoint.

## 4. Git & Security Hygiene

- Always branch from an up-to-date `main` branch (e.g. `feat/<short-name>`, `fix/<short-name>`). Never push directly to `main`.
- Keep commits focused and clean—avoid committing build artifacts, archives, or IDE directories.
- **Never commit** `.env` files, API keys, passwords, certificates, or real customer/production data.
