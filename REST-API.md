# REST API

All API endpoints require authentication. Clients authenticate using either **HTTP Basic Authentication** (username and password) or a static **API Key**. 

## Authentication Methods

API keys are checked first. If the key is absent or invalid, the authentication check falls back to HTTP Basic Auth. A request presenting an invalid key counts as a failed login attempt and feeds the rate limiter IP lockout database.

### API Key Authentication
API keys are preferred for machine-to-machine callers such as Home Assistant. Pass the key in one of two ways:
* **HTTP Header (Preferred)**: Send the key in the `X-API-Key` header.
  ```bash
  curl -k -H "X-API-Key: <your-api-key>" https://<pi-hostname>:9400/api/status
  ```
* **Query Parameter**: Append `?key=<key>` to the request URL. Query parameters can leak via server logs or browser history.
  ```bash
  curl -k "https://<pi-hostname>:9400/api/status?key=<your-api-key>"
  ```

### HTTP Basic Authentication
Use the credentials defined in `generator_control.env`:
```bash
curl -k -u <username>:<password> https://<pi-hostname>:9400/api/status
```

---

## CSRF Protection

The server employs a CSRF origin guard to protect state-changing browser endpoints from cross-site request forgery:

* **Protected Methods**: All state-mutating HTTP methods (`POST`, `PUT`, `PATCH`, and `DELETE`) are checked.
* **Origin and Referer Checks**: The server validates the request header values against the host serving the page. Requests from mismatching domains are rejected with a `403 Forbidden` response.
* **Automation Exemption**: Programmatic clients (such as `curl` or Home Assistant) omitting both `Origin` and `Referer` headers bypass this check. These callers authenticate explicitly via API keys rather than relying on browser session credentials.

---

## Endpoint Reference

This table is an index of every route. For the full request and response JSON schemas, see [[API-Reference]]. The self-updater endpoints are documented in [[Self-Updater]].

| Method | Path | Input Format | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | None | Serves the single-page Web UI |
| `POST` | `/api/start` | None | Triggers the generator start sequence relay pulses |
| `POST` | `/api/stop` | None | Triggers the generator stop sequence |
| `GET` | `/api/status` | None | Returns the basic generator state dictionary |
| `GET` | `/api/state` | None | Returns the full UI state snapshot (running + fuel + alerts + time) |
| `POST` | `/api/set_running` | `{"running": bool}` | Manually overrides the tracked running state |
| `POST` | `/api/runtime/hours` | `{"hours": float}` | Manually sets the lifetime run-hours odometer (tracked-state only; persisted) |
| `GET` | `/api/events` | Query parameters | Reads the SQLite event log database (newest first) |
| `POST` | `/api/fuel/reading` | `{"level": float}` | Records an observed fuel tank level percentage |
| `POST` | `/api/fuel/rate` | `{"rate": float}` | Overrides the current fuel drain rate in %/hr |
| `POST` | `/api/fuel/rate/reset` | None | Resets the drain rate to the code default (6.4 %/hr) |
| `POST` | `/api/fuel/fill` | `{"level": float}` | Records a tank fill-up baseline percentage |
| `POST` | `/api/alerts` | `{"enabled": bool, "threshold": int, "fuel_enabled": bool}` | Configures low-fuel alerts, threshold, and the fuel-projection master toggle |
| `GET` | `/sw.js` | None | Serves the Web Push service worker script (no auth required) |
| `POST` | `/api/push/subscribe` | PushSubscription | Registers a browser subscription to Web Push notifications |
| `POST` | `/api/push/unsubscribe` | `{"endpoint": string}` | Removes a browser Web Push subscription |
| `POST` | `/api/push/test` | None | Sends a test Web Push notification to all active subscribers |
| `GET` | `/api/system/history` | Query parameters | Returns system performance history ring buffer metrics |
| `GET` | `/api/logs` | Query parameters | Returns an incremental log tail feed from the log file |
| `POST` | `/api/restart` | None | Requests a soft process restart of the Flask server |
| `POST` | `/api/factory-reset` | None | Clears the SQLite databases, log files, and running stats |
| `GET` | `/api/check-update` | Query parameters | Compares the installed version against the latest published release |
| `GET` | `/api/update/changelog` | None | Fetches the remote changelog and current backup directory |
| `GET` | `/api/update/status` | None | Reports progress of a running background update |
| `POST` | `/api/update/start` | None | Starts the update download and staging thread |
| `POST` | `/api/update/decide` | `{"choice": string}` | Submits a `proceed` or `revert` decision to a staged update |
| `GET` | `/api/update/result` | None | Returns the status and log of the last applied update |
| `POST` | `/api/update/result/ack` | None | Acknowledges the last update result and clears its files |

---

## Request and Response Schemas

This page covers authentication, CSRF handling, and the route index. The full request and response bodies for every endpoint — including `/api/state`, `/api/events` (with its event-type catalog), `/api/system/history` (with its column-key legend), and `/api/logs` — live in [[API-Reference]]. The self-updater routes are described in [[Self-Updater]].
