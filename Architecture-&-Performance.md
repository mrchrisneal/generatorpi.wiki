# Architecture & Performance

This page explains **why GeneratorPi is built the way it is** and details the optimizations that make
it responsive on very modest hardware. If you only read one design page, read this one.

## The one constraint that shapes everything

GeneratorPi is tuned for the hardware most people already have on hand — a **Raspberry Pi Zero 2 W**:

- **One modest CPU core.** Work cannot be thrown at more cores; anything that serializes on the CPU
  is felt immediately.
- **An onboard 2.4 GHz Wi-Fi radio that can be temperamental** — single-digit-millisecond pings one
  second, multi-second stalls the next, especially in a congested band.

Almost every non-obvious decision below falls out of that single reality: **do less work per request,
never let the weak core get dogpiled, and assume the link can stall at any moment.**

The app itself is a **single-file Flask application** (`generator_control.py`) — HTML/CSS/JS included.
That is deliberate: it makes the deploy trivial, the self-update an atomic file swap, and the whole
thing auditable in one read, with no build step on the Pi.

---

## 1. The networking poll queue (the centerpiece)

The browser continuously polls several endpoints — the generator's live **state**, the **event** log,
the raw **app-log** tail, and the **system** history for the charts. Naïvely firing those on
independent timers would pile concurrent TLS requests onto one CPU core over a flaky link, and the
control-critical status would end up stuck behind a large history fetch. So all polling goes through
**one queue** with these properties:

| Property | What it does | Why it matters on a Pi |
|---|---|---|
| **Single-flight** | Exactly one request is in flight at a time (`_pollActive`). | The weak core is never dogpiled by concurrent TLS handshakes. |
| **Priority** | `state` (0) beats `events`/`logs` (1) beats `sys` (2); unknown keys default to lowest (9). | The generator's live status is always the freshest thing on the wire. |
| **Coalescing** | At most one job per key sits in the queue; a newer same-key poll replaces the stale one. | No backlog of redundant identical requests builds up during a slow spell. |
| **Anti-starvation aging** | A job's *effective* priority improves by one level for every full refresh interval it has waited: `eff = base − floor(waited / refreshMs)`. Ties break FIFO. | A constantly re-fired high-priority `state` poll can **never** perpetually starve `events`/`logs`/`sys` — whatever has waited long enough ages to the front and gets its turn. When the link is fast (nothing waits long) it behaves as strict priority. |
| **Update/modal gating** | While an update runs or the update/result modal is open, only `state` polls pass. | The Pi isn't hammered mid-update, yet the header's ONLINE + latency stays live. |
| **One cadence knob** | Every poller uses a single `refreshMs`, localStorage-backed, clamped 1–30 s (default 3 s). | The link is never hit faster than one, user-controllable rate. |
| **Central request timeout** | Every request shares one generous `REQ_TIMEOUT_MS` (45 s) via `AbortController`; a job that hangs is aborted so the queue can't wedge. | A single stalled request can't freeze the whole UI on a bad link. |

The net effect: on a healthy link it's indistinguishable from "just poll everything," but the moment
the link gets slow, the queue keeps the generator status live and fair-shares the rest instead of
collapsing to a single endpoint.

---

## 2. Fast HTTPS on modest hardware

Early on, HTTPS on the Pi Zero 2 W was taking **2–7 seconds per request** under load. Three changes
took that to **sub-second**:

1. **ECDSA P-256 certificate instead of RSA-2048.** The self-signed cert is generated with an elliptic-curve
   key (`prime256v1`). An RSA-2048 TLS handshake is brutally expensive on a single Arm core; the
   ECDSA handshake is a fraction of the cost. *(Existing installs regenerate the cert as ECDSA on the
   next start; browsers prompt once to trust the new self-signed certificate.)*
2. **Threaded serving.** The server handles requests concurrently instead of one at a time, so a slow
   handshake no longer blocks every other request behind it.
3. **The poll-queue fairness** described above, so the client side stops generating self-inflicted
   contention.

Measured on the Pi: **8 concurrent TLS handshakes completed in 0.79 s**, where a single handshake alone
had been taking 2–7 s.

> **On the roadmap:** the dev server can't do HTTP **keep-alive** (it closes the connection after each
> response), so every request still pays a fresh handshake. Moving to a keep-alive-capable server is the
> next major performance step.

---

## 3. The self-updater (crash-safe by design)

Because the Pi is usually headless and remote, an update must **never** leave the app unreachable. The
in-app updater is built as a two-stage, verify-before-touch process:

1. **Stage 1 — fetch & verify (no changes yet).** Download the release files, check each against a
   **SHA-256 manifest**, compile-check the Python, and take a **backup** — all before anything on disk
   is modified. A go/no-go gate stops here if anything looks wrong.
2. **Stage 2 — atomic swap & restart.** Each file is swapped into place **atomically** (write-new →
   `os.replace`), the on-disk hashes are re-verified, and the app restarts. If any step fails, it **rolls
   back** from the backup automatically. A watchdog force-rolls-back an update that wedges.

Hard-won details baked in:

- **Socket release before re-exec.** On non-systemd installs the updater releases its listening socket
  (plus `SO_REUSEADDR` and a startup bind-retry) before `os.execv`, so the new process can rebind the
  port and actually come back — instead of failing to bind and staying down.
- **Executable bit preserved.** Shell scripts (`setup.sh`, `update.sh`) keep their `+x` across the swap.
- **Health-probe + secret denylist.** The updater probes the restarted app over the API to confirm it's
  serving the new version, and refuses to overwrite files whose names look like secrets.

The whole flow streams a live progress terminal so you can watch each file swap, the hash re-check, and
the restart handoff, ending in a clear "Application successfully updated to vX.Y.Z."

---

## 4. Other Pi-minded touches

- **Bounded event log.** History is SQLite-backed and **capped**, so disk use stays bounded on a small SD card.
- **Quiet by default.** Routine successful HTTP access logging is silenced (and filtered out of the in-app
  app-log view) so the signal isn't drowned by poll traffic.
- **In-memory performance history** for the SYSTEM charts — no disk churn to render the graphs.
- **Persisted UI state.** All UI preferences live in `localStorage`, so a reload restores your view
  without extra round-trips to the Pi.

---

## 5. Diagnosing the Wi-Fi itself

When the link *is* the problem, GeneratorPi ships a companion diagnostic — **[Wi-Fi Diagnostics
(`gp-monitor.py`)](Wi-Fi-Diagnostics)** — that samples every likely cause of Pi Wi-Fi flakiness (signal,
airtime congestion, driver timeouts, power/under-voltage, CPU contention, deauths) on **one timeline**,
so you can prove *what's* wrong with data instead of guessing.
