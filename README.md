# rmu-mfe-shell

[![License](https://img.shields.io/badge/license-GPL3.0-green.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Rolemaster](https://img.shields.io/badge/rolemaster-rmu-green.svg)](http://ironcrown.co.uk/unified-rolemaster/)
[![React 19](https://img.shields.io/badge/react-19-green.svg)](https://www.npmjs.com/package/react)
[![Material UI 9.5.0](https://img.shields.io/badge/@mui-9.5.0-green.svg)](https://www.npmjs.com/package/@mui/material/v/9.5.0)

Host application of RMU Engine: sign-in, layout and navigation, and the entry point to its micro frontends.

> [!WARNING]
> **This application is an independent project developed by fans of Rolemaster Unified. It is not affiliated with, endorsed by, or licensed by Iron Crown Enterprises (ICE), the owners of the Rolemaster intellectual property.**
> **All Rolemaster trademarks, game systems, and materials are the property of Iron Crown Enterprises. This software is provided for personal, non-commercial use only. If you enjoy Rolemaster, please support the official publications and content from ICE.**

## Overview

rmu-mfe-shell is the web application users open to use RMU Engine. It signs them in against Keycloak, draws the header, the navigation and the footer, and shows inside that layout the micro frontend of each area: catalogs and rules, strategic games, tactical games and their board, NPCs, items, spells and the wiki. It also holds the home and information pages, sign-up, the profile of the user with friends and activation codes, and the administration.

It is a Webpack Module Federation host. The other micro frontends are remotes it loads at runtime, each from its own container; a remote that is not available only breaks its own route.

![System context](docs/diagrams/c4-context.svg)

Source of the diagram: [docs/diagrams/c4-context.puml](docs/diagrams/c4-context.puml). The project is part of [RMU Engine](https://github.com/labcabrera/rmu-platform).

## Getting started

Prerequisites:

- Node.js 24 (`nvm use`) and pnpm 10 through corepack (`corepack enable`).
- A checkout of [rmu-react-shared-lib](https://github.com/labcabrera/rmu-react-shared-lib) next to this one. The library is not published to a registry: `package.json` takes it from `../rmu-react-shared-lib`.
- Docker, to run the rest of RMU Engine from [rmu-platform](https://github.com/labcabrera/rmu-platform).

```bash
make link-shared-lib   # builds the library and installs the dependencies
make build             # production bundle in dist/
```

After a change in the library, build it again (`pnpm run build` in its checkout): this project picks it up through the link.

## Local development

`make help` lists every target. The Makefile only wraps pnpm, Docker and git.

The shell is seen through the gateway of rmu-platform at http://localhost, which also serves Keycloak, the remotes and the APIs. Start the stack there (`make up`), then choose how the shell is served:

| How | Commands |
| --- | --- |
| Dev server with hot reload | `cp .env.example .env`, `make mfe-dev s=shell` in rmu-platform, which stops the container and routes `/` to port 8080, and `make start` here. `make mfe-container s=shell` goes back to the container. |
| Container built from this checkout | `make up-local p=rmu-mfe-shell` in rmu-platform, which builds the image and starts it in place of the published one. |

Open http://localhost, not the port of the dev server: sign-in and the remotes need the gateway.

`make docker-build` builds the image `labcabrera/rmu-mfe-shell:local` on its own.

Visible text goes through `t()`: the linter rejects literal strings. The translations are in [rmu-mfe-assets](https://github.com/labcabrera/rmu-mfe-assets), in `locales/common_{en,es}.json`.

A new micro frontend needs its remote in `webpack.config.ts`, its route in `src/App.tsx` and its path variable in `public/env-config.template.js`.

## Configuration

No address is compiled into the bundle: the application reads its settings at runtime from `env-config.js`, and the remotes read the same configuration. The variables are described in [docs/architecture/configuration.md](docs/architecture/configuration.md), and `.env.example` has the local values.

## Testing

The project has no automated tests of its own. Its checks are static.

```bash
pnpm run lint            # ESLint, including untranslated text
pnpm exec tsc --noEmit   # type check
make build               # the bundle builds
```

See [docs/development/testing.md](docs/development/testing.md).

## Documentation

Architecture, configuration, security, testing and deployment: [docs/](docs/index.md). Releases and images are described in [docs/deployment/deployment.md](docs/deployment/deployment.md).
