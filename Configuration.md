# Configuration

All service parameters, credentials, and hardware options are controlled through the `generator_control.env` file, located in the application directory. [[Installation]] creates it from [`generator_control.env.example`](../../blob/main/generator_control.env.example). The example file shows 32 of the keys. This page lists all 123.

The file is a plain list of `KEY=value` lines. Blank lines and lines that start with `#` are comments. A key GeneratorPi does not recognize stays in the file untouched and has no effect, so a misspelled key name raises no error. A value that cannot be read as the right type is reported on startup, and the shipped default stands.

Every key whose default is a whole number also accepts `true`, `yes`, and `on` as `1`, and `false`, `no`, and `off` as `0`.

## Where a value comes from

Three layers can supply a setting, and they have a fixed order:

1. `generator_control.env` beats everything.
2. The **SETTINGS** page in the web interface beats the shipped default.
3. The shipped default applies when neither of the other two set the key.

A key pinned in the file therefore **locks** the matching control in the web interface. The control is disabled and carries the text `Set by <KEY> in generator_control.env`, and the API refuses a write to it with status 423. Only a small set of keys has a control at all, and each group below names them.

The **SETTINGS DEBUG** button at the bottom of the SETTINGS page prints every key. Each row carries the effective value, the shipped default, and which layer supplied it: `env`, `ui`, `generated`, `default`, or `overridden`. The groups in that printout are the groups on this page, in this order.

> [!IMPORTANT]
> The application reads this file once, at startup. Restart the service after any edit:
> `sudo systemctl restart generator_control`. The `NETWATCH_*` keys are the one exception, because
> a separate program reads them and picks up a change on its next check.

## Credential Management

Add users to the configuration using the format `USER_<username>=<password>`:

```
USER_chris=mysecretpassword
USER_alex=hispassword
```

On startup, GeneratorPi parses the plaintext passwords, hashes them using the scrypt algorithm, and rewrites the file in place. Plaintext values are replaced with their secure hash counterparts:

```
USER_chris=scrypt:32768:8:1$...
USER_alex=scrypt:32768:8:1$...
```

### Adding a User
1. Open `generator_control.env`:
   ```bash
   nano ~/generatorpi/generator_control.env
   ```
2. Append a user line with the plaintext password:
   ```
   USER_newperson=theirpassword
   ```
3. Restart the service to hash the password:
   ```bash
   sudo systemctl restart generator_control
   ```

### Removing a User
1. Open `generator_control.env` and delete the corresponding `USER_` line.
2. Restart the service:
   ```bash
   sudo systemctl restart generator_control
   ```

### Changing a Password
1. Open `generator_control.env`.
2. Locate the user line and replace the scrypt hash string with the new plaintext password:
   ```
   USER_chris=mynewpassword
   ```
3. Restart the service to hash the new password:
   ```bash
   sudo systemctl restart generator_control
   ```

## Secrets, and the keys GeneratorPi writes itself

The file holds every credential the application has, so it is kept readable by its owner only (mode `0600`). At startup GeneratorPi checks that and tightens the mode if it can. It refuses to start on a file it cannot read, and on a symbolic link. It also refuses a file that belongs to another user, unless it runs as `root`. See [[TLS & Security|TLS-&-Security]].

GeneratorPi supplies four values itself. Three of them it writes into this same file on first start, through an atomic rewrite. The fourth stays in the application's own database:

| Key | Where it comes from | Effect of clearing it |
| :--- | :--- | :--- |
| `API_KEY` | Written to the file when `API_KEY_ENABLED` is on and the value is empty | The next start writes a fresh key, and a caller with the old key is refused with status 401 |
| `VAPID_PUBLIC_KEY` | Written to the file when the push libraries are installed and the private key is empty | The next start writes a fresh pair |
| `VAPID_PRIVATE_KEY` | Written to the file when the push libraries are installed and the value is empty | Browsers subscribe again on their own |
| `SESSION_SECRET` | Held in the application's own database, and never written to the file | Browser sessions end at the next restart, and each device signs in again |

To rotate one of these keys, clear the value (leave `API_KEY=`) or delete the whole line, then restart. A duplicate `API_KEY` line is dropped on the next rewrite, and the first one wins, so a stray empty duplicate cannot blank a working key.

