# Screenshots

A tour of the GeneratorPi web interface — the main dashboard, the Fuel Projection and System modules, every Settings subsection, and the in-app self-updater. All shots are from the live control panel.

---

## Main Dashboard

The single-page control panel: connection/latency header, the RUNNING/STOPPED status annunciator, the hero power switch, a live current-run timer and lifetime-runtime odometer, system registers (last command, start attempts, last start/stop), the persistent event log, and the collapsible Fuel Projection and System modules.

![GeneratorPi main dashboard — status annunciator, hero power switch, run timer, odometer, system registers, event log, and modules](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/web-ui.png)

---

## Fuel Projection Module

The linear drain-rate model: current tank level, live drain rate, and time-to-empty projections — when it reaches the low threshold, how long until empty, and the projected clock time it runs dry.

![Fuel Projection module — tank gauge with level, drain rate, and time-to-empty projections](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/fuel-projection.png)

---

## System Metrics Module

Host performance history as client-rendered charts with 5m / 15m / 60m windows: a COMPUTE panel (CPU + memory), a LOAD panel (1-minute and 5-minute averages), and SENSORS (SoC temperature, throttling) and WLINK (Wi-Fi signal strength and link quality) readouts.

![System module — CPU/memory and load charts plus temperature and Wi-Fi link sensors](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/system-metrics.png)

---

## Settings — Manual Override

Re-sync the tracked state after operating the unit by hand. **Mark as Running** / **Mark as Stopped** correct the software's state only — they never crank or stop the engine or touch the relay.

![Settings — Manual Override with Mark as Running and Mark as Stopped](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/settings-manual-override.png)

---

## Settings — Notifications & Alerts

The **System** subsection: Web Push notifications for this device (with a Test Notification button), low-fuel alerting with an adjustable percentage threshold, a global toggle for the fuel-projection panel and low-fuel alerts, and a **Total Runtime** control to manually set the lifetime run-hours odometer (saved to disk; tracked-state only — it never touches the relay).

![Settings — push notifications, low-fuel alert threshold, fuel projection toggle, and total-runtime override](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/settings-notifications.png)

---

## Settings — Log Viewer

Switch the Event Log panel between the curated event store (**Events**) and a live tail of the raw application log (**App Log**), and choose whether routine successful (2xx/3xx) request lines appear — errors (4xx/5xx) are always shown.

![Settings — Log Source toggle and Routine HTTP filter](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/log-viewer.png)

---

## Settings — Reset

Three scoped reset actions: **Reset Prefs** (clears this browser's saved preferences only), **Restart App** (restarts the service; the generator and relay are unaffected), and **Factory Reset** (wipes the app's memory — event log, logs, lifetime run-hours, fuel/alert settings — while preserving login and server config).

![Settings — Reset Prefs, Restart App, and Factory Reset](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/reset.png)

---

## Self-Updater — Staged & Verified

The in-app updater after downloading a release: file paths validated (no traversal, no secret/cert targets), version string checked, and a deployment plan shown. Nothing has changed yet — the update is staged and ready to apply.

![Update modal — staged and verified, ready to apply](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/updater-staged.png)

---

## Self-Updater — Complete

After applying: the atomic file swap succeeded, the app re-execed into the new version, and the modal confirms the update completed successfully.

![Update modal — update completed successfully](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/updater-complete.png)

---

For a walkthrough of what each control does, see the **[Web UI Guide](Web-UI-Guide)**.
