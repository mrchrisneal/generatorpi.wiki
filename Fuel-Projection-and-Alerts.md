# Fuel Projection & Alerts

Since the Powermate PM9400E generator does not have a telemetry link to report physical fuel levels, GeneratorPi uses a software-based linear drain model to estimate fuel consumption and warn before the tank is empty.

## The Fuel Projection Model

The system assumes fuel depletion is proportional to the engine runtime hours. The remaining fuel percentage is calculated using the formula:

```
projected_level = fill_level − drain_rate × (total_run_hours − fill_run_hours)
```

* `fill_level`: The fuel tank percentage recorded during the last refueling action (defaults to 100.0).
* `fill_run_hours`: The lifetime odometer reading (`total_run_hours`) at the moment of refueling.
* `drain_rate`: The fuel consumption rate in percentage points per hour (defaults to 6.4 %/hr).

> **Note:** The projection depends on the *difference* `total_run_hours − fill_run_hours` (run-hours since the last fill), not the absolute odometer. Manually overriding the odometer via **Settings → System → Total Runtime** shifts `fill_run_hours` by the same amount, so this difference — and therefore the projected level — is preserved and the tank gauge does not jump.

---

## Calibration and Adjustments

To maintain projection accuracy, calibrate the drain rate using physical inspections:

### Submitting a Tank Reading
Record the actual fuel level when you visually inspect the tank:
* **Web UI**: Open the **Fuel Projection** drawer, enter the observed percentage, and submit.
* **REST API**: Send a POST request to `/api/fuel/reading` with the JSON payload `{"level": <observed_percent>}`.

The application blends the new reading 50/50 with the estimated drain rate. Frequent observations on a single tank help calibrate the estimator to match your generator's actual load profile.

### Setting or Resetting the Rate
* **Direct Override**: Set the drain rate directly via the REST API by sending `{"rate": <percent_per_hour>}` to `/api/fuel/rate`.
* **Standard Reset**: Revert the drain rate back to the code default (6.4 %/hr) by sending a POST request to `/api/fuel/rate/reset`.

---

## Refueling ("Add Gas")

When adding fuel, mark the fill event to set a new baseline:
1. Open the **Fuel Projection** drawer.
2. Select **Add Gas**.
3. Specify the final fill level (usually 100%).
4. Click **Refuel**.

The application writes the updated fill level to the SQLite database, logs a `fuel` event, and captures the current `total_run_hours` as the new baseline run hour mark. The calibrated drain rate is preserved.

---

## Low-Fuel Alerts

Enable and configure alerts via the **Advanced** drawer or the `/api/alerts` endpoint. 

* **Alert Threshold**: Adjustable between 5% and 40% (default: 20%).
* **Warning Banner**: An orange alert banner is shown at the top of the Web UI once the projected fuel level drops below the threshold.
* **Web Push Notifications**: A push notification is sent to all registered devices when the threshold is crossed. This alert is edge-triggered; it fires once on crossing the threshold and re-arms only after refueling.
