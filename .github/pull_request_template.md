## Summary

<!-- What does this PR change, and why? One or two sentences. -->

## Type of change

- [ ] Test (new or updated Playwright tests / page objects)
- [ ] Fix (broken test, flaky test, or bug in the framework)
- [ ] CI (GitHub Actions or CircleCI)
- [ ] Docker (Dockerfile or docker-compose)
- [ ] Dependencies (npm packages, Playwright version)
- [ ] Docs
- [ ] Chore (config, formatting, tooling)

## Changes

<!-- Bullet list of the notable changes, grouped by file or area. -->

-

## How it was tested

<!-- Tick what you actually ran. Paste key results (e.g. "9 passed") where useful. -->

- [ ] `npm run eslint-check-only`
- [ ] `npx prettier --check .`
- [ ] `npx tsc --noEmit`
- [ ] `npx playwright test` locally
- [ ] `docker compose run --rm --build playwright-tests`
- [ ] CI green (GitHub Actions and CircleCI)

## Checklist

- [ ] New or changed test settings are added to `.env.example`, the GitHub repository
      variables, and CircleCI's project environment variables
- [ ] If the Playwright version changed, the `Dockerfile` base image
      (`mcr.microsoft.com/playwright:vX.Y.Z-jammy`) matches `@playwright/test` in `package-lock.json`
- [ ] If the Node version changed, `.nvmrc`, `package.json` `engines`, and the CircleCI image agree
- [ ] README updated if setup or usage changed
- [ ] No secrets or `.env` values committed

## Related issues

<!-- e.g. Closes #123. Delete if none. -->
