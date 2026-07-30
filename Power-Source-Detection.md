# Power-source detection

GeneratorPi can say whether your house is running on utility power or on the generator. It works that
out from the sensors you connected. The Pi has no wire to your mains, so the verdict on the
**POWER** screen is always an inference from readings taken elsewhere in the system.

This page covers how the inference is made and how to train it. For what each part of the screen shows,
read the [[Power View Guide|Power-View-Guide]]. For how to connect a sensor, read
[[Integrations|Integrations]].

> [!IMPORTANT]
> Detection is an observer. It raises alerts and it draws a screen. No part of it can crank the engine
> or drive the relay.

## What detection reads

Three instruments can feed detection, and each one is read-only:

- A **UPS** reached over NUT. NUT is Network UPS Tools, a program that talks to a UPS and answers
  questions about it over the network. A UPS reports input voltage, load, battery charge, a status
  word, and whether it is on battery.
- A **PZEM-004T energy meter** on a USB serial port. It reports voltage, current, power, and line
  frequency.
- A **vibration switch** bolted to the generator frame and wired to a GPIO input pin. It reports
  whether the engine is shaking.

Frequency is the reading that separates the two sources best. A utility grid holds 60.00 Hz very
tightly, because the whole grid runs in step. A small portable generator wanders. Most UPS
models report no frequency, so an energy meter is usually the only way to obtain one. When both
instruments report a frequency, the meter's reading is the one used, because it is measured directly.

> [!NOTE]
> The shipped starting values describe a 120 V, 60 Hz supply, and the frequency test measures how far
> a reading sits from 60 Hz.

## The two engines

Two engines can produce a verdict, and the CLASSIFIER panel names the one that answered.

The **evidence engine** runs from the first poll on a fresh install. Eight signals each cast one vote,
toward utility power or toward the generator. The votes are added, and a verdict is committed once the
running total passes a threshold. That threshold holds in both directions, so a borderline reading
does not flip the answer back and forth.

The eight signals are Voltage, UPS status, Load-sag, Dropout/return, Frequency, Vibration, CT clamp,
and AC-presence. The last two are registered slots with no hardware support in this release, so they
always abstain. An abstaining signal adds nothing to the total.

Some answers arrive before the vote. An unreachable instrument, a UPS on battery with no power arriving
at its input, and a command that is still settling are each certainties, and each one short-circuits
the vote.

The **learned model** is built from the periods you confirm, and it is the engine this page teaches you
to train. Until it exists, the evidence engine answers on its own.

## Confidence

The percentage beside the verdict is the probability that the named source is the right one. 50% is a
coin flip, and 99% is as sure as this system ever claims to be. A verdict of `unknown` shows a dash,
because there is no committed answer for a number to describe.

Two things pull that figure down toward 50%. One is a young model with too little of your site behind
it to trust its own limits. The other is a caveat raised while the verdict was reconciled, such as a
generator verdict that the vibration switch does not corroborate. Both pull the figure toward "do not
know", which sits at 50%.

## Training the classifier

**The periods you confirm on the Power view timeline are the training set.** There is no other source
of ground truth. Tag a stretch of the timeline as LINE, GENERATOR, or OUTAGE, and the next fit shapes
the model's weights around it. When you edit or unconfirm a period, GeneratorPi queues a fit by
itself.

The controls live in **Settings**, in the **POWER CLASSIFIER** group, under **RUN A FIT**.

### Where a fit runs

There are two trainers, and they are peers:

- **TRAIN ON GENERATOR** runs the compiled trainer on the Pi itself.
- **TRAIN IN BROWSER** runs a separate implementation inside the browser you are reading this on.

Both keys are always present, and they share one status display. A key that cannot run right now is
disabled and carries the reason on itself, because that is where a person about to press it will read
it.

A device whose compiled trainer will not load cannot fit the shipped model on the Pi. That device is
trained from a browser instead. In-browser training therefore ships switched **on**: a device with no
working local trainer and no browser route could never be taught at all. With
`BROWSER_TRAINING_ENABLED=0` in `generator_control.env`, both browser routes cease to exist on the
server.

### A fit on the generator

Press **TRAIN ON GENERATOR**. The request queues the work on a background thread and returns straight
away, so training never runs inside the request that asked for it. Progress and the outcome appear in
the shared status display, and on the Power view's **MODEL TRAINING** meter.

GeneratorPi also rebuilds the model from scratch on a schedule, every 168 hours by default
(`RETRAIN_FULL_INTERVAL_HOURS`). That pass re-derives every number it holds, and it audits the saved
work of every fit before it.

> [!NOTE]
> Training is the heaviest work this application does, and it shares one processor core with the web
> server. A fit runs at the kindest scheduling priority and hands the core back between passes. An
> interactive fit is abandoned after `RETRAIN_MAX_SECONDS` seconds (180 by default) and the model
> already in use is kept. The scheduled rebuild gets its own, far larger ceiling of 4 hours, because
> nothing is waiting on it. The service manager's own deadline is set generously for the same reason,
> which the [[App Watchdog|App-Watchdog]] page explains.

