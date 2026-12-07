# Configuration

This document describes how rmu-mfe-shell is configured and lists every configuration variable it reads. It is intended for developers and for whoever deploys the project.

## Configuration sources

No address is compiled into the bundle. The code reads its settings from `window.__RMU_CONFIG__`, an object a small script, `env-config.js`, sets before the application runs. Webpack rewrites every `process.env.<KEY>` of this project and of the shared library into a read of that object, for the keys listed in `public/env-config.template.js`.

Where `env-config.js` comes from depends on how the shell is served:

1. In the container image, nginx renders it from `public/env-config.template.js` with the `RMU_` environment variables of the container, when it starts.
2. In the dev server, `/env-config.js` is generated from `.env.<mode>` and then `.env`.

A key that is not set is an empty string.

The remotes read this same object. Inside the shell, the configuration of the shell is the one in effect for every micro frontend, so it carries the addresses the remotes use as well as its own.

## Profiles and environments

The project has no profiles. The same image runs in every environment and only the environment variables of the container change. In the stack of rmu-platform the remotes and the APIs are paths of the gateway, such as `/mfe/core/` and `/api/core/v1`, so those values are the same in every environment; only the address of Keycloak and the optional ones change. Locally, `.env` is copied from `.env.example`.

## Secrets

The project has no secrets. Everything in `env-config.js` is sent to the browser, so only public values belong there. The OIDC client is public and has no client secret.

## Configuration variables

Runtime variables, read in the browser:

| Name | Description | Type | Required | Default | Secret |
| --- | --- | --- | --- | --- | --- |
| `RMU_IAM_URI` | Base URL of Keycloak, without the realm. It must be on the origin of the shell for the silent sign-in to work. | URI | Yes | - | No |
| `RMU_IAM_REALM` | Keycloak realm. | String | Yes | - | No |
| `RMU_IAM_CLIENT_ID` | Public OIDC client of the frontends. | String | Yes | - | No |
| `RMU_MFE_ASSETS_URI` | Base URL of the static images and translations. | URI | Yes | - | No |
| `RMU_MFE_I18N_URI` | Base URL of the translations, when they are not served with the assets. | URI | No | Value of `RMU_MFE_ASSETS_URI` | No |
| `RMU_MFE_MEDIA_URI` | Base URL of the images uploaded by users. | URI | No | `/media/` | No |
| `RMU_MFE_CORE_PUBLIC_PATH` | Where the remote `core` is served, with a trailing slash. | URI | Yes | - | No |
| `RMU_MFE_STRATEGIC_PUBLIC_PATH` | Where the remote `strategic` is served. | URI | Yes | - | No |
| `RMU_MFE_TACTICAL_PUBLIC_PATH` | Where the remote `tactical` is served. | URI | Yes | - | No |
| `RMU_MFE_TACTICAL_BOARD_PUBLIC_PATH` | Where the remote `tacticalBoard` is served. | URI | Yes | - | No |
| `RMU_MFE_NPCS_PUBLIC_PATH` | Where the remote `npcs` is served. | URI | Yes | - | No |
| `RMU_MFE_ITEMS_PUBLIC_PATH` | Where the remote `items` is served. | URI | Yes | - | No |
| `RMU_MFE_SPELLS_PUBLIC_PATH` | Where the remote `spells` is served. | URI | Yes | - | No |
| `RMU_MFE_WIKI_PUBLIC_PATH` | Where the remote `wiki` is served. | URI | Yes | - | No |
| `RMU_API_USERS_URI` | Base URL of rmu-api-users, version segment included. | URI | Yes | - | No |
| `RMU_API_CORE_URI` | Base URL of rmu-api-core. | URI | Yes | - | No |
| `RMU_API_STRATEGIC_URI` | Base URL of rmu-api-strategic. | URI | Yes | - | No |
| `RMU_API_TACTICAL_URI` | Base URL of rmu-api-tactical. | URI | Yes | - | No |
| `RMU_API_ATTACK_TABLES_URI` | Base URL of rmu-api-attack-tables. | URI | Yes | - | No |
| `RMU_API_ITEMS_URI` | Base URL of rmu-api-items. | URI | Yes | - | No |
| `RMU_API_SPELLS_URI` | Base URL of rmu-api-spells. | URI | Yes | - | No |
| `RMU_API_MEDIA_URI` | Base URL of rmu-api-media. | URI | Yes | - | No |
| `RMU_API_TACTICAL_BOARD_URI` | Base URL of rmu-api-tactical-board. Listed for the remotes; the shell does not call that API. | URI | Yes | - | No |
| `RMU_API_NPCS_URI` | Base URL of rmu-api-npcs. Listed for the remotes. | URI | Yes | - | No |
| `RMU_API_NPC_NAMES_URI` | Base URL of rmu-api-npc-names. Listed for the remotes. | URI | Yes | - | No |
| `RMU_SHELL_CONTACT_URI` | Endpoint that receives the contact form. Without it the form opens the mail client of the user. | URI | No | - | No |
| `RMU_SHELL_CONTACT_EMAIL` | Address shown in the contact page. | String | No | Address of the maintainer | No |
| `RMU_ADMIN_KEYCLOAK_URI` | Link to the Keycloak console in the administration tools. | URI | No | - | No |
| `RMU_ADMIN_KAFKA_UI_URI` | Link to the Kafka console in the administration tools. | URI | No | - | No |
| `RMU_ADMIN_GRAFANA_URI` | Link to Grafana in the administration tools. | URI | No | - | No |

What happens when a required variable is missing depends on the variable:

- Without `RMU_IAM_URI`, `RMU_IAM_REALM`, `RMU_IAM_CLIENT_ID` or `RMU_MFE_ASSETS_URI` the application does not start and shows the failure page.
- Without the path of a remote, the route of that remote shows that the section is not available.
- Without the address of an API, the requests to that API fail.

An administration tool is offered only when its variable is set. Leave them empty where those consoles must not be linked.

Every key the shell, the shared library or a remote reads must be listed in `public/env-config.template.js`: a key that is missing there is not rewritten by webpack and is not rendered into `env-config.js`.

Build and development variables:

| Name | Description | Type | Required | Default | Secret |
| --- | --- | --- | --- | --- | --- |
| `PORT` | Port of the dev server. | Integer | No | `8080` | No |
