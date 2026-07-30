# The link watchdog

`gp-netwatch` is an optional service that watches one thing: whether Wi-Fi packets move at all. When
they stop, it puts the link back, gentlest step first. It is a separate service with its own settings,
and a normal GeneratorPi install does not include it.

The other watchdog in GeneratorPi guards the app itself and is always present. That one is the
[[App Watchdog|App-Watchdog]].

## Installation and removal

Run these from a terminal on the Pi, in the GeneratorPi folder:

```
./setup.sh install-netwatch
./setup.sh uninstall-netwatch
```

`install-netwatch` prints a summary of what the watchdog does, writes the service file, writes a narrow
`sudo` rule for the recovery commands, and starts the service. `./setup.sh install` and
`./setup.sh reinstall` leave the watchdog unchanged.

> [!NOTE]
> The service file (systemd calls it a **unit**) tells the Pi how to run `gp-netwatch`. The installer
> generates it at `/etc/systemd/system/gp-netwatch.service` from a template that ships in the repository,
> and it refuses to install a unit whose contents do not match what it expected.

After an install, watch it on the Pi with:

```
systemctl status gp-netwatch
journalctl -u gp-netwatch -f
cat /run/gp-netwatch/state.json
```

`journalctl` prints the Pi's system log for one service. The log itself is a binary file, so a text
editor cannot open it.

## What it catches

The Pi's Wi-Fi driver can jam the channel it uses to talk to the radio. In that state everything the Pi
can check still looks fine. The Wi-Fi reports a network name and a signal strength, the Pi still holds
the address its router gave it, and nothing gets through. Because every one of those checks passes, the
software that manages Wi-Fi sees no problem and does nothing. From your side the controller is gone.

The one question a jammed driver cannot answer falsely is whether packets move. The watchdog asks it by
pinging your **default gateway**, which is your router, read from the kernel's routing table. That
target sits on your own network, needs no name lookup, and does not depend on your internet connection.
The default cadence is one probe every 60 seconds, and a single dropped reply is retried inside the same
probe before it counts as a miss.

The internet is checked too, and the result is deliberately one-way. A **successful** ping to any of the
internet targets proves the link carries traffic end to end, so it resets the escalation and holds the
ladder. A **failed** internet check does nothing at all. During a power cut your provider is often down
while your own Wi-Fi is healthy, and escalating on that would reboot the Pi during the exact event this
device exists for.

The watchdog does no network selection, no roaming, and no configuration writes. NetworkManager and
`wpa_supplicant` hold the prioritized network list and retry on their own, and the watchdog never
changes it. A second program fighting them for the radio would make the device less reliable. The
watchdog never reads, stores, or logs a network name or a password.

## The escalation ladder

Two conditions must both hold before anything runs. The link must first read as dead, which takes
three consecutive missed probes. The rung must also be due, which takes its own threshold of
**continuous** outage. At most one rung runs per probe, and each rung runs at most once per outage.
The whole set resets the moment traffic moves again.

| Rung | Due after | On by default | What it runs |
|---|---|---|---|
| `rescan` | 180 s | yes | `nmcli device wifi rescan`, or `wpa_cli scan` and `wpa_cli reassociate` |
| `bounce` | 360 s | yes | `ip link set <interface> down`, then `up` |
| `driver_reload` | 600 s | yes | `modprobe -r <module>`, then `modprobe <module>` |
| `reboot` | 1200 s | no | `systemctl reboot` |

`modprobe` is the Linux command that loads and unloads a driver. `modprobe -r` unloads one.

One rung per probe gives every action a full probe interval to prove whether it helped, before anything
heavier is considered. Rung thresholds are forced into order when they are read, so an edit that puts
the reboot threshold below the bounce threshold cannot promote the reboot rung.

A rung that cannot run is refused, and the refusal is recorded. The rescan rung needs a Wi-Fi stack the
watchdog can identify. The rescan and bounce rungs need a wireless interface the kernel confirms. A rung
whose commands cannot all be resolved to real programs is refused whole, because half of an interface
bounce is an outage of the watchdog's own making.

## Privilege

Every command runs through `sudo -n`, against a narrow rule the installer writes to
`/etc/sudoers.d/generatorpi-netwatch`.

> [!NOTE]
> Files under `/etc/sudoers.d` are the **sudoers** rules. Each one names the exact commands a user may
> run as root without a password. `sudo` denies anything a rule does not name.

The rule names the commands in the table above, on the wireless interfaces present at install time,
with absolute paths and no wildcards. A denial is recorded in the Pi's system log. Removing the watchdog
removes the rule with it. If an interface changes name later, run `./setup.sh install-netwatch` again to
pin the rule to the new name.

The service itself runs as the same unprivileged user as GeneratorPi. It is held to 64 MB of memory and
16 tasks, and it runs at a low CPU and disk priority so it stays out of the way of the app on the one
core.

## The driver reload cap

The driver reload is **capped for the lifetime of the boot**, at two reloads by default.

