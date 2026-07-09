# API Reference

All requests must include authorization (either Basic Auth or an `X-API-Key` header). JSON request payloads require the `Content-Type: application/json` header.

---

## Control & State

### POST `/api/start`
Triggers the momentary relay sequence to start the generator.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true, "message": "Start sequence initiated in background"}
  ```
* **Failure Response (409 Conflict)**:
  ```json
  {"success": false, "message": "A relay sequence is already in progress"}
  ```

### POST `/api/stop`
Triggers the stop relay.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true, "message": "Stop command sent"}
  ```

### GET `/api/status`
Returns basic tracking data.
* **Response (200 OK)**:
  ```json
  {
    "running": false,
    "last_command": "stop",
    "last_start_time": "2026-07-05T19:31:00",
    "last_stop_time": "2026-07-05T20:04:00",
    "start_attempts": 1,
    "message": "Stop command sent",
    "current_run_started_at": null,
    "total_run_hours": 12.4
  }
  ```

### GET `/api/state`
Returns the full application state for the Web UI.
* **Response (200 OK)**:
  ```json
  {
    "running": false,
    "last_command": "stop",
    "last_start_time": "2026-07-05T19:31:00",
    "last_stop_time": "2026-07-05T20:04:00",
    "start_attempts": 1,
    "message": "Stop command sent",
    "current_run_started_at": null,
    "total_run_hours": 12.4,
    "fuel": {
      "fill_level": 100.0,
      "fill_run_hours": 8.0,
      "drain_rate": 6.4,
      "default_rate": 6.4
    },
    "alerts": {
      "alerts_on": true,
      "alert_threshold": 20,
      "fuel_enabled": true
    },
    "fuel_enabled": true,
    "push": {
      "supported": true,
      "reason": "ok",
      "vapid_public_key": "BJ...",
      "subscriptions": 2
    },
    "server_now": 1751745840.5
  }
  ```
  `push.reason` is one of `ok`, `library_missing` (py-vapid/http-ece not installed on the server),
  `no_keys` (no VAPID keypair configured), or `invalid_keys` (a configured VAPID key fails to parse).

### POST `/api/set_running`
Overrides the tracked engine state without operating the hardware relay.
* **Payload**:
  ```json
  {"running": true}
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "running": true}
  ```

### POST `/api/runtime/hours`
Manually sets (overrides) the lifetime run-hours odometer and persists it to disk. A tracked-state correction only — it never operates the relay or the engine. The value is clamped to `[0, 1000000]` and rounded to three decimals; the fuel projection is preserved across the change, and if the generator is running the current run is re-baselined so the live odometer reads the new value immediately. A missing, non-numeric, or non-finite (`Infinity`/`NaN`) value is rejected with `400 Bad Request`.
* **Payload**:
  ```json
  {"hours": 250.5}
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "total_run_hours": 250.5}
  ```

---

## Fuel Projection

### POST `/api/fuel/reading`
Records an observed fuel percentage, refining the linear drain rate estimation.
* **Payload**:
  ```json
  {"level": 48.0}
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "drain_rate": 6.1}
  ```

### POST `/api/fuel/rate`
Overrides the current fuel drain rate directly.
* **Payload**:
  ```json
  {"rate": 5.8}
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "drain_rate": 5.8}
  ```

### POST `/api/fuel/rate/reset`
Resets the estimated drain rate back to the code default.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true, "drain_rate": 6.4}
  ```

### POST `/api/fuel/fill`
Marks a refueling event.
* **Payload**:
  ```json
  {"level": 100.0}
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "success": true,
    "fuel": {
      "fill_level": 100.0,
      "fill_run_hours": 12.4,
      "drain_rate": 6.4,
      "default_rate": 6.4
    }
  }
  ```

### POST `/api/alerts`
Configures low-fuel warning threshold variables.
* **Payload**:
  ```json
  {
    "enabled": true,
    "threshold": 25,
    "fuel_enabled": true
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {
    "success": true,
    "alerts": {
      "alerts_on": true,
      "alert_threshold": 25,
      "fuel_enabled": true
    }
  }
  ```

---

## Web Push Alerts

### POST `/api/push/subscribe`
Saves a client browser's Web Push details.
* **Payload**:
  ```json
  {
    "endpoint": "https://fcm.googleapis.com/fcm/send/...",
    "keys": {
      "p256dh": "BL...",
      "auth": "5S..."
    }
  }
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "subscriptions": 3}
  ```

### POST `/api/push/unsubscribe`
Removes a Web Push subscription.
* **Payload**:
  ```json
  {"endpoint": "https://fcm.googleapis.com/fcm/send/..."}
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "subscriptions": 2}
  ```

### POST `/api/push/test`
Dispatches a test push notification to all active browser endpoints.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true}
  ```

---

## Logs & Performance

### GET `/api/events`
Queries entries from the SQLite log database (newest first).
* **Parameters**:
  * `limit` (optional, default: 100): Clamped range `1..1000`.
  * `before` (optional): Event sequence key (`seq`) ceiling.
  * `after` (optional): Event sequence key (`seq`) floor.
* **Event Types** (the `type` field):
  * `startup` — Application boot sequence completed.
  * `start` — Starter relay sequence initiated.
  * `start_complete` — Engine start cycle finished.
  * `start_rejected` — Starter command rejected (e.g. relay busy or already running).
  * `stop` — Stop relay sequence initiated.
  * `fuel` — Fuel level observation, drain rate calibration, or low-fuel alert.
  * `set_running` — Manual running state override triggered.
  * `restart` — Application soft restart triggered.
  * `factory_reset` — Database wipe and log truncation executed.
  * `update` — New version check or software update staged.
  * `push` — Test push notification sent.
