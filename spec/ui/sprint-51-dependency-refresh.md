# Sprint 51 — Debugger dependency refresh

Status: Implemented

## Goal

Update the web router, build tools and test runner while preserving how users load, step through and replay programs. Keep the published packages compatible with existing consumers.

## What Works After This Sprint

- The web app uses React Router 7.18.8 and Vite 6.4.6. Vitest 4.1.12 uses Vite 7.3.8. Both Vite versions have their own compatible build dependencies.
- The workspace and the trace package use the same test runner. Tests still exercise the real Typeberry and Ananas interpreters.
- Playwright 1.66.1 supports the Ubuntu 26.04 runner used for browser tests.
- No published package needs a version bump for this change.

## Prior Sprint Dependencies

- Sprint 46 established the build, test and changeset checks.
- Sprint 47 established trace replay and pending edit behavior.

## Acceptance Criteria

- A clean install on Node 22 succeeds using the committed lockfile. The npm audit reports no findings at verification time.
- Playwright can install Chromium and its system dependencies on Ubuntu 26.04 before starting the browser suite.
- Both the Node and browser test suites run. Loading an example and stepping a program updates the instruction pointer and registers as before.
- Recorded host calls remain in order during replay. Switching between formatted and raw trace views preserves the trace.
- CI recognizes the change without scheduling an unnecessary package release.

## Verify

Run `npm ci`, `npm audit`, `npm run build`, `npm run lint` and `npm test`. On the Ubuntu runner, run `npx playwright install chromium --with-deps` and `npm run test:e2e`. Check the release plan with `npx changeset status`.
