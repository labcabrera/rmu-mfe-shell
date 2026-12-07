# Testing

This document describes how rmu-mfe-shell is verified and how to run its checks. It is intended for developers working on the project.

## Strategy

The project has no automated tests of its own. What is verified here is static: the linter and the type checker, and that the production bundle builds. The HTTP client, the access checks and the components it takes from rmu-react-shared-lib are tested in that library.

Behaviour is checked by hand in the browser, through the gateway of rmu-platform, with the dev server taking the place of the container. The end-to-end tests of rmu-platform (`e2e/` in that project) sign in through the shell and open its remotes.

## Test types

| Type | Scope | Location | Tooling |
| --- | --- | --- | --- |
| Static analysis | Lint rules, including that every visible text is translated | `src/` | ESLint |
| Type check | The whole source, against the types of the shared library | `src/` | TypeScript |
| Unit | Not applicable. The shared library holds the ones of the code the shell reuses. | `src/` of rmu-react-shared-lib | Vitest |
| End to end | Sign-in and navigation across the remotes | `e2e/` of rmu-platform | Playwright |

## Running the tests

| Command | What it runs |
| --- | --- |
| `pnpm run lint` | ESLint over `src`. It must report no errors. |
| `pnpm exec tsc --noEmit` | The type check. |
| `make build` | The production bundle. |

The CI workflow runs the three of them. It also runs `pnpm run test` when that script exists, so tests added later are picked up without changing the workflow.

## Test data

Not applicable. There are no automated tests and no `testdata/` directory. Manual checks use the data of the local stack of rmu-platform.

## Quality criteria

The build fails on any lint error, on a type error and when the bundle does not build. Lint warnings do not fail it. No coverage threshold applies.
