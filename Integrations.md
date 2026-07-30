# Integrations

GeneratorPi can read three instruments, and every one of them feeds power-source detection. This page
covers what each one adds, how to set it up, and how to tell GeneratorPi where it is wired.

All three are **read-only**. They give GeneratorPi something to measure. No path exists from any of them
to the relay or to the engine.

| Instrument | What it adds | Setting group |
|---|---|---|
| UPS over NUT | Input voltage, load, battery charge, a status word, and an on-battery flag | `NUT_*` |
| PZEM-004T energy meter | Line frequency, voltage, current, and power | `PZEM_*` |
| Vibration switch | Whether the engine is running | `VIBRATION_*` |

The three sensor cards live in **Settings**, under the **SENSORS** group, and every key named below
also exists in `generator_control.env`. A value set in that file is pinned: the Settings control shows
a padlock and names the key that owns it. [[Configuration|Configuration]] covers the file.

> [!TIP]
> **RUN SETUP** at the top of Settings walks through all three in about two minutes, and it is
> re-runnable. It asks what you connected, collects the fields for each one, and finishes with a
> check that every reading matches the equipment in front of you. **CHECK EACH READING** runs that final
> check on its own.

## Which instrument to add

Each instrument raises what detection can conclude, and the three do different jobs.

**A UPS is what watches the utility side.** It reports whether power is arriving, which is the reading
an outage verdict rests on.

**An energy meter is what supplies frequency.** Frequency is the reading that separates utility power
from a generator best. A utility grid holds 60.00 Hz very tightly. A small portable generator wanders.
Most UPS models report no frequency at all, so on a UPS-only install the strongest signal the
classifier has is absent, and the screen says so in its own note.

A meter clamped on the generator's output can also **prove** the set is delivering power, which is the
one measured conclusion the Power view ever reaches. A meter alone cannot separate utility power from an
outage, because both look identical from one point in the wiring. So a UPS and a meter are worth
having together.

**A vibration switch is what proves the engine is running.** It is the only source that proves it. It
corroborates a generator verdict, and it is what makes the `FAULT` reading possible: a UPS on battery
while the engine runs means the generator is not feeding it. It is worth adding alongside either of the
other two.

## A UPS over NUT

NUT is Network UPS Tools. Its server program, `upsd`, talks to a UPS over USB or serial and answers
questions about it over the network. GeneratorPi is a client of that server, and it asks only for
readings.

Fill in the **NUT (NETWORK UPS TOOLS)** card:

| Field | Key | Default |
|---|---|---|
| HOST | `NUT_HOST` | empty |
| PORT | `NUT_PORT` | `3493` |
| TIMEOUT (S) | `NUT_TIMEOUT` | `2.0` |
| UPS NAME | `NUT_UPS_NAME` | `ups` |
| USERNAME | `NUT_USERNAME` | empty, and optional |
| PASSWORD | `NUT_PASSWORD` | empty, and optional |

Press **SAVE**, then **TEST CONNECTION** to read the UPS once and see what came back. Changes apply
live, with no restart.

The UPS name is the one registered in your `upsd` configuration, and `ups` is only the shipped
default. The password is write-only: leave the field blank to keep the saved one. Any credentials you
give here should belong to a read-only account, because GeneratorPi never issues a UPS command.

> [!NOTE]
> A single timed-out read does not raise a fault. GeneratorPi needs `NUT_FAIL_STREAK` failures in a row
> (3 by default) **and** no good read for `NUT_STALE_SECS` (90 seconds by default) before it calls the
> UPS unreachable. Both conditions, never either alone.

## A PZEM-004T energy meter

The PZEM-004T v3.0 is an inline energy meter. It talks Modbus over a USB-to-serial adapter, and
GeneratorPi issues one Modbus function code, the one that reads input registers. So the reader cannot
configure the meter or reset its counters even by accident.

The Modbus library is bundled with GeneratorPi. What can be missing is `pyserial`, the serial-port layer
underneath it. When it is absent the meter card says so and names the package:

```bash
sudo apt install python3-serial
```

Restart the app before you switch the meter on.

Fill in the **PZEM-004T (POWER METER)** card:

| Field | Key | Default |
|---|---|---|
| SERIAL DEVICE | `PZEM_PORT` | `/dev/ttyUSB0` |
| ADDRESS | `PZEM_ADDRESS` | `248` |
| TIMEOUT (S) | `PZEM_TIMEOUT` | `0.5` |

The address is the meter's Modbus slave address, and 248 is the factory default. The timeout is short on
purpose: it bounds how long a dead meter can stall a poll on a single-core device.

The card carries a **USB ADAPTER** block above the fields, with a **RECHECK** key. It reports two
independent facts, and the difference between them matters:

- **Whether the USB serial adapter appeared on the system.** That is evidence about the cable and the
  adapter.
- **Whether the meter answers Modbus.** That is evidence about the AC on its terminals.

