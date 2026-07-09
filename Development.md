# Development / Dev Launcher

> ## ⚠️ FOR DEVELOPMENT USE ONLY — DO NOT RUN ON A LIVE DEVICE
>
> `dev.sh` and `tools/dev.py` are **local development tools**. They exist to run the
> GeneratorPi web app on a laptop/desktop with **mocked GPIO** so you can work on the UI
> and API **without any Raspberry Pi and without ever touching a relay or a generator**.
> They are **NOT** part of the shipped app, are **NOT** in the updater manifest, and must
> **never** be installed on, or run against, a real GeneratorPi device.

`dev.sh` is a small convenience wrapper around the Python harness `tools/dev.py`. Together
they let a developer start, stop, restart, inspect, and tail a throwaway local instance of
the app with a single command.

---

## What it is (and what it is NOT)

`tools/dev.py` **mocks `gpiozero` in `sys.modules` before the app is imported**, so the
relay `OutputDevice` that `generator_control.py` builds at import time is a harmless mock.
No real GPIO pin is ever driven and **the physical relay can never be actuated** from the
dev harness. It then configures the app for local development (a known `dev` API key, plain
HTTP by default, a `dev` Basic-auth user, a relaxed brute-force limiter, and a fast system
sampler cadence) and serves it via the app's own production server path.

The **SYSTEM drawer metrics are 100% real** — CPU / MEM / LOAD / TEMP / Wi-Fi are read from
`/proc` and sysfs on your dev box. `VOLTAGE` / `THROTTLE` come from `vcgencmd` (Pi-only), so
off-Pi they honestly read `null` — nothing is faked.

`dev.sh` is **NOT** a deployment tool. Production installs happen via `setup.sh` / the
self-updater on the Pi. `dev.sh` and `tools/dev.py` are committed to the repo for developer
convenience but are deliberately excluded from `SHIPPED_FILES` / `manifest.json`, so the
in-app updater will never download or install them onto a device.

---

## 🔒 Security — why this is development-only

Read this before you run it:

- **It can DISABLE AUTHENTICATION.** The `--no-auth` flag turns off auth entirely: every
  request is served without any credentials. That is fine for a throwaway UI test on your
  own machine and **catastrophic anywhere else**.
- **It binds `0.0.0.0` by default.** The server listens on **all interfaces**, so it is
  reachable from your LAN (and over Tailscale, e.g. from a phone) for on-device testing.
  That reach is intended for a **trusted network only**.
- **It defaults to plain HTTP** (no TLS) with a **well-known throwaway credential**
  (see below).

**Therefore: never expose the dev server to the public internet, never port-forward it, and
never run it on a real GeneratorPi device.** It is a convenience runner, not a hardened
deployment. All of the app's real hardening (self-signed HTTPS, strong per-user credentials,
strict rate limiting) is what runs in production — not this.

### The `dev` / `dev` default credential

For local browser testing the harness seeds a Basic-auth user **`dev`** with password
**`dev`**, and sets the API key to the literal string **`dev`**. This is an **intentional,
documented, local-only development credential** — it lives only in the dev process's memory,
is never written to `generator_control.env`, and never leaves your machine. The browser needs
it because the page's polling `fetch()` calls rely on the browser resending cached Basic
credentials (exactly like production); navigating once to `http://dev:dev@HOST:PORT/` caches
them. Override it with `--user` / `--pass` if you like. **Never reuse `dev`/`dev` anywhere
real.**

---

## Usage

Run everything from the repo root. With **no arguments** (or `help` / `-h` / `--help`),
`dev.sh` prints its usage and the development-only warning, then exits.

```
./dev.sh start   [--port N] [--host H] [--no-auth] [--ssl] [--user U] [--pass P]
./dev.sh stop    [--port N]
./dev.sh restart [--port N] [ ...same flags as start... ]
./dev.sh status  [--port N]
./dev.sh logs
```

### Subcommands

| Subcommand | What it does |
|------------|--------------|
| `start`    | Start a local dev server (prints the dev-only warning banner first). Byte-compiles the app first and refuses to launch on a syntax error. Refuses to start if a dev server is already tracked, or if the chosen port is already in use — so it will never disturb another server (e.g. a live one). |
| `stop`     | Gracefully stop the tracked dev server (SIGTERM, then SIGKILL if needed), then confirm the port is freed. |
| `restart`  | `stop` then `start` again with the given flags — a clean relaunch. The byte-compile check runs **before** stopping the running server, so a syntax error never leaves the dev box with nothing running. |
| `status`   | Report whether a dev server is running, its PID and URL, plus an independent check of the listen socket. |
| `logs`     | Tail the dev server console log (`dev.log`). |

### Flags (`start` / `restart`)

| Flag | Default | Meaning |
|------|---------|---------|
| `--port N` | `5000` | Listen port. |
| `--host H` | `0.0.0.0` | Bind address. `0.0.0.0` = all interfaces (reachable over LAN / Tailscale). Use `127.0.0.1` to keep it local-only. |
| `--no-auth` | *(off)* | **DEV ONLY** — disable authentication entirely; every request is served without credentials. |
| `--ssl` | *(off)* | Serve HTTPS via the app's own self-signed certificate path. Default is plain HTTP. |
| `--user U` | `dev` | Dev Basic-auth username. |
| `--pass P` | `dev` | Dev Basic-auth password. |
| `-h`, `--help` | | Show help and exit. |

### Examples

```bash
# Default: dev/dev Basic auth over plain HTTP on http://0.0.0.0:5000/
./dev.sh start

# No auth at all, on port 8080 (quick local UI poke)
./dev.sh start --port 8080 --no-auth

# Relaunch over the app's self-signed HTTPS cert
./dev.sh restart --port 5000 --ssl

# Keep it strictly local (loopback only), custom credentials
./dev.sh start --host 127.0.0.1 --user alice --pass s3cret

# Is it up? Then tail the log, then stop it
./dev.sh status --port 5000
./dev.sh logs
./dev.sh stop --port 5000
```

---

## State: `dev.pid` and `dev.log`

`dev.sh` tracks the running server with a pidfile **`dev.pid`** and captures the server's
console output to **`dev.log`**, both written to the **repo root** next to the script. Both
are gitignored, so they are never committed. After launch the tracked PID is **reconciled
against the real running Python harness** (validated by the process's executable name), and
every lookup is cross-checked against the listen socket — so `stop` / `restart` / `status`
always act on exactly the right process and the tracked state never drifts.

---

## How `dev.sh` relates to `tools/dev.py`

- **`tools/dev.py`** is the actual harness: it mocks GPIO, applies the dev-only config,
  seeds and runs the real system sampler, and serves the app. You *can* run it directly
  (`.venv/bin/python tools/dev.py --port 5000`), and it prints the same development-only
  warning on launch.
- **`dev.sh`** is a thin lifecycle wrapper around it: it resolves the repo venv, forwards
  your flags to `tools/dev.py`, launches it detached, and gives you `start` / `stop` /
  `restart` / `status` / `logs` with robust PID + socket tracking (via `dev.pid` / `dev.log`).

For most day-to-day work, use `dev.sh`. Reach for `tools/dev.py` directly only when you want
to run the harness in the foreground.

---

## See also

- **[[Configuration|Configuration]]** — the real, production-facing configuration options.
- **[[TLS & Security|TLS-&-Security]]** — how the app is actually hardened in production.
- **[[REST API|REST-API]]** / **[[API Reference|API-Reference]]** — the endpoints you'll be
  exercising against the dev server.