> [!CAUTION]
> Repeated unload cycles are documented to drive this chip family into a state that a software reboot
> does not clear. Only removing power recovers it. Once the cap is spent, the rung refuses and records
> why, and a reboot is preferred over another unload.

A boot clears the count. A restart of the service leaves it where it was, because the count is stored
against the current **boot id**: a random identifier the kernel generates on every boot, which the
watchdog compares to the one in its saved file.

## The reboot rung

The heaviest rung stays off until you set `NETWATCH_REBOOT_ENABLED=1`. Once armed, the watchdog
re-evaluates three more guards on the probe that would act, and refuses if any of them says no:

1. **The generator must report a definite `stopped`.** GeneratorPi publishes one word, `running` or
   `stopped`, to `/run/generatorpi/run-state`. It rewrites the word on every transition and re-stamps it
   about once a minute. Anything else reads as `unknown`, and `unknown` refuses.
2. **At most one reboot per `NETWATCH_REBOOT_MIN_INTERVAL_HOURS`**, 6 hours by default.
3. **At most `NETWATCH_REBOOT_MAX_ATTEMPTS` reboots for the whole campaign**, 3 by default. After that
   the watchdog stays up and keeps reporting.

The kill switch below refuses this rung along with every other one.

Every failure mode of the run-state signal points at not acting. An absent file, a file older than
`NETWATCH_RUN_STATE_MAX_AGE`, and a file whose timestamp sits in the future all read as `unknown`. So if
GeneratorPi is itself gone or wedged, the word goes stale, the reading becomes `unknown`, and the reboot
is refused.

The watchdog banks the attempt count and the time of the reboot to `/var/lib/gp-netwatch/persist.json`
**before** the command runs. `systemctl reboot` never returns, so a count written after it would never be
written at all, and a reboot that forgot it rebooted is the loop the cap exists to prevent.

## The kill switch

```
sudo touch /etc/gp-netwatch-disabled
```

While that file exists, the watchdog refuses every rung at once. The file lives on the SD card on
purpose, so a reboot cannot clear it. Delete the file to arm the ladder again. The watchdog keeps probing
and reporting either way.

> [!IMPORTANT]
> **Removing the watchdog leaves the kill switch behind.** `./setup.sh uninstall-netwatch` deletes the
> unit and the `sudo` rule. It leaves `/etc/gp-netwatch-disabled` and the contents of
> `/var/lib/gp-netwatch` alone, so uninstalling can never silently re-arm a ladder somebody switched
> off. `install-netwatch` reports the file when it finds one.

## The action log

The watchdog appends one JSON line per action to `/var/lib/gp-netwatch/actions.jsonl`. That file is on
the SD card, capped at 64 KB, and trimmed oldest-first. The status file in `/run/gp-netwatch/` also holds
a short list of recent actions, but `/run` is a **tmpfs**: a filesystem that lives in RAM and is empty
again after a reboot. So the one action you would most want to read about would delete its own record
there.

An acting rung writes **two** records, and the order carries the meaning:

- `acting` is written and flushed to the card **before** the commands run.
- `done` is written after they return.

A rung that reboots the machine never reaches its `done` record. So an `acting` record with no matching
`done`, sitting next to a new boot id, **is** the record that the reboot happened. A log written only
after the fact would hold every rung except the one that matters. A refused rung writes one `refused`
record, with the reason.

GeneratorPi copies new records from that file into its own event log, tagged `WATCHDOG`, so the history
outlives even the file. The copy runs on the app's monitor beat rather than on a page load, because an
action taken while nobody is looking is the one most worth keeping. The app only ever opens the file for
reading.

## Diagnostic samples

Alongside the probe, the watchdog records evidence it never acts on: transmit error and retry counters,
signal strength, and the count of `-110` timeouts the Wi-Fi driver logged. `-110` is the kernel's
number for a timed-out operation, and it is the fingerprint of the jam described above.

That count comes from the **kernel ring buffer**, the fixed-size buffer of kernel messages that the
`dmesg` command prints. Two limits keep it cheap and keep it meaningful:

- Reading it forks a subprocess, so the deep sample is taken on the first miss of an outage and then no
  more often than once every 300 seconds. A multi-day outage costs a handful of reads an hour.
- Only lines that name the wireless stack are counted. `-110` also appears in unrelated kernel
  messages, and an unscoped count would report a driver figure that ordinary chatter could inflate.

## Settings

Every parameter is a `NETWATCH_*` key in `generator_control.env` on the Pi. The watchdog checks the file
on each probe and re-reads it when the file changes, so an edit takes effect on the next probe with no
restart and no reinstall. A value that will not parse is refused and the last good one kept. An
out-of-range value is clamped, and both cases go to the system log. A deleted line returns to the shipped
default. Only `NETWATCH_`-prefixed lines are read, so the credentials in that file are never parsed and
cannot be logged.