The circuit a PZEM measures also powers its measuring board. So "adapter present, meter silent" is
the correct state with the generator off, and the card does not dress it as a fault. Where the adapter
list offers a stable `by-id` path for your adapter, prefer it: that name is built from the adapter's
own identity and survives a reboot or a re-plug, while `/dev/ttyUSB0` can move.

**TEST CONNECTION** reads the meter once. **TROUBLESHOOT** probes further when a read gets no answer.

## A vibration switch

A digital vibration switch bolted to the generator frame proves one thing: the engine is running. It is
the only source that proves it.

> [!IMPORTANT]
> A running engine does not mean the generator is powering the house. A set can idle, or run a weekly
> exercise, while the house stays on utility power. That is why this signal carries a moderate weight
> and never a decisive one.

Fill in the **VIBRATION (ENGINE-RUNNING SENSOR)** card:

| Field | Key | Default |
|---|---|---|
| GPIO PIN | `VIBRATION_PIN` | `17` |
| SIGNAL | `VIBRATION_ACTIVE_HIGH` | `1`, meaning active-high |

The pin is a BCM number from 0 to 27, and it **must** differ from the relay's pin. GeneratorPi refuses a
pin that matches, so this observer can never share the pin that drives the relay. The signal setting
says which level your module drives while it vibrates. Read your module's own documentation, or set it
by trial with **TEST CONNECTION** while the engine runs.

A vibration switch emits short pulses, so one instantaneous read at a multi-second poll can land in a
gap and miss it. Each poll instead takes a short bounded burst of samples, 24 samples 3 ms
apart by default, and counts any active sample as vibration. Both numbers are clamped in the reader, so
a mis-set value cannot stall the poll.

See [[Hardware & Wiring|Hardware-&-Wiring]] for the GPIO header and the safety rules that govern any
work near the generator.

## Declaring where each sensor is wired

A reading means different things depending on where the sensor sits. An energy meter on the generator's
output is only ever energized by generator output. The same meter on the utility side, reading the same
numbers, says the opposite thing. GeneratorPi therefore never guesses. You declare the tap point, and
until you do, every wiring rule stays inert.

> [!NOTE]
> These two keys are set in the settings file only. The Settings page has no control for them, so there
> is nothing to hunt for on screen. The "Shown as" column below is the wording the app uses when it
> reports what you declared.

The vocabulary is the same for both sources:

| Value | Shown as |
|---|---|
| `unknown` | Not sure |
| `generator_output` | On the generator's output |
| `line` | On the utility/line side |
| `downstream_transfer` | Downstream of the transfer switch |
| `branch` | On one branch circuit |

Two keys hold the answers, and they are separate facts. `PZEM_TAP_POINT` is where the meter is wired.
`NUT_TAP_POINT` is which side the UPS is fed from. An install can have a line-side UPS and a
generator-output meter, and each reading then means something different.

Both default to `unknown`, and `unknown` asserts nothing. Set them in `generator_control.env`:

```
PZEM_TAP_POINT=generator_output
NUT_TAP_POINT=line
```

> [!WARNING]
> A wrong declared tap point is worse than none at all, because it would rule out the true answer. A
> UPS reporting live incoming power rules a utility outage out on the line side, while the very same
> reading on a generator-fed outlet is what a real outage looks like once the generator picks up. Answer
> from the wiring in front of you, and leave it as **Not sure** if you are unsure.

[[Power View Guide|Power-View-Guide]] covers what each declared tap point lets the classifier prove and
what it only rules out.

## Turning a source off

Each card has its own switch: `NUT_ENABLED`, `PZEM_ENABLED`, and `VIBRATION_ENABLED`. All three ship
off, so nothing is polled until you configure it. A source that is switched off is read as an
abstention, and the classifier carries on with what is left.

`DETECT_ENABLED` is a separate control that stops the classifier itself. The **POWER SCREEN** switch
under **APPLICATION** is separate again, and it only hides the tab.

## Home Assistant

Home Assistant reads GeneratorPi over its REST API, and it needs no instrument of its own. The
`/api/status` response carries `power_source_label` ("Line") and `power_source_display` ("Line (89%)")
as plain strings, so both drop in as sensors with no template. The raw name and the percentage arrive
beside them as `power_source` and `power_source_confidence`.

Those fields report the **confirmed** source, which is the same one the alerts fire on. A momentary
wobble at the edge of a decision therefore cannot flap an automation any more than it can raise a push
notification. See [[Home Assistant Integration|Home-Assistant-Integration]].

## Related pages

- [[Power Source Detection|Power-Source-Detection]] covers what the classifier does with these readings.
- [[Power View Guide|Power-View-Guide]] covers the screen they feed.
- [[Configuration|Configuration]] covers `generator_control.env`.
- [[Hardware & Wiring|Hardware-&-Wiring]] covers the relay and the GPIO header.
- [[Troubleshooting|Troubleshooting]] covers log locations and debug steps.
