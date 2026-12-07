# Security

This document describes how rmu-mfe-shell authenticates users, limits what they can do and treats sensitive data. It is intended for developers and security reviewers.

## Overview

The project is a browser application served as static files. It exposes no API and stores nothing on a server. It is where the session of the whole web application is created: the remotes sign nobody in and use the session of the shell.

Every protected operation is decided by the API that receives it. What the shell hides or disables in the screen is a convenience for the user, not a control.

## Inbound authentication

The container serves public static files and authenticates nobody: the bundle holds no secret and no data.

Users sign in with OpenID Connect against Keycloak, with the Authorization Code flow with PKCE and a public client, in the scopes `openid profile email`. The pieces of the flow:

| Step | Behaviour |
| --- | --- |
| Sign-in | The shell redirects to Keycloak and remembers the page the user was on. Keycloak returns to `/signin-callback`. |
| Return | The user goes back to the page they were on. Only a path of the same site is accepted as a destination; anything else leads to the home page. |
| Sign-up | `/register` sends the user to the registration form of Keycloak, or to Google through Keycloak. The accounts belong to Keycloak. |
| Restore | When the application starts without a session in the tab, it tries one silent sign-in: with the refresh token when there is one, or in a hidden frame against the session cookie of Keycloak. A user with a live Keycloak session enters without typing credentials. |
| Renewal | The access token is renewed in the background before it expires. If the renewal fails, a notice offers to sign in again before a request is lost. |
| Sign-out | Ends the Keycloak session and returns to the home page. |

The silent sign-in needs Keycloak on the origin of the shell, so the browser sends its session cookie inside the hidden frame. The page that frame loads, `silent-check-sso.html`, only posts its result to the same origin.

## Authorization

| Check | Source | Effect |
| --- | --- | --- |
| Signed-in user | The OIDC session | The routes of the remotes, the profile and the invite page ask to sign in first. The home, information and sign-up pages and the wiki are public. |
| Administrator | The `groups` claim of the token, group `rmu-admin` | Shows the administration in the navigation and opens `/admin`. Anyone else gets a notice that access is forbidden. |
| Unlocked content | The features of the user, read from rmu-api-users | The profile shows which books the user has unlocked with activation codes. |

The APIs enforce these rules again. An operation the user is not allowed to do is rejected with a `403`, which the page shows.

## Outbound credentials

Requests to the RMU APIs carry the access token of the user as a bearer token. When an API answers `401`, the session is renewed silently once and the request is retried. The health checks of the APIs and the contact form are sent without a token.

## Secrets management

Not applicable. The project has no secrets: its runtime configuration is public and is sent to the browser, and the OIDC client has no client secret.

## Sensitive data

| Data | Where it is kept | Notes |
| --- | --- | --- |
| Tokens and profile of the session | Session storage of the tab, by the OIDC client | Removed when the tab is closed or the user signs out. |
| Language, theme, state of the navigation and a count of visits to the home page | Local storage | Preferences of the browser, with no personal data. |
| Profile, friends, invites and activation codes | Memory | Read from rmu-api-users when a page needs them. |
| Users, their email and their groups | Memory | Shown only in the administration, read from rmu-api-users. |

The token of a friend invite arrives in the address of the invite link. The shell sends it to the API in the body of the request, not in the address, so it stays out of the access logs of the APIs. The contact form sends the name, the email and the message the user typed to the configured contact service, or opens the mail client of the user when there is none.

## API security profile

Frontend-to-backend: a browser application that calls the APIs with the token of the signed-in user, obtained with Authorization Code and PKCE through a public client. No exceptions are recorded.