| Key | Default | Meaning |
|---|---|---|
| `NETWATCH_INTERVAL` | `60` | seconds between gateway probes, 5 to 900 |
| `NETWATCH_MISS_THRESHOLD` | `3` | consecutive missed probes before the link is called dead |
| `NETWATCH_RESCAN_ENABLED` | `1` | rung 1 on or off |
| `NETWATCH_RESCAN_AFTER_SECONDS` | `180` | outage seconds before rung 1 is due |
| `NETWATCH_BOUNCE_ENABLED` | `1` | rung 2 on or off |
| `NETWATCH_BOUNCE_AFTER_SECONDS` | `360` | outage seconds before rung 2 is due |
| `NETWATCH_DRIVER_RELOAD_ENABLED` | `1` | rung 3 on or off |
| `NETWATCH_DRIVER_RELOAD_AFTER_SECONDS` | `600` | outage seconds before rung 3 is due |
| `NETWATCH_DRIVER_RELOAD_LIFETIME_CAP` | `2` | driver reloads allowed for the whole boot |
| `NETWATCH_REBOOT_ENABLED` | `0` | rung 4 on or off |
| `NETWATCH_REBOOT_AFTER_SECONDS` | `1200` | outage seconds before rung 4 is due |
| `NETWATCH_REBOOT_MIN_INTERVAL_HOURS` | `6` | shortest gap between two reboots |
| `NETWATCH_REBOOT_MAX_ATTEMPTS` | `3` | reboots allowed for the whole campaign |
| `NETWATCH_INTERNET_ENABLED` | `1` | check the internet as a one-way "the link is fine" signal |
| `NETWATCH_INTERNET_TARGETS` | `1.1.1.1,1.0.0.1,8.8.8.8,google.com` | tried in order, first answer wins, 8 at most |
| `NETWATCH_INTERNET_TIMEOUT` | `2` | seconds allowed per internet target |
| `NETWATCH_RUN_STATE_MAX_AGE` | `300` | seconds before the generator run-state word reads `unknown` |

GeneratorPi never reads these keys. They appear in the Settings environment viewer with their
provenance, because a setting nobody can see is a setting nobody can audit.

## What the status means

Open **Settings**, go to the **RELIABILITY** group, and find the **LINK WATCHDOG** card. It reports one
of five states, and each one needs a different response:

- **not installed.** No status file. This is the shipped default and not a fault.
- **healthy.** The process is present and its heartbeat is current.
- **wedged.** The process is alive, but its heartbeat stopped advancing, so it is checking nothing. A
  process-liveness check on its own would call this healthy, which is the worst possible answer about a
  watchdog. Restart it with `sudo systemctl restart gp-netwatch`.
- **dead.** A status file exists and no watchdog process does. Start it with
  `sudo systemctl start gp-netwatch`.
- **unknown.** The process list could not be read. Read the state on the Pi instead.

Freshness is judged against the watchdog's own probe cadence, at three times the interval, with a floor
of 90 seconds and a ceiling of one hour.

The card also shows the watchdog's action history, newest first, drawn from GeneratorPi's own event log
so that it survives the reboots it describes.

## Why the web interface has no controls

**The web interface is a read-only observer of the link watchdog.** It cannot install, enable, disable,
configure, restart, or remove it. A terminal on the Pi is the only way in and out.

That limit is architectural. The watchdog exists to restore reachability when things are broken, and one
of the most likely broken things is the web app itself. Giving the web tier the privilege to drive system
services or reconfigure networking would permanently widen the blast radius of any bug in it.

What crosses the boundary is small and one-way in each direction. The app **reads** the status file and
the action log. The app **writes** one word of generator run state, which the reboot rung reads. There is
no channel by which the app can ask the watchdog for anything.

## The watchdog's own watchdog

`gp-netwatch` is supervised the same way GeneratorPi is. Its unit asks the Pi's service manager for the
same check-in, on the same 5-minute deadline, so a hung probe loop is restarted too. It checks in at
each phase of a probe, so a slow probe cannot be mistaken for a stuck one. A probe may ping the gateway
twice, read the kernel log, ping up to eight internet targets, and then run a rung's two commands on a
30-second ceiling each.

The tool also refuses to be configured with a probe interval longer than half its own deadline. Both
units disable the service manager's start-rate limiter, so neither one can end up parked in `failed`
waiting for a person.

## Related pages

- [[App Watchdog|App-Watchdog]] covers the watchdog that guards GeneratorPi itself.
- [[Wi-Fi Diagnostics|Wi-Fi-Diagnostics]] covers `gp-monitor.py`, the bundled tool for finding what is
  wrong with a Pi's Wi-Fi. Use it to diagnose the underlying fault, and this watchdog to recover from
  it.
- `tools/gp-netwatch.md` in the repository is the tool's own reference, with the full reasoning behind
  the probe design and each rung.
- [[Configuration|Configuration]] lists every setting in `generator_control.env`.
- [[Troubleshooting|Troubleshooting]] covers what to do when the Pi is unreachable.
