# The app watchdog

GeneratorPi runs as a service on the Pi, and the Pi's service manager watches it. The app reports in on
a fixed cadence. When the reports stop, the service manager kills GeneratorPi and starts it again.

This watchdog is always present, because the installer builds it into the service. GeneratorPi also has
a second, optional watchdog that guards Wi-Fi reachability. That one is the
[[Link Watchdog|Link-Watchdog]], and you install it by hand.

> [!NOTE]
> The Pi's service manager is called **systemd**. It reads a small text file, called a **unit**, that
> says how to run GeneratorPi: which command to start, which user to run it as, and what to do when the
> program stops. The installer writes that file to `/etc/systemd/system/generator_control.service`.

## Installation

The app watchdog needs no installation step of its own. `./setup.sh install` and `./setup.sh reinstall`
write it into the unit every time, so every install already has it.

To read what it recorded, open **Settings**, go to the **RELIABILITY** group, and find the
**APP WATCHDOG** card.

## What it catches

Three settings in the unit work together:

- `Restart=always` starts GeneratorPi again whenever the program stops.
- `Type=notify` lets GeneratorPi send short status messages back to the service manager.
- `WatchdogSec=300` sets the deadline. One of those messages must arrive every 5 minutes.

`Restart=always` on its own recovers a **crashed** app. A **hung** app defeats it. A process deadlocked
on a lock keeps its process id, still reports `active`, and still holds port 9400, while every request
hangs. The deadline closes that gap. An app that stops reporting in is killed and started again,
whatever it is stuck on.

The unit also carries `StartLimitIntervalSec=0`. Without it, the service manager gives up after a burst
of starts and parks the service in the `failed` state, where it waits for a person to log in and clear
it. `RestartSec=10` bounds the retry rate instead.

## The check-in

GeneratorPi reports in from the idle part of its two background loops, `fuel-monitor` and
`system-monitor`. At the shipped deadline that is one report every 100 seconds, a third of the deadline.
Two reports in a row can be lost to a busy core without the app being killed.

Each loop stamps itself every time it reaches its sleep. Once a registered loop goes silent for 10
minutes, GeneratorPi **withholds** the report on purpose, and the service manager restarts the app. One
surviving loop therefore cannot go on feeding the service manager while the other half of the app is
dead.

> [!NOTE]
> A withheld report is the only thing this watchdog ever gets to say for itself. The decision happens
> while the app is still alive, so GeneratorPi writes it into the durable event log and raises a
> notification. The APP WATCHDOG card shows those entries above the start log, tagged `PING`.

The deadline is read from the service manager at startup, so the app and the unit can never disagree
about it. An absent or malformed deadline means nothing is watching. GeneratorPi then reports in to
nobody and sleeps as it did before.

## The deadline, and why it is generous

> [!WARNING]
> A deadline shorter than the longest operation that can legitimately block a check-in turns the
> watchdog into a permanent restart loop. The service manager kills a healthy app, `Restart=always`
> revives it, the same work starts again, and the only symptom is that nothing works. Measure before
> changing `WatchdogSec`.

Two things have to fit inside the 300 seconds: one monitor tick, and one report interval. The timeouts
on a tick bound the longest legitimate one. The worst of them is an update check stalled in DNS
resolution before its 5-second socket timeout can apply, which costs tens of seconds. Add a wait of
single-digit seconds on the event store while the classifier reads its training rows. That total is
under a minute against a 300-second deadline, so only a stuck app trips it.

A full classifier rebuild takes twelve to fifteen minutes on the Pi's single core. The design keeps that
work off the report path:

- The report rides the **sleep** of each monitor loop. A loop is idle almost all of the time, so no tick
  can delay a report by more than one tick.
- The rebuild runs on a worker thread of its own, and it holds no lock either monitor loop takes.
- A loop that never comes back still stops the report, because the report is inside the loop. That is
  the fault the watchdog exists to catch.

`setup.sh` refuses to install a unit that has lost `Type=notify` or a positive `WatchdogSec`. It guards
the two as a pair, because either half alone is a unit with no watchdog at all. `Type=notify` with no
deadline watches nothing, and a deadline under any other type is never armed.

## The start log

The APP WATCHDOG card shows GeneratorPi's own record of its last twelve starts, newest first. A start
that follows a restart requested through the app in the previous 3 minutes is labelled as requested.
Every other start is labelled **UNEXPLAINED**, and the word is exact: nothing in the app's own records
accounts for that start.

> [!IMPORTANT]
> **That list is evidence, and the service journal below is the record.** This watchdog acts by killing
> the process, so the code that would write "the watchdog restarted me" is the code being killed. A
> crash, a power cut, an update, and a watchdog restart all look identical from inside the app.

## The service journal

The service manager writes the watchdog timeout, and the restart that follows it, into the Pi's system
log, with the reason.

> [!NOTE]
> The Pi's system log is held by a program called **journald**. It stores entries in a binary format, so
> a text editor cannot open it. The `journalctl` command prints the entries, and it can limit them to
> one service.

The APP WATCHDOG card has a **SERVICE JOURNAL** well with a **READ JOURNAL** key under it. The key reads
the last 500 journal lines for the `generator_control` service and prints them oldest first, each line
tagged `SYSTEMD` or `APP`. Reading the journal costs a subprocess on the Pi's one core, so it happens
only when the key is pressed. A terminal is no longer needed for this.

Some hosts answer with a short sentence instead of lines, and the card prints which case it met. A host
with no `journalctl`, a journal holding nothing for this service, and a service user without permission
to read the journal are all ordinary outcomes on a machine we do not control.

The same record from a terminal on the Pi:

```
journalctl -u generator_control -n 200 --no-pager
```

GeneratorPi's own rotating log file is a poorer source for this one question. A restart is the event
most likely to interrupt that file.

## What a restart does

A restart re-runs the application and stops there:

- **The relay is left as it was.** GeneratorPi creates the relay de-energized at startup, and only an
  authenticated start or stop request can energize it. No startup path, no shutdown path, and no monitor
  loop can reach it.
- **The engine is left as it was.** A restart is never a generator command.
- **Everything on disk survives.** Run history, fuel state, your labels, the trained classifier, and the
  event log are files, and a restart reopens them.

## How the two watchdogs meet

- **Restarting GeneratorPi cannot cause a reboot.** The service manager keeps `/run/generatorpi` across
  a restart, so the run-state word the link watchdog reads stays where it is and only ages. An app down
  long enough for that word to go stale makes the reading `unknown`, and `unknown` refuses a reboot.
- **A dead Wi-Fi link cannot make the app miss its check-in.** Every outbound call GeneratorPi makes
  carries a timeout, and the check-in comes from the idle part of a monitor loop.
- **Neither unit is allowed to give up.** Both carry `StartLimitIntervalSec=0`, so the service manager
  never parks either one in `failed` and waits for a person.
- **Neither watchdog can reach the relay.** The link watchdog never imports the GeneratorPi package at
  all, because that import creates the relay object. The app's side of the link watchdog opens files for
  reading and does nothing more.

## Related pages

- [[Link Watchdog|Link-Watchdog]] covers the optional Wi-Fi link watchdog and its recovery ladder.
- [[Configuration|Configuration]] lists every setting in `generator_control.env`.
- [[Troubleshooting|Troubleshooting]] covers what to do when the Pi is unreachable.
