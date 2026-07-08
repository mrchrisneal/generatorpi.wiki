<!-- file: Home-Assistant-Integration.md -->
# Home Assistant Integration

Wire GeneratorPi into Home Assistant as a **switch** plus **status and fuel sensors**, using
GeneratorPi's REST API. You get:

- a **binary sensor** for whether the generator is running,
- **sensors** for fuel level and total runtime,
- a **switch** to start/stop it.

> ⚠️ **Safety:** starting the generator physically cranks a real engine. Only wire the start
> command where a real start is intended, and make sure the area around the unit is clear.

---

## 1. Connection details

| | |
|---|---|
| Base URL | `https://<PI_HOST>:9400` — your Pi's IP or hostname (e.g. `raspberrypi.local`, a LAN IP, or a Tailscale IP) |
| TLS | GeneratorPi is **HTTPS-only** with a **self-signed cert**, so every call must set `verify_ssl: false` |
| Network | Home Assistant must be able to reach the Pi on port `9400` (same LAN, VPN, or Tailscale tailnet) |

Replace `<PI_HOST>` throughout with your Pi's actual address.

## 2. Authentication — API key

The API is protected by an API key (see the [[Configuration]] and [[REST API|REST-API]] pages).
Send it as the `X-API-Key` header (recommended) or a `?key=` query parameter. Store it in Home
Assistant's `secrets.yaml` so it isn't scattered through your config:

```yaml
# secrets.yaml
generatorpi_api_key: "your-generatorpi-api-key-here"
```

Then reference it as `!secret generatorpi_api_key` in the blocks below — never paste the raw key
into `configuration.yaml`.

## 3. Endpoints used

| Method | Path | Purpose |
|---|---|---|
| `GET`  | `/api/state`  | Snapshot used for all read-only entities: `running`, `fuel.fill_level`, `total_run_hours`, … |
| `POST` | `/api/start`  | **Starts the generator** ⚠️ |
| `POST` | `/api/stop`   | Stops the generator |

See the [[REST API|REST-API]] and [[API Reference|API-Reference]] pages for full schemas.

## 4. Home Assistant configuration

Add these three blocks to `configuration.yaml` (and the key to `secrets.yaml`).

### 4a. One polling resource → all read-only entities

The Pi is a low-power, single-core device, so poll **once** every 30 s and derive several entities
from that single `/api/state` response:

```yaml
rest:
  - resource: "https://<PI_HOST>:9400/api/state"
    method: GET
    verify_ssl: false
    scan_interval: 30
    timeout: 15
    headers:
      X-API-Key: !secret generatorpi_api_key
    binary_sensor:
      - name: "Generator Running"
        unique_id: generatorpi_running
        value_template: "{{ 'on' if value_json.running else 'off' }}"
        device_class: running
    sensor:
      - name: "Generator Fuel Level"
        unique_id: generatorpi_fuel_level
        value_template: "{{ value_json.fuel.fill_level | round(0) }}"
        unit_of_measurement: "%"
        state_class: measurement
      - name: "Generator Total Runtime"
        unique_id: generatorpi_total_runtime
        value_template: "{{ value_json.total_run_hours | round(1) }}"
        unit_of_measurement: "h"
        state_class: total_increasing
```

### 4b. Start / stop commands

```yaml
rest_command:
  generatorpi_start:
    url: "https://<PI_HOST>:9400/api/start"
    method: POST
    verify_ssl: false
    timeout: 15
    headers:
      X-API-Key: !secret generatorpi_api_key
  generatorpi_stop:
    url: "https://<PI_HOST>:9400/api/stop"
    method: POST
    verify_ssl: false
    timeout: 15
    headers:
      X-API-Key: !secret generatorpi_api_key
```

### 4c. A single Generator switch

Uses the binary sensor for state and the two commands for on/off:

```yaml
switch:
  - platform: template
    switches:
      generator:
        friendly_name: "Generator"
        value_template: "{{ is_state('binary_sensor.generator_running', 'on') }}"
        turn_on:
          action: rest_command.generatorpi_start
        turn_off:
          action: rest_command.generatorpi_stop
```

## 5. Apply and verify

1. Add the three blocks (`rest:`, `rest_command:`, `switch:`) to `configuration.yaml` and the key to
   `secrets.yaml`.
2. **Developer Tools → YAML → Check Configuration**, then **Restart** (or reload the REST and
   Template entities).
3. **Developer Tools → States**: `binary_sensor.generator_running` should read **off** when the
   generator is stopped, and the fuel/runtime sensors should populate.
4. Read-only sanity check from any device that can reach the Pi (does **not** start anything):
   ```bash
   curl -k -H "X-API-Key: $YOUR_API_KEY" https://<PI_HOST>:9400/api/state
   # -> {"running": false, ...}
   ```
   Do **not** `curl` `/api/start` unless you actually want the generator to run.

## 6. Troubleshooting

- **401 Unauthorized** — key missing/typo, or the header name isn't exactly `X-API-Key`.
- **Cert / SSL errors** — make sure `verify_ssl: false` is set on every block (self-signed cert).
- **Timeouts / "unavailable"** — a slow link to the Pi can spike; raise `timeout:` and/or
  `scan_interval:`, and confirm Home Assistant can reach the Pi.
- **Nothing at all** — confirm reachability (`ping <PI_HOST>`); the API is **HTTPS-only on :9400**
  (plain HTTP won't work). GeneratorPi auto-starts on boot; if it's down, its service is
  `generator_control`.

See also: [[Configuration]] · [[REST API|REST-API]] · [[TLS & Security|TLS-&-Security]] · [[Troubleshooting]]
