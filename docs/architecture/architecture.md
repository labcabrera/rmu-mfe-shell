# Architecture

This document describes how rmu-mfe-shell is built: its architectural style, components, technology and dependencies. It is intended for developers and architects working on or reviewing the project.

## Overview

rmu-mfe-shell is the web application users open to use RMU Engine. It signs them in, draws the header, the navigation and the footer, and shows inside that layout the micro frontend of each area of the game: catalogs and rules, strategic games, tactical games and their board, NPCs, items, spells and the wiki.

It also holds the pages that belong to no area: the home page, sign-up, the legal and contact pages, the profile of the user with their friends and activation codes, and the administration of the platform.

## Architectural style

The project is a single-page application and a Webpack Module Federation host. It is served at the root of the origin, and the other micro frontends are remotes it loads at runtime: none of them is compiled into its bundle.

Each remote is declared in `webpack.config.ts` with a container name and is located when it is first needed, from a path of the runtime configuration: the shell adds a script for `<path><name>-app.js` and takes the module the remote exposes, `./<Name>App`. A remote of several words is camelCase as a container (`tacticalBoard`) and follows its repository name in the file, the variable and the route (`tactical-board-app.js`, `RMU_MFE_TACTICAL_BOARD_PUBLIC_PATH`, `/tactical-board/*`).

A remote that cannot be loaded, or that fails while it renders, only breaks its own route: the page shows that the section is not available, and the header, the navigation and the other remotes keep working.

React, React DOM, React Router, MUI, Emotion, the OIDC client, i18next and React Query are shared singletons. The shell loads them and the remotes use those copies, so the session, the router, the theme and the translations are the same across the whole application. The versions of the remotes must stay compatible with those of the shell.

The pages of the shell and the remotes are loaded on demand, each as its own chunk. If the application cannot start, a plain page without React or translations says so and offers to reload.

The theme, the UI components, the HTTP client and the access checks come from rmu-react-shared-lib. That library is not published to a registry: `package.json` takes it from the sibling checkout, and it is compiled into the bundle.

## Context

![C4 context](../diagrams/c4-context.svg)

Source: [c4-context.puml](../diagrams/c4-context.puml). The user opens RMU Engine in the shell, which signs them in against Keycloak and loads the remotes. From the browser, the shell calls rmu-api-users and, for the administration, the other RMU APIs, and loads images and translations from rmu-mfe-assets.

## Components

![C4 components](../diagrams/c4-component.svg)

Source: [c4-component.puml](../diagrams/c4-component.puml).

| Component | Responsibility |
| --- | --- |
| Runtime configuration | `env-config.js` sets `window.__RMU_CONFIG__` before the bundle runs. The remotes read the same object. |
| Bootstrap | Loads the translations and mounts the router, the session, the data cache and the application. Shows the failure page when it cannot. |
| Authentication | Sign-in, silent restore and renewal of the session, and the guards of the protected and administration routes. |
| Layout and navigation | Header, side navigation, bottom navigation on small screens, footer, theme and language. |
| Routes | Maps each path to a page of the shell or to a remote. |
| Remote loader | Locates each remote at runtime and isolates the one that fails. |
| Pages of the shell | Home, sign-up, legal and contact pages, profile, friends, activation codes and administration. |
| API clients | The calls of rmu-api-users and of the statistics, health and version of the APIs. |
| Shared library | Theme, UI components, HTTP client and access checks, bundled into the shell. |

## Routes

| Path | Content | Access |
| --- | --- | --- |
| `/` | Home page. | Public |
| `/about`, `/contact`, `/legal`, `/privacy-policy`, `/technical-info`, `/docs` | Information pages. | Public |
| `/register` | Sign-up, which continues in Keycloak. | Public |
| `/signin-callback` | Return from Keycloak after signing in. | Public |
| `/wiki/*` | Remote `wiki`. | Public |
| `/core/*`, `/strategic/*`, `/tactical/*`, `/tactical-board/*`, `/npcs/*`, `/items/*`, `/spells/*` | The remote of each area. | Signed-in user |
| `/user-profile` | Profile, friends and activation codes. | Signed-in user |
| `/friends/invite/:token` | Accepts an invite link. | Signed-in user |
| `/admin/*` | Dashboard, users, games, characters, activation codes and tools. | Administrator |

A new micro frontend needs three changes together: the remote in `webpack.config.ts`, its route in `src/App.tsx` and its path variable in `public/env-config.template.js`.

## Technology stack

| Technology | Version | Purpose |
| --- | --- | --- |
| TypeScript | 6 | Language. |
| React | 19 | UI library. |
| MUI | 9 | Component library and theme. |
| React Router | 7 | Routes of the application and of the remotes. |
| react-oidc-context, oidc-client-ts | 3 | OpenID Connect session. |
| React Query | 5 | Reading and caching API data in the browser. |
| i18next | 27 | Translations, English and Spanish. |
| Webpack | 5 | Build and Module Federation. |
| SWC | 1 | TypeScript and JSX compilation. |
| pnpm | 10 | Package manager. |
| Node.js | 24 | Build runtime. |
| nginx | 1.27 | Serves the built files in the container image. |

## External dependencies

| Dependency | Type | Purpose | Reference |
| --- | --- | --- | --- |
| Keycloak | Identity provider | Signs the user in and issues the access token. | [Security](security.md) |
| rmu-mfe-core, rmu-mfe-strategic, rmu-mfe-tactical, rmu-mfe-tactical-board, rmu-mfe-npcs, rmu-mfe-items, rmu-mfe-spells, rmu-mfe-wiki | Module Federation remotes | The area each one implements, mounted under its route. | [Configuration](configuration.md) |
| rmu-react-shared-lib | Library | Theme, UI components, HTTP client and access checks. | [Testing](../development/testing.md) |
| rmu-mfe-assets | Static files | Images and translations. | [Configuration](configuration.md) |
| rmu-api-users and the other RMU APIs | REST APIs | Profile, friends, activation codes and the data of the administration. | [Integrations](integrations.md) |
| Contact service | REST endpoint, optional | Receives the contact form. | [Integrations](integrations.md) |

## Related decisions

How the frontends of RMU Engine are split and served is described in `docs/architecture/frontends.adoc` of rmu-platform, and sign-in in `docs/architecture/auth.adoc` of the same project. The project has no architectural decision records of its own under `docs/adr/` yet.