`NUT_PASSWORD` and every `USER_` hash are secrets too, and no route returns them. In the SETTINGS DEBUG printout a set secret reads as a fixed row of dots. Every secret gets the same width, so the printout gives away neither the length nor the first characters. The device reveals one named secret at a time, on an authenticated request. That is the only path a plaintext value takes out of the device.

> [!WARNING]
> Treat this file as the key to the generator. Anyone holding it can start the engine. Never commit
> it, never paste it into a bug report, and change the account passwords if it is exposed.

## Relay & start sequence

| Setting | Default | Description |
| :--- | :--- | :--- |
| `RELAY_PIN` | `27` | BCM GPIO pin number that drives the relay |
| `START_PRIME_PAIRS` | `1` | How many prime-and-start press pairs one start command performs. Allowed range 1-3 |
| `BUTTON_PRESS_DURATION` | `0.25` | Seconds the relay stays closed for one press |
| `PRIME_DELAY` | `0.75` | Seconds between the prime press and the start press |
| `RETRY_DELAY` | `5.0` | Seconds between one attempt and the next |

A start command presses the button, waits `PRIME_DELAY`, and presses again. The generator reports nothing back, so nothing here reacts to success or failure. `START_PRIME_PAIRS` is a count of pairs that always run in full, with `RETRY_DELAY` between them. Each pair is two presses, so a value of 2 sends four presses. The start button is also the stop button, so the extra presses can stop a unit that already started. The allowed range is 1 to 3; any other value, or a value that is not a number, is ignored and the default of 1 is used. A stop command is one press, and it uses `BUTTON_PRESS_DURATION` only.

> [!CAUTION]
> These five values drive a physical engine through a relay. A press held too long, or a prime delay
> that does not match the machine, can flood the engine or leave the button held down. Change them
> only against the generator's own manual, and test with the fuel valve closed.

[[Hardware & Wiring|Hardware-&-Wiring]] covers the pin header and the relay itself.

## Web server & service

| Setting | Default | Description |
| :--- | :--- | :--- |
| `HOST` | `0.0.0.0` | Address the web server binds to |
| `PORT` | `9400` | Port the web server listens on |
| `SERVICE_ENABLED` | `1` | Set to `0` when GeneratorPi does not run as a systemd service, the Pi's start-and-supervise system |
| `AUTOSTART` | `1` | Set to `0` when the service is not enabled to start at boot |

With either of the last two off, the self-updater skips every systemd step. It swaps the files in place and starts the new code by replacing its own process. The startup log prints both settings next to what systemd itself reports, so a mismatch between the two shows up there. See [[Self Updater|Self-Updater]].

## TLS

| Setting | Default | Description |
| :--- | :--- | :--- |
| `SSL_ENABLED` | `1` | `1` serves HTTPS, `0` serves plain HTTP |
| `SSL_CERT_DAYS` | `365` | Validity period, in days, of a certificate GeneratorPi generates |
| `SSL_RENEW_DAYS` | `30` | Days of remaining life at which the certificate is replaced |
| `SSL_CERT_MODE` | `auto` | `auto` generates and renews a self-signed certificate, `manual` uses the files you supply |
| `SSL_CERT_FILE` | `ssl_cert.pem` | Certificate path, relative to the application directory or absolute |
| `SSL_KEY_FILE` | `ssl_key.pem` | Private key path, relative to the application directory or absolute |
| `SSL_SAN` | *(empty)* | More names for a generated certificate, comma-separated, such as `DNS:gen.home,IP:192.168.1.50` |

In `manual` mode GeneratorPi never writes to the certificate or the key. It stops at startup when either file is missing. `SSL_RENEW_DAYS` then only decides when the log carries a warning that the certificate is due for renewal by hand. A value the application does not recognize is logged and treated as `auto`. `SSL_SAN` applies to generated certificates only. See [[TLS & Security|TLS-&-Security]].

## Authentication & rate limiting

