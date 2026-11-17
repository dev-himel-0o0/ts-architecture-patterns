# ts-architecture-patterns

[![CI Verification](https://github.com/dev-himel-0o0/ts-architecture-patterns/actions/workflows/ci.yml/badge.svg)](https://github.com/dev-himel-0o0/ts-architecture-patterns/actions/workflows/ci.yml)
[![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js 26](https://img.shields.io/badge/Node.js-26%20LTS-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-0-22C55E)](./package.json)

**Strict, zero-dependency TypeScript primitives for modeling success, failure, and asynchronous state without exceptions or impossible states.**

![Terminal preview of the full verification pipeline passing](./docs/assets/preview.svg)

_`npm run verify` runs formatting, linting, strict type checking, runtime and type-level tests, and the production build._

## Overview

`ts-architecture-patterns` is a compact reference implementation of strict
TypeScript system design. It shows how discriminated unions, type predicates,
and hardened compiler settings can make failure and async state explicit at
compile time, then proves those guarantees with tests and a CI quality gate.

The project currently ships one focused module: `Result<T, E>` and
`AsyncState<T, E>` in [`src/primitives/result.ts`](./src/primitives/result.ts).
It has no runtime dependencies, uses native ESM, and builds to JavaScript plus
declaration files.

> **Project status (v0.1.0):** early stage. The primitives module is implemented
> and tested. Boundary type guards, constrained generics, mapped types, and
> polymorphic adapters are planned but **not implemented yet** — see the
> [roadmap](#roadmap).

## Tech Stack

| Layer        | Technology                                                                              | Role                                                                   |
| :----------- | :-------------------------------------------------------------------------------------- | :--------------------------------------------------------------------- |
| Language     | [TypeScript 5.9](https://www.typescriptlang.org/)                                       | Compile-time contracts, discriminated unions, type-level tests         |
| Runtime      | [Node.js 26 LTS](https://nodejs.org/) with native ESM                                   | `"type": "module"` package with `NodeNext` resolution                  |
| Testing      | [Vitest 3](https://vitest.dev/)                                                         | Fast unit tests plus compile-time assertions through `expectTypeOf`    |
| Linting      | [ESLint 10](https://eslint.org/) + [typescript-eslint 8](https://typescript-eslint.io/) | Type-aware strict and stylistic rules, with `no-explicit-any` enforced |
| Formatting   | [Prettier 3](https://prettier.io/)                                                      | Deterministic, conflict-free source formatting                         |
| CI           | [GitHub Actions](https://github.com/dev-himel-0o0/ts-architecture-patterns/actions)     | Reproducible verification on every push and pull request               |
| Runtime deps | **None**                                                                                | All shipped code is plain TypeScript compiled to ESM                   |

## Key Features

- **Explicit error channels, no thrown exceptions.** `Result<T, E>` forces
  callers to inspect success and failure branches before reading a value.
- **Impossible async states are unrepresentable.** `AsyncState<T, E>` uses one
  `status` discriminant, so `loading` can never also carry `data` or `error`.
- **Type-safe transformations.** `mapResult` changes only the success value
  while preserving the original error type.
- **Compile-time and runtime verification.** The suite pairs runtime assertions
  with `expectTypeOf` checks for narrowing and generic inference, so behavioral
  regressions and type-level API drift fail the build.
- **Hardened compiler configuration.** `strict`,
  `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`,
  `noImplicitReturns`, and `verbatimModuleSyntax` are enabled.
- **Zero runtime dependencies.** The published surface is small, auditable,
  and free of supply-chain weight.
- **Publish-ready ESM output.** The build emits JavaScript, type declarations,
  declaration maps, and source maps into `dist/`.
- **One-command quality gate.** `npm run verify` runs the same checks locally
  that CI runs on every pull request.

## API Reference

All exports are available from the package barrel
([`src/index.ts`](./src/index.ts)).

| Export                         | Kind      | Description                                                     |
| :----------------------------- | :-------- | :-------------------------------------------------------------- |
| `Result<T, E = Error>`         | Type      | Discriminated union of `Success<T>` and `Failure<E>`            |
| `Success<T>`                   | Type      | `{ readonly ok: true; readonly value: T }`                      |
| `Failure<E>`                   | Type      | `{ readonly ok: false; readonly error: E }`                     |
| `AsyncState<T, E = Error>`     | Type      | Deterministic `idle \| loading \| success \| error` state union |
| `ok(value)`                    | Function  | Creates a successful `Result`                                   |
| `err(error)`                   | Function  | Creates a failed `Result` without throwing                      |
| `isOk(result)`                 | Predicate | Narrows a `Result` to `Success<T>`                              |
| `isErr(result)`                | Predicate | Narrows a `Result` to `Failure<E>`                              |
| `unwrapOr(result, fallback)`   | Function  | Returns the success value or a fallback                         |
| `mapResult(result, transform)` | Function  | Maps the success value and leaves failures untouched            |
| `PACKAGE_VERSION`              | Constant  | Current package version (`0.1.0`)                               |

### Usage

The package is not published to npm yet. Run `npm run build`, then import from
`dist/index.js`, or import the TypeScript barrel directly during development.

```ts
import {
  err,
  isOk,
  mapResult,
  ok,
  unwrapOr,
  type Result,
} from './src/index.js';

type FetchError = 'TIMEOUT' | 'UNAUTHORIZED';

function fetchUser(id: string): Result<{ id: string }, FetchError> {
  if (id.length === 0) return err('UNAUTHORIZED');
  return ok({ id });
}

const result = fetchUser('42');

if (isOk(result)) {
  console.log(result.value.id); // string — safely narrowed
}

const label = mapResult(fetchUser('42'), (user) => `user:${user.id}`);
const display = unwrapOr(label, 'anonymous'); // 'user:42'
```

Modeling a request lifecycle with `AsyncState`:

```ts
import type { AsyncState } from './src/index.js';

type UsersState = AsyncState<string[]>;

function render(state: UsersState): string {
  switch (state.status) {
    case 'idle':
      return 'Nothing loaded yet';
    case 'loading':
      return 'Loading…';
    case 'success':
      return `${state.data.length} users`;
    case 'error':
      return state.error.message;
  }
}
```

Because every variant is handled, TypeScript accepts the function under
`noImplicitReturns` and `noFallthroughCasesInSwitch`. Adding a new state to the
union turns this switch into a compile-time error until it is handled.

## Dependencies

The package has **zero runtime dependencies**. Everything below is a direct
development dependency declared in [`package.json`](./package.json); transitive
packages are pinned by `package-lock.json` and reproduced with `npm ci`.

| Package                  | Declared version | Purpose                                                                         |
| :----------------------- | :--------------- | :------------------------------------------------------------------------------ |
| `@eslint/js`             | `^10.0.0`        | ESLint's recommended core JavaScript rules                                      |
| `@types/node`            | `^26.0.0`        | Type definitions for the Node.js 26 runtime                                     |
| `eslint`                 | `^10.14.0`       | Lint runner and configuration host                                              |
| `eslint-config-prettier` | `^10.1.8`        | Disables ESLint rules that conflict with Prettier                               |
| `prettier`               | `^3.6.0`         | Code formatter used by `format` and `format:check`                              |
| `tsx`                    | `^4.19.0`        | On-demand TypeScript execution for ad-hoc scripts (not used by current scripts) |
| `typescript`             | `^5.8.0`         | Compiler and type checker                                                       |
| `typescript-eslint`      | `^8.40.0`        | Type-aware ESLint parser, plugin, and strict rule presets                       |
| `vitest`                 | `^3.1.0`         | Test runner with type-checking and `expectTypeOf` support                       |

Resolved versions at the time of writing include TypeScript `5.9.3`,
ESLint `10.14.0`, and Vitest `3.2.7`.

## Getting Started

### Prerequisites

- **Node.js 26 or newer** (the package declares `"node": ">=26.0.0"`)
- **npm** (bundled with Node.js)

```bash
node --version # should print v26.x or newer
```

### Run locally, step by step

1. **Clone the repository**

   ```bash
   git clone https://github.com/dev-himel-0o0/ts-architecture-patterns.git
   cd ts-architecture-patterns
   ```

2. **Install the locked dependency tree**

   ```bash
   npm ci
   ```

3. **Run the complete verification pipeline**

   ```bash
   npm run verify
   ```

   This runs Prettier, ESLint, `tsc --noEmit`, Vitest with type checking, and
   the production build. A healthy checkout reports `4 tests` passing and
   `0` type errors.

4. **Build the publishable output** (optional, also covered by step 3)

   ```bash
   npm run build
   ```

   JavaScript, `.d.ts` files, declaration maps, and source maps are written to
   `dist/`.

### Available scripts

| Command                | What it does                                                      |
| :--------------------- | :---------------------------------------------------------------- |
| `npm run verify`       | Full quality gate: format check → lint → typecheck → test → build |
| `npm run typecheck`    | Strict TypeScript check with no emit                              |
| `npm test`             | Run all tests once with Vitest type checking                      |
| `npm run test:watch`   | Re-run tests in watch mode                                        |
| `npm run lint`         | Run ESLint across the repository                                  |
| `npm run lint:fix`     | Apply safe ESLint autofixes                                       |
| `npm run format`       | Format supported files with Prettier                              |
| `npm run format:check` | Verify formatting without writing changes                         |
| `npm run build`        | Compile `src/` to `dist/` with declarations and source maps       |

## Project Structure

```text
ts-architecture-patterns/
├── .github/
│   └── workflows/ci.yml        # Node 26 CI verification pipeline
├── docs/
│   └── assets/preview.svg      # README verification preview
├── src/
│   ├── index.ts                # Public barrel export
│   └── primitives/
│       └── result.ts           # Result<T, E> and AsyncState<T, E>
├── tests/
│   └── result.test.ts          # Runtime + compile-time assertions
├── eslint.config.mjs           # Type-aware strict ESLint configuration
├── tsconfig.json               # Strict development/typecheck configuration
├── tsconfig.build.json         # Emit configuration for dist/
└── package.json
```

## Challenges Faced

- **Preserving the error type through transformations.** `mapResult` must change
  only the success branch while returning the exact original failure. The
  signature `Result<T, E> → Result<U, E>` keeps the error channel intact
  instead of widening it to a union or `unknown`.
- **Making async state deterministic.** Parallel flags such as `isLoading`,
  `data`, and `error` allow contradictory combinations. Collapsing them into a
  single `status`-discriminated union required designing each variant so that
  only meaningful payloads exist, and then verifying narrowing behavior in
  tests.
- **Testing types as well as behavior.** Runtime assertions cannot prove that an
  API's inferred types are correct. The suite combines `expect` with
  `expectTypeOf` so a refactor that changes `Result` or `AsyncState` inference
  fails CI even if runtime behavior still looks correct.
- **Keeping ergonomics under strict flags.** `exactOptionalPropertyTypes`,
  `noUncheckedIndexedAccess`, and `verbatimModuleSyntax` catch subtle bugs but
  also constrain API design. The primitives use required, readonly fields per
  variant and explicit `.js` import extensions to stay precise without casts or
  `any`.
- **Separating type checking from emission.** The project needs a no-emit
  configuration for tests and linting plus a clean build configuration for
  `dist/`. Keeping `rootDir`, declaration maps, and source maps correct across
  both required a dedicated `tsconfig.build.json`.
- **Building without a utility library.** The zero-dependency goal meant
  implementing and validating the helpers directly rather than pulling in
  `fp-ts`, `neverthrow`, or similar packages.

## Why These Technologies?

- **TypeScript** is the product, not an implementation detail. The value of this
  repository comes from compile-time guarantees, so the strictest practical
  compiler settings are enabled from the start.
- **Node.js 26 with native ESM** provides a modern, stable runtime baseline and
  removes the need for a bundler. `NodeNext` resolution keeps imports explicit
  and future-proof.
- **Vitest** runs TypeScript ESM directly, supports fast watch mode, and offers
  `--typecheck` with `expectTypeOf`. That allows runtime and type-level tests to
  live in one suite instead of adding a separate type-testing tool.
- **ESLint 10 + typescript-eslint** adds type-aware rules that TypeScript alone
  does not enforce, including a hard ban on `any`. The strict and stylistic
  presets keep the codebase consistent without hand-tuning dozens of rules.
- **Prettier** removes formatting debates and guarantees that CI rejects
  inconsistent code before review.
- **GitHub Actions** makes the verification chain reproducible on the exact
  Node version the package requires. The same `npm run verify` command works
  locally and in CI.
- **No runtime dependencies** keeps install size, audit surface, and behavioral
  risk near zero — appropriate for a primitives package that other systems may
  depend on.

## Problems Solved

- **Exceptions hide failure in function signatures.** A throwing function
  declares only its success type. `Result` makes failure a first-class value
  that must be narrowed before use.
- **Boolean state soups allow invalid UI and server states.** `AsyncState`
  makes loading, success, and error mutually exclusive by construction.
- **Error context is easily lost during success-only transforms.** `mapResult`
  preserves `E` while mapping `T`, so callers retain domain-specific errors.
- **Dynamic indexing silently yields `undefined`.** `noUncheckedIndexedAccess`
  pushes those cases into the type system instead of production crashes.
- **API type contracts drift silently.** Compile-time assertions in the test
  suite fail when public inference changes unexpectedly.
- **Strict setup is hard to copy correctly.** This repository provides a small,
  working baseline — compiler flags, lint presets, tests, build, and CI — that
  can be reused in new TypeScript projects.

## Roadmap

The following modules were part of the original architecture plan and are
**not present in v0.1.0**. They are tracked here to keep the README honest about
what exists today.

| Planned module                | Directory           | Intended pattern                                                         | Status  |
| :---------------------------- | :------------------ | :----------------------------------------------------------------------- | :------ |
| Boundary type guards          | `src/narrowing/`    | Runtime predicates for validating untrusted `unknown` payloads           | Planned |
| Constrained generics          | `src/generics/`     | Type-safe event buses and key-constrained selectors                      | Planned |
| Mapped & conditional types    | `src/mapped-types/` | Compile-time transformations such as `DeepReadonly<T>`                   | Planned |
| Polymorphic adapters (OOP)    | `src/oop-adapters/` | Abstract contracts and dependency inversion for swappable infrastructure | Planned |
| Architecture decision records | `docs/adr/`         | Short memos documenting type-system trade-offs                           | Planned |

## Links

| Resource             | Link                                                                                                           |
| :------------------- | :------------------------------------------------------------------------------------------------------------- |
| Source code          | [github.com/dev-himel-0o0/ts-architecture-patterns](https://github.com/dev-himel-0o0/ts-architecture-patterns) |
| Issues & requests    | [GitHub Issues](https://github.com/dev-himel-0o0/ts-architecture-patterns/issues)                              |
| CI pipeline          | [GitHub Actions](https://github.com/dev-himel-0o0/ts-architecture-patterns/actions)                            |
| Source documentation | JSDoc comments in [`src/primitives/result.ts`](./src/primitives/result.ts)                                     |
| API reference        | [This README](#api-reference)                                                                                  |
| Live project         | Not available yet — this is a library package with no hosted demo                                              |
| npm package          | Not published yet                                                                                              |

**Live project URL:** there is no deployed application or hosted demo for
v0.1.0. The CI workflow above is the live verification surface; this section
should be updated when a demo or npm release exists.

## License

MIT © Shahadat Himel. See the `license` field in
[`package.json`](./package.json).
