# GeneratorPi Overview

> [!IMPORTANT]
> **These pages are under construction and are being actively revised for v2.0.**
> Some pages are incomplete, some are still being written, and a few describe behaviour that
> v2.0 changes. Where a page and the application disagree, trust the application. If a link
> here does not open a page yet, that page has not been written.

GeneratorPi is a self-hosted, secure remote starter for the Powermate PM9400E generator. Driven by a Raspberry Pi and a relay, it exposes a responsive web UI and a REST API. Features include automated linear fuel tracking, Web Push notifications, auto-hashing user credentials, and an integrated self-updater.

Since the Powermate PM9400E generator cannot report its state back to the Pi, the software maintains a tracked status model. Toggle operations write status state updates to a local SQLite database, and manual state-override controls allow correction if the physical generator's state falls out of sync with the software.

## System Architecture

```
Browser / Phone                Raspberry Pi                     Generator
     |                              |                               |
     |--- HTTP Basic Auth --------->|                               |
     |--- POST /api/start --------->|                               |
     |                              |-- GPIO relay ON (0.25s) ----->| (prime)
     |                              |-- wait 0.75s                  |
     |                              |-- GPIO relay ON (0.25s) ----->| (start)
     |                              |                               |
     |<-- { "success": true } ------|                               |
```

## Documentation Roadmap

Use the sidebar navigation to explore specific topics:
* [[Installation]] — Step-by-step setup guides, dependencies, and testing.
* [[Hardware-&-Wiring]] — Wiring connections between the Pi and the generator relay.
* [[Integrations]]: The sensors GeneratorPi can read, and how to declare where each one is wired.
* [[Configuration]] — Reference for the settings file and user management.
* [[Web-UI-Guide]] — Detailed operations of the control panel and overrides.
* [[Power-View-Guide]]: The POWER screen, what it can prove, and how to confirm a period.
* [[REST-API]] — API authentication protocols, CSRF defenses, and endpoint reference.
* [[API-Reference]] — Complete JSON request/response schema specifications for all endpoints.
* [[Home-Assistant-Integration]] — Wire GeneratorPi into Home Assistant as a switch and sensors.
* [[Self-Updater]] — The in-app self-updater and local backup logic.
* [[Architecture-&-Performance]] — Why it's built this way, and every optimization (the poll queue, TLS, updater).
* [[Power-Source-Detection]]: How the power-source verdict is reached, and how to train the classifier.
* [[App-Watchdog]]: How the Pi's service manager keeps GeneratorPi alive, and how to read the record.
* [[Link-Watchdog]]: The optional `gp-netwatch` service, its recovery ladder, and its guards.
* [[Wi-Fi-Diagnostics]] — The bundled `gp-monitor.py` tool for proving what's wrong with a Pi's Wi-Fi.
* [[TLS-&-Security]] — Certificate modes, security rules, and file permissions.
* [[Web-Push-Notifications]] — Push notification prerequisites, key rotation, and setup.
* [[Troubleshooting]] — Common issues, log locations, and debug procedures.
* [[Known-Issues]] — Known browser-engine quirks (old WebKit) and their workarounds.
* [[FAQ]] — Frequently asked questions about system operation.
