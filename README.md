# Playwright Automation

End-to-end test automation framework built with [Playwright](https://playwright.dev/).

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm

## Setup

Install dependencies and Playwright browsers:

```bash
npm install
npx playwright install
```

## Running Tests

Run all tests:

```bash
npx playwright test
```

Run tests in headed mode (visible browser):

```bash
npx playwright test --headed
```

Run a specific test file:

```bash
npx playwright test tests/example.spec.ts
```

View the HTML test report after a run:

```bash
npx playwright show-report
```

## Project Structure

```
playwright-automation/
├── tests/
│   └── example.spec.ts   # Sample tests against playwright.dev
├── playwright.config.ts  # Playwright configuration
├── package.json
└── .gitignore
```

## Configuration

`playwright.config.ts` highlights:

- **Browser**: Chromium (Desktop Chrome) — Firefox and WebKit configs are available, commented out
- **Parallelism**: Tests run fully in parallel locally; single worker on CI
- **Retries**: 0 locally, 2 on CI
- **Reporter**: HTML report written to `playwright-report/`
- **Tracing**: Collected on first retry of a failed test

## Current Tests

| File | Tests |
|---|---|
| `tests/example.spec.ts` | `has title` — verifies playwright.dev page title |
| | `get started link` — clicks "Get started" and checks the Installation heading |

## CI

Set the `CI` environment variable to enable CI-specific behaviour (single worker, 2 retries, `forbidOnly`):

```bash
CI=true npx playwright test
```
