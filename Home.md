# polluSensWeb Wiki

**polluSensWeb** is a free, open-source, browser-based tool that connects to UART air-quality sensors through the **Web Serial API**, parses their binary frames, and plots the readings live — no drivers, no installs, no servers.

👉 **Live app:** https://wespeakenglish.github.io/polluSensWeb/

## Start here

| If you want to… | Read |
|---|---|
| Plug in a sensor and see data in 5 minutes | [Getting Started](Getting-Started) |
| Wire a UART, I²C or 1-Wire sensor | [How to connect](#how-to-connect) |
| Check whether your sensor is supported | [Supported Sensors](Supported-Sensors) |
| Learn what every button does | [User Interface](User-Interface) |
| Describe a new sensor in JSON | [Sensor Configuration Reference](Sensor-Configuration-Reference) |
| Reuse an existing sensor definition | [Inheritance](Inheritance) |
| Handle sensors that need init / polling sequences | [Multi-Command Sensors](Multi-Command-Sensors) |
| Walk through adding a sensor end-to-end | [Adding a New Sensor](Adding-a-New-Sensor) |
| Use a Sensirion SEN55 over UART (undocumented protocol) | [SEN5x UART Protocol](SEN5x-UART-Protocol) |
| Push readings to a server or dashboard | [Webhooks](Webhooks) |
| Run your own copy | [Self-Hosting and Local Use](Self-Hosting-and-Local-Use) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## How to connect

polluSensWeb talks to a serial (COM) port. Depending on the sensor's interface, it is connected in one of three ways.

### UART sensors (most PM and CO₂ sensors)

Use a USB-UART adapter (CP2102, CH340, FT232…). TX and RX **cross**:

```
 USB-UART adapter              Sensor
   TX ──────────────────────── RX
   RX ──────────────────────── TX
  VCC ──────────────────────── VCC   (5 V or 3.3 V, check the datasheet)
  GND ──────────────────────── GND
```

Many PM sensors need a 5 V supply but use 3.3 V logic on TX/RX, so match the adapter's logic level to the sensor.

### I²C sensors (Sensirion SEN63C, SEN66, SCD41…)

I²C sensors cannot be connected to a USB-UART adapter directly. They need a USB-to-I²C bridge that shows up as a serial port; the configs in `sensors.json` target the [KEL USB-I2C module](https://www.tindie.com/products/kel/usb-i2c-module/). Lines do **not** cross:

```
 USB-I²C bridge                                Sensor
                    VDD
                     │
                    ┌┴┐
                 R1 │ │ 4.7 kΩ
                    └┬┘
  SDA ───────────────┴──────────────────────── SDA
  SCL ───────────────┬──────────────────────── SCL
                    ┌┴┐
                 R2 │ │ 4.7 kΩ
                    └┬┘
                     │
                    VDD
  VCC ──────────────────────────────────────── VDD   (check the datasheet, often 3.3 V)
  GND ──────────────────────────────────────── GND
```

> ⚠️ **The KEL USB-I2C module has no pull-up resistors.** Add one resistor from SDA to VDD (R1) and one from SCL to VDD (R2), 2.2–10 kΩ (4.7 kΩ is a good default). Without them the bus does not work: the sensor never answers and every packet fails. Bare Sensirion sensors (SEN63C, SEN66, SCD41) have no pull-ups either. Some breakout boards include them; if yours does, the external resistors are not needed.

Connect the pull-ups to the sensor's supply voltage (VDD), not to a higher voltage, so the logic level stays within the sensor's limits. Keep I²C wires short, ideally under about 30 cm; with longer cables use lower resistor values (e.g. 2.2 kΩ).

### 1-Wire sensors (DS18B20)

polluSensWeb drives 1-Wire through a plain USB-UART adapter (the "1-Wire over UART" method), so any hardware built this way works:

- **Ready-made USB DS18B20 thermometer (recommended):** the [usbtemp.com](https://usbtemp.com/) thermometer is built exactly this way (a USB-UART chip with TX/RX joined to the sensor's data line). It shows up as a serial port and needs no wiring: plug it in and select **usbtemp.com USB thermometer (DS18B20)** in the sensor list.
- **Do it yourself:** any USB-UART adapter (CP2102, CH340, FT232…) plus a diode and a resistor, wired as below.

Dedicated 1-Wire bus masters are a different story:

- **DS9490R-type USB adapters** don't appear as a serial port, so the browser cannot open them.
- **DS2480B-based serial adapters** (e.g. DS9097U) do appear as a serial port, but use their own command protocol. They would need their own sensor definition, which `sensors.json` doesn't include.

DIY wiring: TX and RX are joined into one data line, and TX goes through a diode so it can only pull the line low:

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
  VCC ─────────────────────────────────── VDD   (3.0–5.5 V)
  GND ─────────────────────────────────── GND
```

D1 is a small-signal (preferably Schottky) diode with its **cathode on TX**. How the UART generates 1-Wire time slots is explained in [1-Wire over UART](Multi-Command-Sensors#1-wire-over-uart-per-command-baud-rate). For a detailed walkthrough of the 1-Wire protocol and the UART technique (reset at 9600 baud, one UART byte per bit at 115200 baud), see [1-Wire protocol analysis and implementation using UART](https://cnnblike.com/post/stm32-OneWire/) by Ke Li.

More wiring details: [Getting Started](Getting-Started#2-wire-the-sensor) · Sensirion SEN55 over UART: [SEN5x UART Protocol](SEN5x-UART-Protocol#wiring-physical-layer)

## Key features

- Live serial acquisition with frame detection (start/end bytes, length, byte-stuffing)
- Checksum validation using JavaScript expressions
- Multi-command sequences for sensors that must be polled or initialised
- Multiple live charts with per-signal colour, thickness and smoothing
- Full CSV export (timestamp + all signals)
- Webhooks with templated headers and body
- Custom sensor definitions loaded from your own JSON file
- Works offline once loaded (except webhooks)

## Links

- Repository: https://github.com/WeSpeakEnglish/polluSensWeb
- Default sensor list: [`sensors.json`](https://github.com/WeSpeakEnglish/polluSensWeb/blob/main/sensors.json)
- Project homepage: https://pollutants.eu/sensor
- Hackaday project: https://hackaday.io/project/203369-uart-air-pollution-sensor-in-browser-easy
