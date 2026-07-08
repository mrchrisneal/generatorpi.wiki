# Web UI Guide

The GeneratorPi web interface is a single, zero-dependency, self-contained HTML page containing all styles and script logic. It uses no external frameworks or asset requests, allowing it to load quickly over local network links.

The layout uses an industrial control-panel aesthetic:

![GeneratorPi Web UI](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/web-ui.png)

## Interface Overview

* **Power Switch Toggle**: Flip **up** to start the generator and **down** to stop it. Starts require a safety confirmation modal.
* **Odometer Display**: Displays lifetime accumulated run-hours (`total_run_hours`), ticking live while the engine is running.
* **Event Log Panel**: View the latest events recorded on disk. The panel has two tabs:
  * **Event Log**: Shows events like startup, relay triggers, and override clicks.
  * **App Log**: Displays an incremental real-time tail of `generator_control.log`.
* **Collapsible Drawers**: Three top-level sliding panels — **Fuel Projection**, **Advanced**, and **System** metrics.

---

## Fuel Projection Panel

The Fuel Projection drawer provides real-time estimates of tank depletion:

![Fuel Projection Drawer](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/fuel-projection.png)

* **Level Indicator**: Shows calculated percentage remaining.
* **Metrics Display**: Current drain rate, time remaining until low threshold, and projected time of depletion.
* **Refueling Input**: Fill and reading adjustment controls to recalibrate the drain rate.

---

## Advanced Drawer

The Advanced panel contains administrative actions and state corrections:

![Advanced Drawer](https://raw.githubusercontent.com/mrchrisneal/generatorpi/main/docs/screenshots/advanced-drawer.png)

* **Push Notifications**: Enable or disable Web Push alerts for the local browser.
* **Low-Fuel Alerts**: Set the percentage threshold (5–40%) that triggers low-fuel banners and push alerts.
* **Fuel Projection Toggle**: Disable this switch to hide the fuel tracking UI entirely.
* **Manual Override**: Correct the software running state without triggering the hardware relay. Use "Mark as Running" or "Mark as Stopped" if state tracking falls out of sync.
* **Maintenance Actions**:
  * **Restart Server**: Reload the Flask application process.
  * **Factory Reset**: Wipes SQLite databases, clears application logs, and resets running totals back to zero. Credentials inside `generator_control.env` are preserved.

---

## System Drawer

The **System** drawer is a separate top-level panel (not part of the Advanced drawer). It plots host performance history as client-rendered charts, with selectable 5m / 15m / 60m windows. It holds four panels:

* **COMPUTE**: CPU and memory utilization.
* **LOAD**: 1-minute and 5-minute load averages.
* **SENSORS**: SoC temperature, supply voltage, and throttling flags.
* **WLINK**: Wi-Fi signal strength (RSSI) and link quality.
