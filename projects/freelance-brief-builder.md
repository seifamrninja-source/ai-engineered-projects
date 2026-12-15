# Freelance Brief Builder

**Repository:** https://github.com/seifamrninja-source/codeg-freelance-brief-builder  
**Current visibility:** Private  
**Release status:** Changes merged to `master`; public release not yet completed.

## What it does

A browser-only tool for capturing freelance project requirements, saving a draft in browser local storage, and exporting the current form as JSON or Markdown.

## Main components

- `index.html` — form structure and accessible controls.
- `styles.css` — responsive layout.
- `src/app.js` — DOM events, local-storage lifecycle, form submission, and downloads.
- `src/brief-logic.js` — pure required-field validation and Markdown generation.
- `tests/brief.test.js` — Node.js unit tests.
- `e2e/brief-builder.spec.js` — Playwright Chromium browser tests.
- `.github/workflows/ci.yml` — automated CI.

## Verified evidence

- Node.js unit-test step passed in GitHub Actions.
- JavaScript syntax checks passed.
- Playwright Chromium browser suite passed: 9 tests.
- Post-merge CI run passed: https://github.com/seifamrninja-source/codeg-freelance-brief-builder/actions/runs/49427266165
- The improvements were merged through PR #1.

## Limitations

- No backend, user accounts, or cross-device synchronization.
- Local storage is not encrypted and must not contain sensitive client data.
- Automated browser coverage currently targets Chromium; visual review in real desktop and mobile browsers remains recommended.

## AI assistance

The project was developed with AI assistance. Its repository README states this explicitly. Do not present this as a project implemented entirely without AI.
