# Multi-Command Sensors

Some sensors don't stream data on their own. They must be woken up, configured, and then polled — often with a different reply format for each command. The `commands` array handles this.

## When to use it

- The sensor needs an initialisation sequence (e.g. Sensirion SCD30, SEN63C, SCD41).
- Data must be requested with a command and read back.
- Different commands return different frame formats.
- The sensor sits behind a bridge (e.g. I²C-to-USB) that needs its own protocol.
- The protocol needs different serial speeds within one transaction (e.g. [1-Wire over UART](#1-wire-over-uart-per-command-baud-rate)).

## Command object

| Field | Required | Type | Description |
|---|---|---|---|
| `command` | yes | string | Hex bytes to send, e.g. `"1B 41 6B 57 00 52 03 53"` |
| `repeat` | no | number | `0` = run once during init; `≥ 1` = run N times per measurement cycle |
| `postDelay_ms` | no | number | Wait this long after sending before the next step |
| `baudRate` | no | number | Switch the port to this speed before sending — see [1-Wire over UART](#1-wire-over-uart-per-command-baud-rate) |
| `frame` | no | object | How to detect this command's reply (same as top-level `frame`) |
| `checksum` | no | object | How to validate the reply |
| `data` | no | object | Signals to extract from the reply |
| `id` | no | number | Only used by child sensors to override a parent command — see [Inheritance](Inheritance#per-command-override) |

Extra keys such as `_comment` inside a command are a handy way to document each step.

## Execution flow

```
Connect
  │
  ├─ Init phase: every command with repeat: 0, in order, once
  │
  └─ Measurement loop (while connected):
        every command with repeat ≥ 1, in order,
        each sent `repeat` times, waiting postDelay_ms after each
Disconnect
  └─ stop_command (if defined)
```

- A command without `frame`/`data` is just sent (e.g. a configuration write).
- A command with `frame`/`checksum`/`data` has its reply parsed; any command's data can feed the charts.

## `start_command` and `stop_command`

| | Classic mode | Multi-command mode |
|---|---|---|
| `start_command` | Sent after connect | **Ignored** — use a `repeat: 0` command instead |
| `stop_command` | Sent on disconnect | Sent on disconnect |

## Skeleton

Command bytes, frame length and expressions below are placeholders — replace them with values from your sensor's datasheet.

```json
{
  "name": "My Polled Sensor",
  "port": { "baudRate": 115200, "dataBits": 8, "stopBits": 1, "parity": "none" },
  "stop_command": "7E 00 01 00 FE 7E",
  "commands": [
    {
      "_comment": "start measurement (once)",
      "command": "7E 00 00 02 01 03 F9 7E",
      "repeat": 0,
      "postDelay_ms": 1000
    },
    {
      "_comment": "read measured values (every cycle)",
      "command": "7E 00 03 00 FC 7E",
      "repeat": 1,
      "postDelay_ms": 1000,
      "frame": { "startByte": "0x7E", "endByte": "0x7E", "length": 10,
                 "stuffing": [["7D 5E", "0x7E"], ["7D 5D", "0x7D"]] },
      "checksum": { "eval": "...", "compare": "..." },
      "data": {
        "PM2.5": { "value": "...", "unit": "μg/m³" }
      }
    }
  ]
}
```

For a fully annotated walkthrough — protocol, frames, checksum and how each byte maps to the JSON — see [SEN5x UART Protocol](SEN5x-UART-Protocol). For more complete working examples, look at `Sensirion SPS30`, `Sensirion SCD41 via KEL I2C to UART` and `Sensirion SEN55 UART` in [`sensors.json`](https://github.com/WeSpeakEnglish/polluSensWeb/blob/main/sensors.json).

## 1-Wire over UART (per-command baud rate)

1-Wire devices such as the Maxim/Dallas **DS18B20** temperature sensor use a single open-drain data line with strict timing, not a UART. A plain USB-UART adapter can still drive them: TX and RX are joined into one data line (TX through a diode or resistor so it can only pull the line low, with a pull-up on the line), so the host always reads back what it sent — plus anything the device pulled low:

```
 USB-UART adapter                         DS18B20
                         VCC
                          │
                         ┌┴┐
                         │ │ R pull-up (e.g. 4.7 kΩ)
                         └┬┘
                          │
   TX ───────|◄───────────┤
            D1            │
   RX ────────────────────┴────────────── DQ
  VCC ─────────────────────────────────── VDD
  GND ─────────────────────────────────── GND
```

- **D1** (e.g. a small-signal Schottky diode) has its cathode on TX. TX can pull the line low but never drive it high, which gives the open-drain behaviour 1-Wire needs, so the device can pull the line low as well.
- **R** pulls the line high when nobody drives it. Some adapters have enough internal pull-up on RX to work without it, but an external resistor is more reliable, especially with longer cables.
- **RX** sits directly on the data line and reads back every bit.
- Supply the DS18B20 from VDD (3.0–5.5 V). Parasite-power mode is not recommended here.

The UART then generates the 1-Wire time slots in hardware:

| 1-Wire action | Speed | UART byte sent | Reply |
|---|---|---|---|
| Reset / presence | 9600 baud | `F0` (≈ 500 µs low pulse) | `F0` = no device; anything else = device present |
| Write 0 | 115200 baud | `00` (≈ 78 µs low) | echo |
| Write 1 / read slot | 115200 baud | `FF` (≈ 9 µs low, start bit only) | `FF` = device sent **1**, otherwise **0** |

Each 1-Wire bit takes one UART byte, sent **LSB first**, so one 1-Wire byte becomes eight UART bytes. For example `0xCC` (Skip ROM) = bits `0 0 1 1 0 0 1 1` = `00 00 FF FF 00 00 FF FF`.

Because reset and data need different speeds, any command can carry an optional `baudRate`:

- Before the command is sent, the current speed is compared with `baudRate`. If they differ, the port is closed and reopened at the new speed (Web Serial cannot change the speed of an open port). `dataBits`, `stopBits` and `parity` still come from `port`.
- The receive buffer is cleared after the switch, so bytes received at the previous speed are discarded.
- The speed stays in effect for the following commands until another command sets a different one.
- Commands **without** `baudRate` don't change the speed, so existing configurations behave as before.
- If the port cannot be reopened, the error is logged and the sequence stops.

The switch takes a few milliseconds, which is fine for 1-Wire (idle gaps between slots are allowed) and for most request/response protocols.

Further reading: [1-Wire protocol analysis and implementation using UART](https://cnnblike.com/post/stm32-OneWire/) (Ke Li) explains the 1-Wire time slots, the DS18B20 commands and the UART technique in detail.

### DS18B20 example

A DS18B20 reading is a sequence of reset + command pairs. Each reset is a `F0` command at 9600 baud with a 1-byte reply frame; each data part runs at 115200 baud and its reply frame length equals the number of bytes sent (every byte is echoed).

| Step | `repeat` | Speed | 1-Wire bytes | Sent as | Reply length |
|---|---|---|---|---|---|
| Reset | 0 | 9600 | — | `F0` | 1 |
| Configure | 0 | 115200 | `CC 4E 4B 46 7F` (Skip ROM, Write Scratchpad: TH, TL, 12-bit resolution) | 40 bytes | 40 |
| Reset | 1 | 9600 | — | `F0` | 1 |
| Convert | 1 | 115200 | `CC 44` (Skip ROM, Convert T), then `postDelay_ms: 800` (12-bit conversion takes up to 750 ms) | 16 bytes | 16 |
| Reset | 1 | 9600 | — | `F0` | 1 |
| Read | 1 | 115200 | `CC BE` (Skip ROM, Read Scratchpad) + 72 read slots | 16 + 72 × `FF` | 88 |

In the 88-byte reply of the read step, bytes 0–15 are the echo of `CC BE` and bytes 16–87 are the 9 scratchpad bytes, 8 UART bytes each. A small helper rebuilds scratchpad byte `i`, and the same helper is used in `checksum.eval` and in the signal:

```js
const B = i => data.slice(16 + i * 8, 24 + i * 8)
                   .reduce((v, b, k) => v | ((b === 0xFF ? 1 : 0) << k), 0);
```

- **Checksum:** the Dallas/Maxim CRC-8 (reflected polynomial `0x8C`) over all 9 scratchpad bytes must be `0`. Also require that not all bytes are zero, because a line held low (no sensor, short circuit) would also give CRC `0`. `eval` returns `true`/`false`, so `compare` is `"true"`.
- **Temperature:** bytes 0 (LSB) and 1 (MSB) form a signed 16-bit value in 1/16 °C: `((((B(1) << 8) | B(0)) << 16) >> 16) / 16`.

The complete working definition is the DS18B20 USB thermometer entry in [`sensors.json`](https://github.com/WeSpeakEnglish/polluSensWeb/blob/main/sensors.json).

> ℹ️ The example uses Skip ROM (`CC`), so it expects **one** device on the line. With several devices, use Match ROM (`55` + the 8-byte ROM code) instead.

## Tips

- Give the sensor enough time: check the datasheet's execution time for each command and set `postDelay_ms` accordingly.
- The first reading after starting a measurement is often invalid; a `repeat: 0` "priming" read can discard it.
- Checksums can include extra validity checks — the SCD41 config, for example, returns `1` only if every CRC-8 matches, and compares against `"1"`.
