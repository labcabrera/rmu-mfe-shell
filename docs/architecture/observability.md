# Observability

This document describes what rmu-mfe-shell emits to observe it in operation: logs, metrics, traces and health checks. It is intended for developers and for whoever operates the project.

## Logs

The container runs nginx, which writes one access line per request and its errors to standard output and standard error. The lines are in the default nginx format, not JSON.

The application runs in the browser and sends no logs to a server. It writes to the browser console when the application cannot start, when a remote cannot be loaded and when a silent sign-in fails for an unexpected reason. Errors of API calls are shown to the user in the page.

## Metrics

Not applicable. The container serves static files and exposes no metrics endpoint, and the application reports no usage or performance metrics from the browser.

## Traces

Not applicable. The application adds no trace context to its requests. The requests it sends are traced from the gateway and the APIs onwards.

## Health checks

| Endpoint | Purpose |
| --- | --- |
| `GET /env-config.js` | The container is healthy when this file exists and contains `__RMU_CONFIG__`: nginx is serving, and the runtime configuration was rendered when it started. |

The check is declared in the Compose files of rmu-platform, not in the image. The file is checked by content because nginx answers any unknown path with the page of the application.

The administration dashboard of the shell shows the health check and the version of each API, as the browser reaches them through the gateway. It is a view for administrators, not a monitoring system: it stores nothing and raises no alert.

## Dashboards and alerts

Not applicable. No dashboard or alert is defined for this project.
