# Integrations

This document describes the external APIs rmu-mfe-shell consumes. It is intended for developers of the project and of the APIs it calls.

## Overview

The shell calls the RMU APIs from the browser, with synchronous REST requests through the gateway. Every request to a protected endpoint carries the access token of the signed-in user and the `X-RMU-Client` header, which identifies the browser tab. A `401` triggers one silent renewal of the session and one retry. An error response is turned into an error with the `code` and the message of the API, which the pages show.

The requests go through the HTTP client of rmu-react-shared-lib. The calls of rmu-api-users and of the administration are written in this project, in `src/api/`. The lists of games and characters of the administration use the clients of the shared library.

Sign-in is not an API integration: it is described in [Security](security.md).

## Consumed APIs

| API | Purpose | Owner | Contract |
| --- | --- | --- | --- |
| rmu-api-users | Reads and changes the profile of the user. Manages friendships, friend invites and the activation of codes. For administrators: lists users, sets their groups, enables or disables accounts, and manages activation codes. Statistics of users and codes. | RMU Engine | `docs/apis/provided/rmu-api-users-v1.yaml` of rmu-api-users. |
| rmu-api-strategic | Statistics of campaigns, characters and factions, and the lists of games and characters of the administration. | RMU Engine | `docs/apis/provided/rmu-api-strategic-v1.yaml` of rmu-api-strategic. |
| rmu-api-tactical | Statistics of tactical games and their list in the administration. | RMU Engine | `docs/apis/provided/rmu-api-tactical-v1.yaml` of rmu-api-tactical. |
| rmu-api-media | Statistics of the stored images. | RMU Engine | `docs/apis/provided/rmu-api-media-v1.yaml` of rmu-api-media. |
| rmu-api-core, rmu-api-strategic, rmu-api-tactical, rmu-api-attack-tables, rmu-api-items, rmu-api-spells, rmu-api-users, rmu-api-media | Health check and version of each API, shown in the administration dashboard. | RMU Engine | `GET /health` and `GET /info` in the contract of each API, under its `docs/apis/provided/`. |
| Contact service | Receives the contact form: name, email and message, as JSON in a `POST`. Optional; it is called only when `RMU_SHELL_CONTACT_URI` is set. | Whoever deploys the platform | None. |

None of these contracts is copied to `docs/apis/consumed/`. The types of the requests and responses are written by hand in `src/api/` and in rmu-react-shared-lib, not generated from the contracts.

The health check of an API is public and is requested without a token. The contact form is sent without a token as well.
