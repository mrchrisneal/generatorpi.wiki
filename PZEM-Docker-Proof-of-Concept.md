# PZEM Docker Proof-of-Concept

A small Docker container that reads a physical PZEM-004T v3.0 energy meter over a USB-serial adapter. It prints one decoded line per second to standard output. The container proves that real meter data can be read from inside Docker, on a plain x64 host, before that path is trusted elsewhere.

> [!NOTE]
> This is a proof-of-concept, not a shipped part of GeneratorPi. The device is a Raspberry Pi. The container here runs on an x64 test host to confirm the wiring, the framing, and the decode against a real meter.

## What it does

The container opens the serial adapter, issues one Modbus-RTU transaction per second, decodes the ten input registers, and prints an aligned row. On any read error it prints a short reason, reopens the port, and keeps looping, so a re-seated cable recovers on its own.

The reader is structurally observer-only. It emits one Modbus verb: function code 4 (read input registers). No write, configuration, or energy-reset verb exists anywhere in the code, so the container cannot change anything on the meter.

## Protocol

| Setting | Value |
| --- | --- |
| Transport | Modbus-RTU over USB serial |
| Line | 9600 baud, 8 data bits, no parity, 1 stop bit (8N1) |
| Function code | 4 (read input registers) only |
| Register block | 0x0000..0x0009, ten registers, one transaction |
| Slave address | 1 by default, with 0xF8 (the general address) as a fallback |

The ten registers decode as follows. The 32-bit quantities are little-endian by register (low word first).

| Register | Quantity | Scale |
| --- | --- | --- |
| 0 | Voltage | value / 10 (V) |
| 1-2 | Current | value / 1000 (A) |
| 3-4 | Power | value / 10 (W) |
| 5-6 | Energy | value (Wh, cumulative) |
| 7 | Frequency | value / 10 (Hz) |
| 8 | Power factor | value / 100 |
| 9 | Alarm | 0xFFFF means asserted |

## Usage

Pass the host serial device into the container with `--device`. Use the stable `/dev/serial/by-id/` path so the adapter keeps the same name across reboots and re-plugs.

```
docker run --rm \
  --device=/dev/serial/by-id/usb-Prolific_Technology_Inc._USB-Serial_Controller_D-if00-port0:/dev/ttyUSB0 \
  gp-pzem-poc:latest
```

Two environment variables tune the read without a rebuild:

- `PZEM_ADDR` -- slave address (default `1`, with `0xF8` tried as a fallback).
- `PZEM_INTERVAL` -- seconds between reads (default `1`).

## Expected output

On a wall outlet with nothing drawing current through the meter, expect a live voltage near 115-125 V and a frequency near 60 Hz. Current, power, and power factor read zero. That is a successful read, not a fault. The meter reads voltage and frequency from a bare line tap, with no load required.

```
PZEM PoC read-only: port=/dev/ttyUSB0 addr candidates=['0x1', '0xf8'] baud=9600 8N1 (function code 4 only)
Time        Volts      Amps      Watts        Wh      Hz     PF  Alarm
22:25:20    119.4     0.000        0.0         2    60.0   0.00  no
22:25:21    119.4     0.000        0.0         2    59.9   0.00  no
22:25:22    119.3     0.000        0.0         2    59.9   0.00  no
```

> [!IMPORTANT]
> A PZEM-004T draws its measuring supply from the AC it watches. A meter with no live AC on its terminals stays completely silent on Modbus. It does not return zeros; it returns nothing. Confirm AC is present before chasing a wiring or address fault.

## Why it is safe

- Only function code 4 is ever sent. The container cannot command or reconfigure the meter.
- It touches no GPIO and has no path to the relay, so it cannot start or stop a generator.
- Every read failure is caught and retried. Nothing crashes the loop.