| Setting | Default | Description |
| :--- | :--- | :--- |
| `API_KEY_ENABLED` | `1` | `1` accepts API-key authentication, `0` accepts a username and password only |
| `API_KEY` | *(generated)* | Key for machine callers, sent as `?key=` or the `X-API-Key` header |
| `RATE_LIMIT_MAX_FAILURES` | `5` | Failed authentications from one address before it is locked out |
| `RATE_LIMIT_LOCKOUT_SECONDS` | `300` | How long a locked-out address stays blocked, in seconds |
| `RATE_LIMIT_CLEANUP_SECONDS` | `600` | How often expired entries are purged, in seconds |
| `RATE_LIMIT_MAX_TRACKED_IPS` | `1000` | Cap on tracked addresses, which bounds the memory the limiter can use |

The limiter counts a wrong password and a wrong API key alike. While an address is locked out, every request from it is refused. One successful authentication clears that address's count. The address comes from the network connection itself, so a forwarded-address header cannot be used to pose as another client. [[REST API|REST-API]] covers how a caller presents a key or a password.

## Logging & event store

| Setting | Default | Description |
| :--- | :--- | :--- |
| `LOG_FILE` | `generator_control.log` | Log file path, relative to the application directory or absolute |
| `LOG_MAX_BYTES` | `10485760` | Size at which the log rotates, in bytes (10 MB) |
| `LOG_BACKUP_COUNT` | `3` | How many rotated log files are kept |
| `LOG_LEVEL` | `INFO` | One of `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL` |
| `EVENT_LOG_DB` | `events.db` | SQLite database file for events and saved state |
| `EVENT_LOG_MAX` | `10000` | Cap on stored events, oldest evicted first |
| `NOTIFICATION_MAX` | `500` | Cap on stored in-app notifications, oldest evicted first |

`DEBUG` writes a line for each internal step, and that includes every relay press. On an SD card, `INFO` is the level to return to once a fault is found.

## Web push

| Setting | Default | Description |
| :--- | :--- | :--- |
| `VAPID_PUBLIC_KEY` | *(generated)* | Public key the browser subscribes with |
| `VAPID_PRIVATE_KEY` | *(generated)* | Signing key for outgoing pushes, and a secret |
| `VAPID_SUBJECT` | `mailto:admin@localhost` | Contact address sent to the push service with each message |
| `SUBSCRIPTION_MAX` | `100` | Cap on stored device subscriptions, oldest evicted first |

VAPID is the scheme that lets a push service tell which server sent a message. GeneratorPi generates the pair on first start, once the three optional push libraries are installed: `py-vapid`, `http-ece`, and `requests`. Push stays off while any of them is missing, and the application runs as normal. See [[Web Push Notifications|Web-Push-Notifications]].

## Generator profile

| Setting | Default | Description |
| :--- | :--- | :--- |
| `GENERATOR_PROFILE` | *(empty)* | Catalog profile id for the connected machine, such as `powermate-pm9400e` |

Empty means the model comes from the picker on the SETTINGS page, which saves its choice to a separate override file. Setting a valid id here overrides that file and locks the picker. The shipped catalog holds `champion-100814`, `duromax-xp12000eh`, `generac-gp8000e`, `powermate-pm9400e`, and `westinghouse-wgen7500`. An id that matches no profile is logged as ignored, and the picker stays usable. The model then comes from the override file, or from the shipped default.

## Persistence

| Setting | Default | Description |
| :--- | :--- | :--- |
| `PERSIST_INTERVAL_SECONDS` | `120` | Seconds between the throttled writes to the SD card, floored at 30 |

One period covers three savings: the batch of detection samples, the fuel-level history, and the run-state heartbeat. That heartbeat is what lets the application recover its state after a power cut. The learned baseline saves at three times this period. A larger value means fewer card writes, and a crash then costs up to that many seconds of throttled data. Sample rates are separate keys, so low-fuel and detection response times do not change with this one.

## Fuel monitoring

| Setting | Default | Description |
| :--- | :--- | :--- |
| `FUEL_MONITOR_SECONDS` | `60` | Seconds between fuel-projection checks, floored at 5 |
| `FUEL_HISTORY_POINTS` | `1440` | Points held for the fuel graph, about 24 hours at 60 seconds |

