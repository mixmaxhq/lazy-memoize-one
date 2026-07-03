# lazy-memoize-one — repo card

> A map, not a manual. Keep it ~1 screen; point to detail, don't inline it.

## What it is

Tiny public npm package (`lazy-memoize-one`) wrapping `memoize-one` for async functions that must be read synchronously (e.g. in a render path): the memoized function returns `undefined` until the latest invocation's promise resolves, then returns the cached value for same-argument calls; an optional trailing `ready` callback fires only if that invocation is still the latest (stale invocations never call back). Dormant — single release (v1.0.0, 2018-era deps) and no in-org consumers.

## serves

role: sync-reading memoization of async functions (latest-invocation-wins) built on memoize-one
referenced-by: []

## Code map

- Entire implementation (anonymous default export `(resultFn, isEqual)`) -> src/index.js
- Tests -> test/test.js
- CI/publish pipeline -> Jenkinsfile

## Conventions

- npm (package-lock.json); plain CommonJS, no build step (`main: src/index.js`); sole runtime dep is `memoize-one`
- Tests: Jest (`npm test`); `prepublishOnly` runs the tests; `npm run ci` = lint + test
- Lint: ESLint (`eslint-config-mixmax`) + Prettier (`@mixmaxhq/prettier-config`)
- CI: Jenkins `npmModulePipeline` (Jenkinsfile); no GitHub Actions
- Published to public npm (MIT); single release v1.0.0

## Run / test

- `npm install`
- `npm test` — jest
- `npm run lint`
- `npm run ci` — lint + test (what Jenkins runs)

## Load the matching domain card

- Cross-cutting library — load the consuming capability's card, not a domain-* for this repo.