### A fit in a browser

Your phone or laptop has more processor to spare than a Pi Zero does, and a from-scratch fit on the Pi
takes twelve to fifteen minutes. In-browser training moves that arithmetic to the machine in your
hand.

1. Press **TRAIN IN BROWSER**.
2. The browser downloads the recorded readings, the confirmed periods that own them, and the layout
   that describes them. That download carries no setting and no credential.
3. A background worker fits a model. Progress is reported live, and a **STOP** key ends it.
4. The result is printed on screen. Nothing goes to the generator and nothing is saved yet.
5. Press **SEND IT TO THE GENERATOR** to offer the model.

The download is capped at 40,000 recorded samples. Over the cap the oldest rows are dropped and the
payload says so. Each download carries a signed job ticket that expires after 30 minutes, so a fit
left open overnight has to be started again.

### How an offered model is judged

A browser is untrusted, and its weights steer a safety-adjacent verdict. So the device takes nothing
in the submission at its word:

- **Every digest in the ticket is re-derived from live state.** A fit whose recorded readings changed
  shape while it ran is refused as `stale_schema`. A fit whose confirmed periods were edited under it
  is refused as `stale_labels`. Both answers tell you to start a fresh fit.
- **The device rebuilds the model under its own layout.** The submission supplies weights and
  positions, and it is never allowed to supply the layout those positions count against.
- **The device re-scores the model on windows it picks itself, at random, and extracts with its own
  arithmetic.** The draw is random, so a client cannot fit to the rows the device will judge it on.
  `MODEL_VERIFY_WINDOWS` caps the count (500 by default), which keeps the judgement cheap however
  large the corpus is.
- **Adoption needs a strict improvement.** An exact tie changes nothing. On a device with no model
  yet, the candidate has to beat the bare class proportions.

The submission route holds a body cap of 16 KiB and a global rate limit of one submission a minute
with a burst of three.

> [!IMPORTANT]
> A model that loses that comparison changes nothing at all, and the message says so plainly. That
> outcome is the never-go-backwards rule doing its job, and it is a normal result of a short or
> unlucky fit.

### What earns more features

A **feature** is one number worked out from a stretch of readings, such as how far the voltage moved
in the last minute. GeneratorPi generates roughly 160 of them on a typical install and then selects a
small subset to fit. The CLASSIFIER panel reports how many it selected, and how many candidates it
chose from.

The budget starts at **8** features and is capped at **32**. It grows with the confirmed evidence for
the **rarest** class, counted like this:

- A confirmed period is worth one unit per 30 minutes of its length, to a ceiling of 24 units.
- Every period is worth at least one unit, however short it is.
- Every 5 units of the rarest class earns one more feature.

The rarest class governs the budget because it is what limits the model. Forty confirmed LINE periods
beside two GENERATOR periods is still two examples of what your generator looks like. Extra parameters
spent on that teach the model the accidents of its own history.

Inside a fit, each confirmed period carries the same total weight regardless of its length. One
eight-hour run therefore counts for the same as one twenty-minute run, and five short runs outweigh
either.

### What history a fit can see

The screens show the last 7 days (`DETECT_SAMPLE_RETENTION_DAYS`). Training deliberately reaches
further back, because the readings underneath a confirmed period are pinned and the age limit skips
them. A period confirmed months ago still trains the model, and it stays out of the timeline so that
one old island cannot squeeze the week you browse into a sliver.

The pinned budget is held per class, newest first, oldest dropped: 80 hours for LINE, and 10 hours
each for GENERATOR and OUTAGE. LINE gets the large bucket because it is almost the whole record, and
the other two are rare enough that every hour of them is worth banking.

## What makes it more accurate

Two things, in this order:

1. **More confirmed periods of the rarest class.** Nothing else binds as hard.
2. **More sensor channels.** A new instrument beats better arithmetic over an old one, and a measured
   frequency is the strongest thing missing from a UPS-only install.

The panel works out which of those two applies to your install and says so under **TO IMPROVE THIS**.

> [!WARNING]
> No accuracy figure exists for this classifier, and none is claimed. Treat every verdict as a best
> guess whatever the confidence reads, and check your equipment by eye and by ear before you act on it.

## Related pages

- [[Power View Guide|Power-View-Guide]] walks through the screen this model draws, and what a declared
  tap point can prove.
- [[Integrations|Integrations]] covers how to connect a UPS, an energy meter, or a vibration switch.
- [[Configuration|Configuration]] lists the settings file the keys on this page live in.
- [[Home Assistant Integration|Home-Assistant-Integration]] covers the verdict as a Home Assistant
  sensor.
