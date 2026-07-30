# Power view guide

The **POWER** screen answers one question: what is powering the house right now. It answers with a
word, a percentage, and the evidence behind both.

> [!IMPORTANT]
> **There is no wire from the Pi to your mains.** GeneratorPi infers the source from whatever sensors
> you connected. How sure it can be depends on which sensors those are and on how long it watched
> your site. This page says what it can prove and what it can only estimate.

For the arithmetic behind the verdict, and for how to train it, read
[[Power Source Detection|Power-Source-Detection]].

## With no instrument connected

Power-source detection needs at least one instrument on the circuit: a UPS reachable over NUT, an
energy meter on USB, or a vibration sensor on the engine. With none of them connected the screen
replaces the verdict card with an explanation and two keys, **SET UP AN INSTRUMENT** and **HIDE THIS
SCREEN**. A card reading NOT MEASURED in the largest type on the page would be an overclaim of its own.

You can still record the generator's state by hand with **MARK AS RUNNING** on the dashboard, and the
rest of GeneratorPi works as it always did. [[Integrations|Integrations]] covers how to fit an
instrument.

## The verdict card

The card holds the verdict word, how sure the classifier is, what the verdict was weighed against, and
a bar for the same percentage. Six words can appear:

| Verdict | Meaning |
|---|---|
| `LINE` | The utility is powering the house. |
| `GENERATOR` | The generator is powering the house. |
| `OUTAGE` | Nothing is reaching the house. This is an alert, and never an action. |
| `FAULT` | The UPS is on battery while the engine runs, so the generator is not feeding it. |
| `CONFLICT` | Line-quality power is present while the engine runs. Two facts to reconcile. |
| `UNKNOWN` | Not enough evidence for a call. |

A percentage appears for `LINE`, `GENERATOR`, and `OUTAGE`. The other three show a dash, because there
is no committed call for a number to describe.

`OUTAGE` means the absence of power reaching the house. A UPS sitting on battery is a different
statement, and its causes include a frequency outside tolerance, a sag, a self-test, a poor waveform,
and the grid going away. GeneratorPi measures whether power is arriving at the UPS input before it
calls an outage, so a generator carrying the house through a grid failure reads `GENERATOR`.

## When the verdict reads UNKNOWN

`UNKNOWN` is a designed answer, and it appears on purpose in each of these states:

- The classifier has too few usable readings yet, on a fresh install or after a gap.
- Every instrument is unreachable, so there is nothing to weigh.
- A command was sent moments ago and the system is still settling.
- The declared wiring rules out every class, so there is no least-impossible answer left to pick.
- The verdict that won cannot be reported, because the device's own run state contradicts it. See
  below.

The screen would rather say `UNKNOWN` than guess. An invented verdict costs more than an admission.

## The signals list

**SIGNALS** lists the evidence sources that have a real data stream behind them. Each row carries a
live value, a small chart over the shared window, and its own verdict. A source with no sensor behind
it is missing from the list, and **NOT DISPLAYED** accounts for it. That section is collapsed by
default, because it is reference material.

Every row in NOT DISPLAYED carries a badge for each instrument that could supply it. A red badge means
that instrument is switched on and yields no such data. A grey badge means it is switched off. So a row
that reads `Frequency` with two grey badges is a signal this build supports and your install has never
fed.

The window keys above the list (15m, 1h, 6h, 24h, 7d) and the zoom keys drive every chart on the
screen, including the event timeline further down. The same cluster is repeated at the timeline, and
both clusters show one window.

## What may be reported

**WHAT MAY BE REPORTED** lists all three power classes with a standing beside each. The standing comes
from your declared wiring and from the device's own records, and it is a separate matter from the
evidence:

- **Excluded** is hard and physical. The declared wiring plus a fresh instrument reading make the class
  impossible, so it leaves the running.
- **Contradicted** is hard about what may be shown and silent about what is true instead. The device's
  own run state says this class cannot be what is happening. It stays in the running, and if it wins,
  the screen publishes `unknown` plus the sentence explaining why.
- **Unsupported** is soft. The model has never observed the class, which is a gap in its experience.
  The class can still win, on weaker evidence.

The commonest contradiction reads that the device's own run state says the generator is off. Run state
is bookkeeping: somebody can pull-start the set at the generator and never tell the app.
So it is strong enough to withhold a generator verdict and nowhere near strong enough to elect the
runner-up. If you started the engine by hand, switch the manual run override on and the contradiction
lifts.

## What a declared tap point can prove

A reading means different things depending on where the sensor is tapped. An energy meter clamped on
the generator's output is only ever energized by generator output. Move the same meter to the utility
side and identical readings mean the opposite. GeneratorPi therefore never guesses the tap point. You
declare it, and until you do, every rule below stays inert.

One conclusion on this screen is **measured**:

> [!TIP]
> A meter declared on the generator's output, answering right now and passing current above the noise
> floor, **proves** the generator is feeding the house. Current cannot be faked. Something is drawing
> it.

Other rules take a class out of the running:

- A meter on the generator's output whose USB adapter is still connected, and which stops answering,
  rules `GENERATOR` out. Silence has two possible causes, no AC or a failed instrument, so this one
  only vetoes a generator verdict and never asserts line power.
- A meter passing current where power reaches the house, declared either on the generator's output or
  downstream of the transfer switch, rules `OUTAGE` out. So does a live reading on a meter declared on
  the utility side, and so does a UPS declared on the utility side that reports live incoming power.

Every one of these rules demands a **fresh** reading. For the meter that window is 25 seconds by
default (`PZEM_PROOF_MAX_AGE_SECS`), which is two polls and a margin. The UPS rule uses the UPS's own
freshness figure and its 90-second horizon (`NUT_STALE_SECS`). A meter keeps serving its last good
reading for a while after it dies, and a proof resting on a stale value would suppress a real outage.

> [!WARNING]
> A wrong declared tap point is worse than none at all, because it would rule out the true answer.
> **Not sure** is a real answer, and it is the default for every source. Read
> [[Integrations|Integrations]] before you declare one.

## The event timeline

The timeline plots recorded input voltage over the retained week, and it is where you teach the
classifier. Below the chart sit four lanes:

- **PRD** holds everything the classifier is only guessing.
- **LIN**, **GEN**, and **OUT** hold the periods you confirmed, one lane per class.

A guess is drawn hatched, with dashed square edges. A confirmed period is drawn solid, with hard lit
edges and rounded ends. The two are deliberately impossible to mistake for one another: you are
teaching the model, and a guess that passed for fact would poison the training data.

The minimap under the chart always shows the whole retained extent. Drag its body to pan, drag an edge
to zoom, and click the track to jump.

### Confirming a period

Tap a striped bar in PRD to confirm it. It moves into its own class lane as a solid bar and is treated
as fact from then on. Tap a confirmed bar to send it back to PRD.

When the period you mean is missing, three keys under the legend cover it. All three stay visible even
while they do not apply: a key that vanished would teach you nothing, so an inactive key is greyed and
carries a title saying what it waits for.

- **ADD** opens a period over the window you are looking at, or over a span you already selected, and
  hands it to the editor below to be named.
- **UNCONFIRM** returns a confirmed period to the classifier's prediction. Nothing is destroyed: the
  span goes back to being a guess, and UNDO restores it.
- **UNDO** steps back through the last 25 changes to your periods.

**TAG A PERIOD** opens a full-screen surface built for a finger. It has a mode switch: PAN moves the
window and two fingers zoom it, while MARK pins the window so a one-finger drag draws a region. In
MARK, a touch that lands within a fingertip of an existing edge grabs that edge. It plots one or two
signals at a time, chosen from a list that shows each candidate's own chart, so you can tell whether
there is anything there before you pick.

A tap on the inline chart or the lanes deliberately does nothing, so a tap you meant as a scroll cannot
summon the full-screen surface.

With a mouse you can also drag across the chart to select a span, drag a bar's edge to resize it, and
use the wheel to zoom. Adjacent bars share the boundary you move.

A drag across the lanes selects every period the drag covers, and a bar of keys appears for what it
caught. One key unconfirms every confirmed period in the selection. Three more name every prediction
in it as LINE, GENERATOR, or OUTAGE. Each bulk action counts as one undo step and one fit.

The editor below the chart sets a period's class and its exact start and end. Each boundary has a date
field, a time field, and nudge keys for the last few seconds of precision.

> [!NOTE]
> All of this is observation. Confirming a period tells the classifier what it was looking at. It never
> cranks the engine and never touches the relay.

## The learning meters

Two amber meters sit in the CLASSIFIER panel, and they read different things.

**CLASSIFIER LEARNING** measures how much of this site's normal power signature the model observed. A
full line baseline is a week of clean utility power by default. The figure beside it carries the wall
clock still to go.

**MODEL TRAINING** is how far the current fit has got, or what the last one reached. You or the
schedule start a training run. Learning advances on its own, on every poll.

Settings reports the two halves of maturity apart, as **LINE MATURITY** and **GENERATOR MATURITY**. The
generator half only advances while the machine runs, so it can sit at zero for months while the line
half reads as trained. In that state the caveat under the panel says the model never observed this
generator running, and that a generator verdict is judged only against the range it learned for your
line.

## Hiding the screen

**Settings** has a **POWER SCREEN** switch under **APPLICATION**. It hides the tab and nothing more.
Detection keeps running, `/api/status` is unchanged, and Home Assistant keeps receiving the same
values, so switching the screen back on later never reveals a hole in the history. Whether the
classifier runs at all is `DETECT_ENABLED`, a separate setting.

## Related pages

- [[Power Source Detection|Power-Source-Detection]] covers the two engines, confidence, and training.
- [[Integrations|Integrations]] covers the sensors this screen reads and how to declare their wiring.
- [[Home Assistant Integration|Home-Assistant-Integration]] covers the same verdict as a sensor.
- [[Known Issues|Known-Issues]] covers browser-engine quirks that affect this screen.
