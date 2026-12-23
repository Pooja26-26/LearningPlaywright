# Learning Playwright with TypeScript

A beginner-friendly Playwright test suite written in TypeScript. The tests
validate the Playwright website and demonstrate common Playwright actions and
assertions.

## Prerequisites

- Node.js 20 or later
- npm

## Setup

Install the project dependencies:

```bash
npm ci
```

Install the Chromium browser used by the test project:

```bash
npx playwright install chromium
```

On Linux, install the browser dependencies as well:

```bash
npx playwright install --with-deps chromium
```

## Run the tests

Run the complete test suite:

```bash
npx playwright test
```

Run the tests in headed mode:

```bash
npx playwright test --headed
```

Run a specific test file:

```bash
npx playwright test tests/01_example.spec.ts
```

Open the HTML report after a test run:

```bash
npx playwright show-report
```

## Project structure

```text
.
├── .github/workflows/playwright.yml  # GitHub Actions CI workflow
├── tests/
│   └── 01_example.spec.ts            # Example Playwright tests
├── playwright.config.ts              # Test configuration
├── package.json                      # Project dependencies
└── package-lock.json                 # Locked dependency versions
```

## Configuration

The test suite is configured in `playwright.config.ts`:

- Tests are discovered from the `tests` directory.
- Tests run in parallel.
- The Chromium desktop project is enabled.
- CI runs use one worker and retry failures twice.
- Traces are captured on the first retry.
- Test results use the HTML reporter.

The GitHub Actions workflow installs dependencies and browsers, runs the tests,
and uploads the generated HTML report as a build artifact.