The same loop that checks the projection appends one fuel-level point while the generator runs. See [[Fuel Projection & Alerts|Fuel-Projection-and-Alerts]].

## Host metrics

| Setting | Default | Description |
| :--- | :--- | :--- |
| `SYSTEM_HISTORY_SECONDS` | `15` | Seconds between samples of the Pi's own metrics, floored at 5 |
| `SYSTEM_HISTORY_POINTS` | `240` | Points held in memory, about one hour at 15 seconds |
| `SYSTEM_TEMP_PATH` | *(empty)* | File to read the CPU temperature from, or empty to find it automatically |
| `SYSTEM_WIFI_IFACE` | *(empty)* | Wireless interface for the signal strength, such as `wlan0`, or empty to use the first one found |

GeneratorPi keeps this history in memory and writes none of it to the card. The same cadence drives the power-source sampling, so it also sets how quickly the device can see a change of power source.

## UPS / NUT

| Setting | Default | Description |
| :--- | :--- | :--- |
| `NUT_ENABLED` | `0` | `1` reads the UPS on every sample, `0` leaves it alone |
| `NUT_HOST` | *(empty)* | Host name or address running `upsd`, the program that serves UPS readings |
| `NUT_PORT` | `3493` | TCP port of `upsd`, in the range 1 to 65535 |
| `NUT_UPS_NAME` | `ups` | Name the UPS is registered under, at most 64 characters |
| `NUT_TIMEOUT` | `2.0` | Seconds one read may take, in the range 0.1 to 10.0 |
| `NUT_FAIL_STREAK` | `3` | Failed reads in a row before a fault may be declared |
| `NUT_STALE_SECS` | `90.0` | Seconds without a good read before a fault may be declared |
| `NUT_USERNAME` | *(empty)* | Login name, at most 64 characters, or empty to read anonymously |
| `NUT_PASSWORD` | *(empty)* | Login password, at most 128 characters, and a secret |
| `NUT_MOCK` | *(empty)* | Development aid: `line`, `generator`, or `cycle` feeds invented readings and no socket is opened |

NUT is Network UPS Tools, the software that reads a UPS and serves its values on the network. GeneratorPi only ever reads: it lists and gets values, and it sends no command, so it cannot control the UPS.

Both fault conditions must hold together before the POWER screen reports a fault, so a single slow read raises nothing. A host name or a login with a space or a control character in it is refused. `NUT_MOCK` takes the three names above, and any other non-empty value behaves as `line`.

The SETTINGS page writes `NUT_ENABLED`, `NUT_HOST`, `NUT_PORT`, `NUT_UPS_NAME`, `NUT_TIMEOUT`, `NUT_USERNAME`, and `NUT_PASSWORD`. The rest of this group is file-only. The page checks a value against the same ranges, and a value outside its range is refused with a message that names the range. See [[Integrations]].

## PZEM power monitor

| Setting | Default | Description |
| :--- | :--- | :--- |
| `PZEM_ENABLED` | `0` | `1` reads the energy meter on every sample, `0` leaves it alone |
| `PZEM_PORT` | `/dev/ttyUSB0` | Serial device the meter's adapter appears as, at most 128 characters |
| `PZEM_ADDRESS` | `248` | Address of the meter on the serial bus, in the range 1 to 248 |
| `PZEM_TIMEOUT` | `0.5` | Seconds one read may take, in the range 0.1 to 2.0 |
| `PZEM_FAIL_STREAK` | `3` | Failed reads in a row before a fault may be declared |
| `PZEM_STALE_SECS` | `90.0` | Seconds without a good read before a fault may be declared |
| `PZEM_PROOF_MAX_AGE_SECS` | `25.0` | How recent a reading must be to prove where power is flowing |
| `PZEM_MOCK` | *(empty)* | Development aid: `line`, `generator`, `outage`, or `cycle` feeds invented readings and no port is opened |

The PZEM-004T is an inline meter, and it measures line frequency: the signal that separates a generator from the grid most sharply. GeneratorPi reads its input registers and nothing else, so it cannot configure or reset the meter. The reader needs the optional `pyserial` package, available as `python3-serial`, and the source reports itself unavailable without it.