* **Response (200 OK)**:
  ```json
  {
    "events": [
      {
        "seq": 45,
        "ts": 1751745840.123,
        "type": "fuel",
        "message": "Observed level 48% - drain rate now 6.1 %/hr"
      }
    ],
    "latest_seq": 45
  }
  ```

### GET `/api/system/history`
Returns system performance history metrics in a columnar layout to reduce packet sizes.
* **Parameters**:
  * `since` (optional): Unix timestamp filter to return only newer data points.
* **Column keys** (`cols` maps each key to a parallel array; index positions align with `t`):
  * `t` — sample time (Unix seconds).
  * `cpu` — CPU utilization (%).
  * `mem` — memory usage (%).
  * `load1`, `load5` — 1- and 5-minute load averages.
  * `temp` — SoC temperature (°C).
  * `volt` — undervoltage flag (`0`/`1`).
  * `thr` — throttled flag (`0`/`1`).
  * `rssi` — Wi-Fi signal strength (dBm).
  * `qual` — Wi-Fi link quality (%).
* **Response (200 OK)**:
  ```json
  {
    "cols": {
      "t": [1751745800.0, 1751745815.0],
      "cpu": [4.2, 5.1],
      "mem": [28.4, 28.4],
      "load1": [0.05, 0.08],
      "load5": [0.12, 0.11],
      "temp": [45.8, 46.1],
      "volt": [0, 0],
      "thr": [0, 0],
      "rssi": [-65, -64],
      "qual": [70, 72]
    },
    "count": 2,
    "sample_seconds": 15,
    "capacity": 240,
    "server_now": 1751745820.0
  }
  ```

### GET `/api/logs`
Returns incremental application log additions.
* **Parameters**:
  * `lines` (optional, default: 1000): Clamped range `1..1000`.
  * `since` (optional): File byte offset cursor. If the log file has rotated, the response sets `reset: true` and streams from the start.
* **Response (200 OK)**:
  ```json
  {
    "lines": [
      "2026-07-07 22:00:00 [INFO] Service started"
    ],
    "offset": 45892,
    "reset": false,
    "path": "generator_control.log"
  }
  ```

---

## Maintenance & Updates

### POST `/api/restart`
Triggers a soft restart of the Flask process.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true, "message": "Restarting - reconnecting shortly..."}
  ```

### POST `/api/factory-reset`
Wipes the SQLite database, clears application logs, and resets live run-hours.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true, "message": "Factory reset complete."}
  ```

### GET `/api/check-update`
Queries the repository for new releases.
* **Parameters**:
  * `fresh` (optional): Set to `1` to bypass caches and force a live request to GitHub.
* **Response (200 OK)**:
  ```json
  {
    "installed": "1.2.0",
    "latest": "1.2.1",
    "update_available": true
  }
  ```

### GET `/api/update/changelog`
Downloads the remote `CHANGELOG.md` file from the repository.
* **Response (200 OK)**:
  ```json
  {
    "changelog": "# Changelog\n...",
    "backup_dir": "/home/pi/generatorpi/backups"
  }
  ```

### GET `/api/update/status`
Queries progress of a running background update.
* **Response (200 OK)**:
  ```json
  {
    "phase": "staged",
    "message": "Ready to apply v1.2.1.",
    "progress": 0.85,
    "error": null,
    "systemd": true,
    "stage": 1,
    "counts": {
      "stage1": {"warn": 1, "err": 0},
      "stage2": {"warn": 0, "err": 0}
    },
    "missing_deps": [
      {"apt": "python3-py-vapid", "feature": "Web Push", "required": false}
    ],
    "deps_install_cmd": "sudo apt install -y python3-http-ece python3-py-vapid",
    "log": [
      "[DOWNLOADING] 12 files",
      "[BACKING UP] ok",
      "[STAGED] ok"
    ],
    "decide": {
      "allow_proceed": true
    }
  }
  ```
  `stage` tracks which stage (`1` preparation, `2` application) is active; `counts` tallies
  warnings/errors logged per stage. `missing_deps` lists manifest-declared dependencies not importable
  on this device (empty when everything needed is present), and `deps_install_cmd` is the copy-able
  `apt install` one-liner for them — the updater never runs it itself.

### POST `/api/update/start`
Triggers the update thread download phase.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true}
  ```
* **Failure Response (409 Conflict)**:
  ```json
  {"success": false, "message": "An update is already in progress."}
  ```

### POST `/api/update/decide`
Submits a proceed or revert decision to the update thread.
* **Payload**:
  ```json
  {"choice": "proceed"}
  ```
* **Success Response (200 OK)**:
  ```json
  {"success": true, "choice": "proceed"}
  ```

### GET `/api/update/result`
Returns the status and logs of the last completed file swap.
* **Response (200 OK)**:
  ```json
  {
    "pending": true,
    "status": "success",
    "version": "1.2.1",
    "log": "[APPLYING] stage 2 ok..."
  }
  ```

### POST `/api/update/result/ack`
Acknowledges the last update result and deletes result files from disk.
* **Payload**: None
* **Success Response (200 OK)**:
  ```json
  {"success": true}
  ```
