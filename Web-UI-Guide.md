# Web UI Guide

The GeneratorPi web interface is a single, zero-dependency, self-contained HTML page containing all styles and script logic. It uses no external frameworks or asset requests, allowing it to load quickly over local network links.

The layout uses an industrial control-panel aesthetic:

![GeneratorPi Web UI](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/web-ui.png)

## Interface Overview

* **Power Switch Toggle**: Flip **up** to start the generator and **down** to stop it. Starts require a safety confirmation modal.
* **Odometer Display**: Displays lifetime accumulated run-hours (`total_run_hours`), ticking live while the engine is running. The value can be corrected manually from **Settings → System → Total Runtime** (see below).
* **Event Log Panel**: View the latest events recorded on disk. The panel has two tabs:
  * **Event Log**: Shows events like startup, relay triggers, and override clicks.
  * **App Log**: Displays an incremental real-time tail of `generator_control.log`.
* **Modules & Settings**: collapsible panels below the main controls — a **Fuel Projection** module, a **System** metrics module, and a **Settings** drawer for overrides, notifications, log controls, and maintenance.

---

## Fuel Projection Panel

The Fuel Projection drawer provides real-time estimates of tank depletion:

![Fuel Projection Drawer](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/fuel-projection.png)

* **Level Indicator**: Shows calculated percentage remaining.
* **Metrics Display**: Current drain rate, time remaining until low threshold, and projected time of depletion.
* **Refueling Input**: Fill and reading adjustment controls to recalibrate the drain rate.

---

## Settings Drawer

The **Settings** drawer groups state corrections, notification preferences, log controls, and maintenance actions into labelled subsections.

### Manual Override

Re-sync the tracked state after operating the unit by hand:

![Settings — Manual Override](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/settings-manual-override.png)

* **Mark as Running / Mark as Stopped**: correct the software's running state when it falls out of sync. These update tracking **only** — they never crank or stop the engine or trigger the relay.

### System (Notifications & Alerts)

![Settings — Notifications and alerts](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/settings-notifications.png)

* **Push Notifications**: enable or disable Web Push alerts for this browser/device, with a **Test Notification** button.
* **Low-Fuel Alerts**: toggle low-fuel alerting and set the percentage threshold that triggers banners and push alerts.
* **Fuel Projection**: turn the fuel-projection panel and low-fuel alerts on or off for everyone.
* **Total Runtime**: manually set (override) the lifetime run-hours odometer — for example, to match the engine's own hour meter. Enter a value and press **Set**; it is saved to disk. Like the Manual Override controls it corrects the tracked value **only** — it never cranks or stops the engine or touches the relay — and it preserves the fuel projection (the tank gauge does not jump). Setting it while the generator is running re-baselines the current run so the odometer reads your value immediately.

### Log Viewer

![Settings — Log Viewer](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/log-viewer.png)

* **Log Source**: switch the Event Log panel between the curated event store (**Events**) and a live tail of the raw application log (**App Log**).
* **Routine HTTP**: show or hide routine successful (2xx/3xx) request lines in the App Log. Errors (4xx/5xx) are always shown.

### Reset

![Settings — Reset](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/reset.png)

* **Reset Prefs**: clear this browser's saved preferences (open/closed panels, chart layout, log filters). Does not affect the generator, server, or other devices.
* **Restart App**: restart the GeneratorPi service on the server; the page reconnects after a few seconds. The generator and relay are unaffected.
* **Factory Reset**: wipe the app's memory — event log, application logs, lifetime run-hours, and fuel/alert settings — back to factory defaults. Login and server config are preserved. **This cannot be undone.**

---

## System Module

The **System** module is a separate collapsible panel. It plots host performance history as client-rendered charts, with selectable 5m / 15m / 60m windows:

![System Metrics](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/system-metrics.png)

It holds four panels:

* **COMPUTE**: CPU and memory utilization.
* **LOAD**: 1-minute and 5-minute load averages.
* **SENSORS**: SoC temperature, supply voltage, and throttling flags.
* **WLINK**: Wi-Fi signal strength (RSSI) and link quality.