The two freshness settings answer different questions, and they sit far apart on purpose. `PZEM_STALE_SECS` asks whether the meter is gone for good. `PZEM_PROOF_MAX_AGE_SECS` asks whether power is flowing at this moment, and an answer that strong is held to about two sample periods. `PZEM_PORT` accepts a `/dev/tty*` device or a `/dev/serial/by-id/` link. `PZEM_MOCK` takes the four names above, and any other non-empty value behaves as `line`.

The SETTINGS page writes `PZEM_ENABLED`, `PZEM_PORT`, `PZEM_ADDRESS`, and `PZEM_TIMEOUT`. The rest of this group is file-only. See [[Integrations]].

## Sensor wiring

| Setting | Default | Description |
| :--- | :--- | :--- |
| `PZEM_TAP_POINT` | `unknown` | Where the energy meter is wired |
| `NUT_TAP_POINT` | `unknown` | Which side the UPS is fed from |
| `PZEM_DRAW_FLOOR_A` | `0.25` | Amps above which the meter counts as feeding real load, in the range 0.01 to 10.0 |

Both tap points take one of `unknown`, `generator_output`, `line`, `downstream_transfer`, or `branch`. Any other value reads as `unknown`, and `unknown` keeps every wiring rule inert. The two are separate facts. An install can have a line-side UPS and a meter on the generator's output, and the same reading then means opposite things.

The default draw floor comes from a measurement on real hardware. An energized meter with nothing plugged in read `0.000 A`, and the lightest real load read `1.722 A`. Any value in that gap works.

> [!IMPORTANT]
> These three keys have no control on the SETTINGS page. `generator_control.env` is the route an
> operator has. The endpoint `POST /api/topology/settings` also accepts them from an authenticated
> caller, and a value it saves is reported as `overridden` in the SETTINGS DEBUG printout.

[[Integrations]] explains how to answer the tap-point question from the wiring, and [[Power View Guide|Power-View-Guide]] covers what each answer lets the classifier prove.

## Vibration sensor

| Setting | Default | Description |
| :--- | :--- | :--- |
| `VIBRATION_ENABLED` | `0` | `1` samples the sensor on every poll, `0` leaves it alone |
| `VIBRATION_PIN` | `17` | BCM GPIO pin the sensor's output is wired to, in the range 0 to 27 |
| `VIBRATION_ACTIVE_HIGH` | `1` | `1` for a module that drives its output high while shaking, `0` for one that idles high |
| `VIBRATION_SAMPLE_BURST` | `24` | Reads per poll, clamped to the range 1 to 64 |
| `VIBRATION_SAMPLE_INTERVAL_MS` | `3` | Milliseconds between those reads, clamped to the range 0.0 to 8.0 |
| `VIBRATION_FAIL_STREAK` | `3` | Failed reads in a row before a fault may be declared |
| `VIBRATION_STALE_SECS` | `90.0` | Seconds without a good read before a fault may be declared |
| `VIBRATION_MOCK` | *(empty)* | Development aid: `running`, `off`, or `cycle` feeds invented readings and no pin is opened |

A vibration switch pulses. Its output flicks on and off while the engine shakes, so one instant read can land in a gap between pulses. Each poll therefore takes a short burst of reads and counts any active one as vibration. At the defaults that burst spans about 70 milliseconds, and the reader clamps both numbers, so a mis-set value cannot stall the poll.

`VIBRATION_PIN` is refused when it equals `RELAY_PIN`, and the sensor is opened as an input, so this channel can never drive the relay's pin.

The SETTINGS page writes `VIBRATION_ENABLED`, `VIBRATION_PIN`, and `VIBRATION_ACTIVE_HIGH`. The rest of this group is file-only. See [[Integrations]].

## Power-source detection

