# Playwright Test Framework: SauceDemo + Mock API

A production-style end-to-end and API test framework built with Playwright and
TypeScript. It covers a full e-commerce flow against SauceDemo plus a bundled
mock API, all wired up with CI.

## What it is

A Playwright and TypeScript framework I extended from a starter project while
learning test automation. I investigated flaky tests by repeating them, fixed a
race condition and an outdated locator, and connected a shared login fixture
across three test suites.

## The 103 tests

- 88 UI tests against SauceDemo
  - Login: 14
  - Products: 24
  - Cart: 23
  - Checkout: 27
- 15 API tests against a bundled zero-dependency Node mock API (port 3100)

## Tech stack

- Playwright (TypeScript)
- Page Object Model: LoginPage, InventoryPage, ProductDetailPage, CartPage, CheckoutPage
- Custom fixtures (e.g. loggedInPage) and external test data files
- Bundled Node mock API started automatically via Playwright's webServer
- GitHub Actions CI on Node 24
- cross-env for cross-platform npm scripts

## How to run

    npm install
    npx playwright install
    npm test

Open the HTML report after a run:

    npx playwright show-report

## Useful commands

- `npm run test:ui` runs the 88 UI tests.
- `npm run test:api` runs the 15 API tests (the mock API auto-starts).
- `npm run test:headed` runs with a visible browser.
- `npm run report` opens the last HTML report.

## Layout

- `page-objects/` Page Object Model classes (getByTestId / getByRole).
- `tests/ui/` UI suites: login, products, cart, checkout.
- `tests/api/` API suite against the bundled mock.
- `mock-api/server.mjs` the bundled mock REST API.
- `data/` external test data.
- `fixtures/` custom Playwright fixtures.

## CI

GitHub Actions runs the full suite on every push to `main` and every pull request:
checkout, setup-node (Node 24), `npm ci`, `npx playwright install --with-deps`,
the test run, then it uploads the HTML report as an artifact.

## What it demonstrates

- The Page Object Model for readable, maintainable tests
- Resilient locators (getByRole, getByTestId) and auto-waiting assertions
- Deterministic API testing without external dependencies
- A real CI pipeline with traces on first retry and screenshots on failure
