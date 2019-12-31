# Development

## Installation

```
yarn install
```

## Running in development mode

```
yarn serve
```

## Building for production 

```
yarn build
```

## Running Tests

To run all tests:

```bash
yarn test
```

To run all unit tests:

```bash
yarn test unit
```

To run all e2e tests:

```bash
yarn test e2e
```

To run a special test file:

```bash
yarn test tests/xx.spec.ts
```

You can set environment variable `PUPPETEER_HEADLESS=false` to launch puppeteer in headful mode when running tests.