| Setting | Default | Description |
| :--- | :--- | :--- |
| `DETECT_ENABLED` | `1` | `1` classifies the power source from whatever telemetry arrives, `0` skips it |
| `DETECT_WINDOW` | `12` | Samples in the rolling window the verdict is scored over, about 3 minutes at 15 seconds |
| `DETECT_TRAIN_TARGET_HOURS` | `168` | Hours of clean line power that count as a fully mature baseline |
| `DETECT_HISTORY_POINTS` | `1440` | Classified points held in memory, about 6 hours at 15 seconds |
| `DETECT_SAMPLE_RETENTION_DAYS` | `7` | Days of raw samples kept on disk, floored at 1 |
| `DETECT_SAMPLE_MAX_ROWS` | `120000` | Row cap on that table, a second bound below the age limit |
| `DETECT_SAMPLE_MAX_POINTS` | `800` | Most points one timeline request may return, floored at 1 |
| `DETECT_PIN_HOURS_LINE` | `80` | Hours of confirmed line power kept safe from eviction |
| `DETECT_PIN_HOURS_RARE` | `10` | Hours kept for each of the rare classes, generator and outage |
| `DETECT_PIN_MAX_ROWS` | `100000` | Total cap on rows kept safe from eviction |
| `DETECT_ALERTS_ENABLED` | `1` | `1` pushes on a confirmed change of power source, `0` observes in silence |
| `DETECT_ALERT_HOLD_POLLS` | `3` | Polls a new source must hold before an alert fires, floored at 1 |
| `DETECT_ALERT_MIN_EVIDENCE` | `0.6` | Strength of evidence an alert needs, on a 0 to 1 scale |
| `DETECT_FEATURE_CACHE` | `1` | `1` reuses saved training features, `0` recomputes all of them each time |
| `DETECT_FEATURE_CACHE_MAX_ROWS` | `40000` | Row cap on that cache, about 50 MB on disk |

The classifier is arithmetic over telemetry the monitor loop already collected. It reads a UPS, an energy meter, and a vibration sensor in whatever combination is fitted, and one live instrument is enough. Nothing in this path can reach the relay: an outage raises an alert and never an action.

When you confirm a period on the POWER screen, GeneratorPi stores a label. The model then trains on the raw samples underneath that label, so those samples are pinned and the age limit skips them. A label whose evidence aged out teaches the model nothing. Each pin budget is a rolling window per class, newest first. The two are split because line power is nearly the whole record, while a generator run or an outage is rare.

`DETECT_ALERT_MIN_EVIDENCE` measures how hard the signals point at the verdict. It is a separate number from the confidence percentage on screen, which also folds in how many sources voted and how mature the baseline is. See [[Power Source Detection|Power-Source-Detection]].

## Classifier training

| Setting | Default | Description |
| :--- | :--- | :--- |
| `RETRAIN_NICE` | `19` | Scheduling priority of the training thread, where 19 is the kindest |
| `RETRAIN_YIELD_MS` | `2` | Milliseconds the fit sleeps between rounds so requests still get answered |
| `RETRAIN_MAX_SECONDS` | `180` | Ceiling on one interactive fit, where `0` removes the ceiling |
| `RETRAIN_FULL_MAX_SECONDS` | `14400` | Ceiling on a rebuild from scratch, where `0` removes the ceiling |
| `RETRAIN_FULL_YIELD_MS` | `20` | Milliseconds a rebuild sleeps between rounds |
| `RETRAIN_FULL_INTERVAL_HOURS` | `168` | Hours between scheduled rebuilds, where `0` leaves only rebuilds you ask for |
| `BROWSER_TRAINING_ENABLED` | `1` | `1` lets a signed-in browser fit the model too, `0` removes both browser routes |
| `MODEL_VERIFY_WINDOWS` | `500` | Labelled windows a submitted model is scored over before it can be adopted |
| `MODEL_SUBMIT_RATE` | `0.0167` | Refill rate for the submission allowance, in submissions per second, about one a minute |
| `MODEL_SUBMIT_BURST` | `3` | How many submissions can arrive back to back before the rate applies |

Training is the heaviest work GeneratorPi does, and it runs on the same single processor core as the web server. The two ceilings are separate because the jobs are different sizes. An interactive fit follows a label edit with somebody waiting on it, and only has to fold in what is new. A rebuild re-derives every feature the device ever recorded, which takes far longer than three minutes. Under the interactive ceiling a rebuild would therefore never finish at all. GeneratorPi abandons a fit that runs out of time, and the previous model stays in use.

