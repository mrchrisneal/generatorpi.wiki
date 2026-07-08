# Hardware & Wiring

> **⚠️ WORK IN PROGRESS — this page is still being expanded and reviewed. Wiring details may change.**

> **🔌 Safety first — read this before touching anything.** Household and portable generators are
> **genuinely dangerous**: they involve mains-level voltage, a real engine that can crank and start
> **unexpectedly**, fuel, hot surfaces, exhaust (carbon monoxide), and moving parts. Do **not**
> attempt this wiring unless you **know what you are doing** and understand your specific
> generator's electrical system. Before working on it: **shut it down, disconnect power, and remove
> any ability for the engine to start** (e.g. disconnect the battery/spark). Wear appropriate
> **PPE**, follow your local electrical and safety codes, and take every proper precaution. If you
> are at all unsure, **consult a qualified electrician.** You assume all risk — GeneratorPi is
> provided **without warranty** (see the license).

GeneratorPi interfaces with the Powermate PM9400E generator's electric starter system using a relay controlled by the Raspberry Pi GPIO pins.

## Hardware Requirements

* **Raspberry Pi**: Any model with accessible GPIO pins.
* **Relay Module**: SunFounder relay module or an equivalent low-triggered relay.
* **Generator**: Powermate PM9400E with electric start capabilities.

## Wiring Connections

Connect the Raspberry Pi to the relay module using the pin configurations below:

| Raspberry Pi Pin | Relay Module Pin | Notes |
| :--- | :--- | :--- |
| **GPIO 27** | CH1 IN | Control signal (configurable via `RELAY_PIN`) |
| **5V** | VCC | Relay power |
| **GND** | GND | Common ground |

## Relay Contact Wiring

Wire the relay module's normally-open (NO) contacts in parallel with the generator's physical start/stop momentary button. When the software triggers the relay, it closes the circuit to simulate a button press.

```
       Relay Contacts
     +----[ NO ]----+
     |              |
-----+--------------+----- Generator Starter Circuit
     |              |
     +--[ Button ]--+
      Physical Switch
```

Always double-check all connections before power-on. A loose ground connection or incorrect control signal wiring can cause unintended relay closures.
