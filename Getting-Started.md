# Getting Started

## 1. What you need

- **A Chromium-based browser** with Web Serial support:

  | Browser | Minimum version |
  |---|---|
  | Chrome | 89 |
  | Edge | 89 |
  | Opera | 75 |
  | Brave | 1.24 |

  Firefox and Safari do **not** support Web Serial.
- **A supported sensor** — see [Supported Sensors](Supported-Sensors).
- **An adapter** that matches your sensor's interface:
  - **UART sensors:** a USB-to-UART adapter (CP2102, CH340, FT232, etc.), unless the sensor already has USB.
  - **I²C sensors** (Sensirion SEN63C / SEN66 / SCD41): a USB-to-I²C bridge. The configs in `sensors.json` target the [KEL USB-I2C module](https://www.tindie.com/products/kel/usb-i2c-module/). You also need **two pull-up resistors** (e.g. 4.7 kΩ).
  - **1-Wire sensors** (DS18B20): either a ready-made USB thermometer such as [usbtemp.com](https://usbtemp.com/) (recommended, no wiring needed), or a USB-to-UART adapter plus **one diode** (small-signal, preferably Schottky) and **one pull-up resistor** (e.g. 4.7 kΩ). Dedicated 1-Wire masters (DS9490R, DS2480B/DS9097U) are not supported. See [Home](Home#1-wire-sensors-ds18b20).

## 2. Wire the sensor

Full schematics for all three interfaces are on the [Home page](Home#how-to-connect).

### UART sensors

| Sensor | Adapter |
|---|---|
| TX | RX |
| RX | TX |
| GND | GND |
| VCC | 5 V or 3.3 V — **check the datasheet** |

> ℹ️ **Sensirion SEN55:** leave the SEL pin (pin 5) unconnected so the sensor starts in UART mode. See [SEN5x UART Protocol](SEN5x-UART-Protocol#wiring-physical-layer).

> ⚠️ Many PM sensors (e.g. Plantower PMS5003) need a **5 V supply** but use **3.3 V logic** on TX/RX. Make sure your adapter's logic level matches the sensor.

### I²C sensors

| Sensor | USB-I²C bridge |
|---|---|
| SDA | SDA (no crossing) |
| SCL | SCL (no crossing) |
| GND | GND |
| VDD | supply per datasheet, often 3.3 V |
| — | **R1** 4.7 kΩ from SDA to VDD |
| — | **R2** 4.7 kΩ from SCL to VDD |

> ⚠️ **The KEL USB-I2C module has no pull-up resistors**, and bare Sensirion sensors don't either. Without R1 and R2 the sensor never answers. Skip them only if your sensor breakout board already has pull-ups. Connect them to the sensor's VDD, and keep the wires short (ideally under 30 cm).

### 1-Wire sensors (DS18B20)

Using a ready-made [usbtemp.com](https://usbtemp.com/) thermometer? Skip this step: plug it in and select **usbtemp.com USB thermometer (DS18B20)**. For a DIY setup with a USB-UART adapter:

| DS18B20 | USB-UART adapter |
|---|---|
| DQ | RX directly, **and** TX through diode D1 (cathode towards TX) |
| DQ | **R** 4.7 kΩ pull-up to VCC |
| VDD | VCC (3.0–5.5 V) |
| GND | GND |

> ℹ️ TX and RX are joined into one data line. The diode lets TX pull the line low but never drive it high, so the sensor can answer on the same wire. How this works: [1-Wire over UART](Multi-Command-Sensors#1-wire-over-uart-per-command-baud-rate).

## 3. Connect

1. Open https://wespeakenglish.github.io/polluSensWeb/
2. Pick your sensor in the **Sensor** dropdown.
3. Click **Connect** and choose the serial port in the browser's pop-up.
4. Raw packets appear in the **Log** with ✅ (checksum OK) or ❌ (checksum failed).

## 4. Plot data

1. In **Create a Chart**, give the chart a name.
2. Tick the signals you want and adjust colour, thickness and tension if you like.
3. Click **Create Chart**. You can create as many charts as you need.

## 5. Save data

Click **Save CSV** at any time. The file contains **every frame since you connected**: an ISO-8601 `timestamp` column followed by one column per signal.

## Next steps

- Your sensor isn't listed? → [Adding a New Sensor](Adding-a-New-Sensor)
- Send data to a server? → [Webhooks](Webhooks)
- Something not working? → [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