With `BROWSER_TRAINING_ENABLED` off, both browser routes answer 404, and the device carries on training to its own schedule. The device never trusts a submitted model as sent. It rebuilds the model under its own layout and scores it on features it extracts itself, over windows drawn at random. It adopts the result only on a clear improvement. `MODEL_VERIFY_WINDOWS` is what holds the cost of that judgment fixed. All callers share one submission allowance, because the resource under protection is the single core.

The SETTINGS page writes `BROWSER_TRAINING_ENABLED`. The rest of this group is file-only.

## Display

| Setting | Default | Description |
| :--- | :--- | :--- |
| `POWER_VIEW_ENABLED` | `1` | `1` shows the POWER screen, `0` hides the tab |

This setting is presentation only, and it applies to the whole device. Every browser sees the same result. The classifier carries on, `/api/status` is unchanged, and Home Assistant sees no difference. The history therefore has no gap in it when the screen comes back. `DETECT_ENABLED` is the control that stops the classifier. The SETTINGS page writes this key.

## Wi-Fi link watchdog

These keys belong to `gp-netwatch`, the optional service that recovers a dead Wi-Fi link. The application itself never reads them. They are listed in the SETTINGS DEBUG printout so that every tunable value on the device is answerable from one place.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `NETWATCH_INTERVAL` | `60.0` | Seconds between probes of the router, in the range 5.0 to 900.0 |
| `NETWATCH_MISS_THRESHOLD` | `3` | Missed probes in a row before the link counts as dead, in the range 1 to 100 |
| `NETWATCH_RESCAN_ENABLED` | `1` | `1` enables step 1, which scans for networks and joins again |
| `NETWATCH_RESCAN_AFTER_SECONDS` | `180` | Seconds of continuous outage before step 1 runs, in the range 30 to 86400 |
| `NETWATCH_BOUNCE_ENABLED` | `1` | `1` enables step 2, which takes the interface down and back up |
| `NETWATCH_BOUNCE_AFTER_SECONDS` | `360` | Seconds of continuous outage before step 2 runs, in the range 30 to 86400 |
| `NETWATCH_DRIVER_RELOAD_ENABLED` | `1` | `1` enables step 3, which unloads the Wi-Fi driver and loads it again |
| `NETWATCH_DRIVER_RELOAD_AFTER_SECONDS` | `600` | Seconds of continuous outage before step 3 runs, in the range 30 to 86400 |
| `NETWATCH_DRIVER_RELOAD_LIFETIME_CAP` | `2` | Driver reloads allowed per boot, in the range 0 to 10 |
| `NETWATCH_REBOOT_ENABLED` | `0` | `1` enables step 4, which reboots the Pi |
| `NETWATCH_REBOOT_AFTER_SECONDS` | `1200` | Seconds of continuous outage before step 4 runs, in the range 60 to 86400 |
| `NETWATCH_REBOOT_MIN_INTERVAL_HOURS` | `6.0` | Hours between reboots, in the range 0.25 to 168.0 |
| `NETWATCH_REBOOT_MAX_ATTEMPTS` | `3` | Reboots allowed for one outage before it gives up and stays up, in the range 0 to 20 |
| `NETWATCH_INTERNET_ENABLED` | `1` | `1` also tests whether traffic reaches the internet |
| `NETWATCH_INTERNET_TARGETS` | `1.1.1.1,1.0.0.1,8.8.8.8,google.com` | Comma-separated addresses to test, of which at most eight are used |
| `NETWATCH_INTERNET_TIMEOUT` | `2` | Seconds allowed per address, in the range 1 to 10 |
| `NETWATCH_RUN_STATE_MAX_AGE` | `300` | Seconds a published run state stays usable before it reads as unknown, in the range 30 to 86400 |

`gp-netwatch` re-reads this file whenever it changes, so an edit takes effect on its next probe with no restart. A value outside its range is clamped to the nearer end and the clamp is logged. A value it cannot read at all is refused, and the last good value is kept.

The four steps are a ladder, lightest first, and `gp-netwatch` forces their thresholds into order as it loads them. A reboot threshold set below the bounce threshold is raised, so the cheap step still comes first. Each step runs at most once per outage, and one step at most per probe.

The internet test is a one-way signal. A success proves the link carries traffic end to end and resets the ladder. A failure is ignored, because during a grid outage the internet provider is often down while the local link is healthy.

