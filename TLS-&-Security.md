# TLS & Security

GeneratorPi implements security checks to safeguard hardware access and configuration credentials.

## TLS Certificate Modes

HTTPS encryption is enabled by default on port `9400`. The certificate generation behavior is determined by the `SSL_CERT_MODE` setting in `generator_control.env`.

### Auto Mode (`SSL_CERT_MODE=auto`)
This is the default setting. The application automatically generates `ssl_cert.pem` and `ssl_key.pem` files if they are missing. The certificate remains valid for the number of days defined in `SSL_CERT_DAYS`. 

The system regenerates the certificate automatically when the remaining validity drops below `SSL_RENEW_DAYS`.

Generated certificates include Subject Alternative Names (SANs) to match standard connection domains:
* The Pi's hostname.
* The local mDNS address (`<hostname>.local`).
* `localhost` and loopback IP `127.0.0.1`.
* Custom IP addresses or domains specified in the `SSL_SAN` environment variable.

Example custom SAN configuration:
```
SSL_SAN=DNS:generatorpi.home,IP:192.168.1.50
```

### Manual Mode (`SSL_CERT_MODE=manual`)
Use this mode to supply your own certificates (e.g., from Let's Encrypt or a local CA):
```
SSL_CERT_MODE=manual
SSL_CERT_FILE=/etc/ssl/generatorpi/fullchain.pem
SSL_KEY_FILE=/etc/ssl/generatorpi/privkey.pem
```

Under manual mode:
* The application never overwrites, generates, or alters your certificate files.
* Startup fails immediately if the specified files are missing or unreadable.
* The application logs warning messages as the certificate nears expiration but takes no action.

---

## Response Security Headers

The application appends a set of security headers to every outgoing HTTP response:

* **X-Frame-Options**: Set to `DENY` to prevent clickjacking attacks by blocking the page from loading within frames or iframes.
* **X-Content-Type-Options**: Set to `nosniff` to enforce MIME type verification and block script execution from mismatched files.
* **Strict-Transport-Security**: Set to `max-age=31536000` (one year) whenever SSL is enabled, instructing browsers to use HTTPS for all future connections.
* **Content-Security-Policy**: Enforces a strict security profile to restrict resource loading:
  ```
  default-src 'none'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline'; worker-src 'self'; connect-src 'self'; img-src 'self' data:; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
  ```
  The policy blocks all connections to external services and limits styling, scripts, workers, and network requests to same-origin resources. `base-uri 'none'` and `form-action 'none'` close two injection vectors, and `frame-ancestors 'none'` forbids framing the page (the CSP-level counterpart to `X-Frame-Options: DENY`).

---

## CSRF Protection

A global request pre-filter implements Origin and Referer verification on all state-mutating HTTP methods (`POST`, `PUT`, `PATCH`, and `DELETE`):

* **Validation**: The server verifies that the incoming `Origin` (or fallback `Referer`) header matches the expected host address serving the application. If a mismatch is detected, the server rejects the request with a `403 Forbidden` response.
* **Ambient Credentials Protection**: This guard prevents unauthorized actions triggered by malicious external pages using cached browser Basic Auth credentials.
* **Automation Allowance**: Requests that omit **both** the `Origin` and `Referer` headers pass this guard, since a browser always attaches at least one of them to a cross-site state-changing request. This exempts non-browser callers such as scripts, curl, and Home Assistant. The guard is a CSRF defense only — it does not inspect the API key. Authentication is enforced separately by the API-key or Basic-Auth check, so an unauthenticated request is still rejected regardless of which headers it carries.

---

## Configuration File Protections

The `generator_control.env` file contains the API key, VAPID push private keys, and user password hashes. The application protects this file with the following security checks:

* **File Permissions**: The configuration file is forced to `0600` permissions (owner read/write only).
* **Fail-Fast Startup**: The system checks configuration file attributes on startup. The application refuses to boot if:
  * The file is not readable or writable by the service owner.
  * The file permissions allow read access by group or others.
  * The file is a symbolic link (to prevent symlink exploitation).
* **Static File Isolation**: Flask static file serving is configured to prevent exposure of system configuration or credential files.
* **Log Sanitization**: Werkzeug logs are silenced to prevent query-string API keys (`?key=...`) from being logged.
