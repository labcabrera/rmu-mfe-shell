# Deployment

This document describes how rmu-mfe-shell is built, released and deployed. It is intended for developers and for whoever operates the project.

## Deployable unit

A container image, `labcabrera/rmu-mfe-shell`, published to Docker Hub. It is nginx serving the production bundle: `index.html`, the chunks, the page of the silent sign-in and `env-config.js`. It listens on port 80 and publishes no port of its own: the gateway of rmu-platform serves it at the root of the site.

Any path that is not a file is answered with `index.html`, so the routes of the application and of the remotes work when the page is opened or reloaded on them.

The shared library is compiled into the bundle. The image build takes it from a sibling checkout, passed as the named build context `shared-lib`, so the version of the library an image carries is the one of that checkout when it was built. The remotes are not part of the image: each one is its own image, loaded by the browser at runtime.

## Pipeline

| Stage | Trigger | Purpose |
| --- | --- | --- |
| Check | Push to `develop` or `master`, and pull requests | Builds the shared library from its `develop` branch, installs, lints, type-checks and builds the bundle. |
| Release | `make create-release`, run by hand from a clean `develop` | Merges into `master`, computes the version from the commits, tags it, updates `CHANGELOG.md` and moves `develop` to the next `-SNAPSHOT`. |
| Publish | `make docker-push IMAGE_TAG=<version>`, run by hand | Builds the image and pushes it to Docker Hub. |

## Environments

| Environment | Purpose | Promotion trigger |
| --- | --- | --- |
| Local | Development, with the stack of rmu-platform. | `make build-local` in rmu-platform builds the image from this checkout. |
| Production | The public deployment, with the Compose files of rmu-platform. | The version of the image is set by hand in the environment file of rmu-platform. |

## Configuration per environment

The image is the same in every environment. The container takes its runtime configuration from its `RMU_` environment variables when it starts, and that configuration is the one every remote uses in the browser. The Compose files of rmu-platform set those variables. See [Configuration](../architecture/configuration.md).

## Release and rollback

Versions follow Semantic Versioning and are computed by semantic-release from Conventional Commits. Tags have no `v` prefix. A release is deployed by setting its version in rmu-platform and starting the container again.

`index.html` and `env-config.js` are always revalidated by the browser, and the chunks carry the hash of their content in their name and are cached for good, so a new version is picked up on the next load of the page. To roll back, set the previous version in rmu-platform and start the container again.

The shell and its remotes must stay compatible: the libraries they share as singletons, the module each remote exposes and the route it is mounted under. A change in any of them is released together with the remotes it affects. A new remote is deployed before the shell that declares it, or its route shows that the section is not available.