> [!WARNING]
> Step 4 reboots the Pi. It is off by default, and it is refused outright unless GeneratorPi is
> publishing a definite "stopped" run state, because rebooting mid-run would cut the controller off
> from a running engine. An absent or stale signal reads as unknown, and unknown refuses.

[[Link Watchdog|Link-Watchdog]] describes the ladder, the guards, and the record it keeps.

## Other

These keys have no group of their own, and the SETTINGS DEBUG printout gathers them under **Other**.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `SESSION_SECRET` | *(empty)* | Signing key for browser session cookies, and a secret |
| `NOTIFY_INBOUND_ALLOW_BYPASS_QUIET` | `0` | `1` lets an outside caller send through the quiet window |
| `NOTIFY_INBOUND_RATE` | `1` | Refill rate for the inbound allowance, in calls per second |
| `NOTIFY_INBOUND_BURST` | `5` | How many inbound calls can arrive back to back before the rate applies |
| `WEBHOOK_MAX` | `5` | Cap on the number of outbound webhook destinations |
| `WEBHOOK_TIMEOUT_CONNECT` | `4` | Seconds allowed to reach a destination |
| `WEBHOOK_TIMEOUT_READ` | `6` | Seconds allowed for its reply |
| `WEBHOOK_MAX_RESP_BYTES` | `2048` | Bytes of the reply read, since the body is never used |
| `WEBHOOK_ALLOW_PRIVATE` | `1` | `1` permits destinations on your own network, such as a self-hosted receiver |
| `WEBHOOK_LOCKED` | `0` | `1` makes the webhook list read-only, for a hardened install |

Empty is the normal state of `SESSION_SECRET`: GeneratorPi generates one and keeps it in its own database. Setting a value here pins it, which is what lets sessions survive a factory reset of that database. Changing the value signs every browser out at once, on every device.

`POST /api/notify` is how another program raises a notification on the device. Each accepted call fans out to every subscribed browser and every webhook, so the allowance above bounds that amplification. It applies to that route only, and GeneratorPi's own alerts pass it by. The quiet window is the period that holds notifications silent. An outside caller can ask to ignore it only while `NOTIFY_INBOUND_ALLOW_BYPASS_QUIET` is on.

Webhook destinations themselves are managed on the SETTINGS page, and the keys above are the bounds that page works within. A destination must be an `https` address. Addresses on your own network are permitted while `WEBHOOK_ALLOW_PRIVATE` is on, and cloud metadata, link-local, multicast, and reserved addresses are blocked either way. With `WEBHOOK_LOCKED` set, the card shows the same lock text as any other pinned control and every write is refused.

## Values read from the process environment

Nine more values come from the process environment at startup, and `generator_control.env` does not reach them. The service unit is the place to set one, and each default suits a Raspberry Pi Zero 2 W.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SERVE_THREADS` | `8` | Threads the web server starts with |
| `SERVE_MAX_THREADS` | `24` | Cap on that pool, so a flood of connections cannot exhaust memory |
| `SERVE_TIMEOUT` | `10` | Seconds a connection may send or receive nothing before it is dropped |
| `SERVE_SHUTDOWN_TIMEOUT` | `2` | Seconds allowed for in-flight requests to finish during a restart |
| `SESSION_MAX_AGE_DAYS` | `30` | Days a browser session lasts, clamped to the range 1 to 365 |
| `SESSION_RENEW_WITHIN_DAYS` | `7` | Days of remaining life at which a session is renewed, clamped to the range 1 to 365 |
| `AUTH_CACHE_TTL` | `60` | Seconds a verified password stays cached, where `0` runs the slow hash check on every request |
| `SSE_HEARTBEAT_SECS` | `5` | Seconds between keep-alive messages on the live update stream |
| `MAX_SSE_STREAMS` | `5` | Live update streams served at once, above which a client is answered 503 and stays on polling |

`SESSION_SECRET`, `NUT_MOCK`, `PZEM_MOCK`, and `VIBRATION_MOCK` are read from both places. The process environment is checked first for `SESSION_SECRET`, and the settings file is checked first for the three development aids.
