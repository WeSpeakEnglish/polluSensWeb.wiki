# Supported Sensors

These sensors are defined in the default [`sensors.json`](https://github.com/WeSpeakEnglish/polluSensWeb/blob/main/sensors.json). "Mode" tells you whether the sensor streams data on its own (**classic**) or is polled with a command sequence (**multi-command**, see [Multi-Command Sensors](Multi-Command-Sensors)).

## Particulate matter (PM)

| Sensor | Baud | Mode | Based on | Signals |
|---|---|---|---|---|
| Panasonic SN-GCJA5 | 9600 | classic | — | PM1, PM2.5, PM10 |
| Honeywell HPMA115S0-XXX | 9600 | classic | — | PM2.5, PM10 |
| Plantower PMSA003-S | 9600 | classic | — | PM1.0 / PM2.5 / PM10 (factory and atmospheric) |
| Plantower PS3003A | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Plantower PMS1003 | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Plantower PMS3003 | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Plantower PMS5003 | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Plantower PMS6003 | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Plantower PMS7003 | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Plantower PMS9103 | 9600 | classic | PMSA003-S | same as PMSA003-S |
| Nova PM SDS011 | 9600 | classic | — | PM2.5, PM10 |
| Sensirion SPS30 | 115200 | multi-command | — | PM1.0–PM10 mass, number concentrations |
| SHUYI SY210 | 9600 | classic | — | PM2.5 |
| TERA NextPM | 115200 | multi-command | — | PM1/2.5/10 (µg/m³ and pcs/L), temperature, humidity |
| YYS DC01 | 9600 | classic | — | PM2.5 |
| YYS D01 / D01-P | 9600 | classic | YYS DC01 | PM2.5 |
| YYS D9 | 9600 | classic | — | PM1.0, PM2.5, PM10 |
| YYS D3 / D5 / D7 / D7B | 9600 | classic | YYS D9 | PM1.0, PM2.5, PM10 |
| Winsen ZH03B | 9600 | classic | — | PM1.0, PM2.5, PM10 |

## CO₂

| Sensor | Baud | Mode | Based on | Signals |
|---|---|---|---|---|
| SenseAir S8 004-0-0053 | 9600 | classic | — | CO2 |
| SenseAir S8 004-0-0017 | 9600 | classic | S8 004-0-0053 | CO2 |
| SenseAir S88 Residential / LP / GH | 9600 | classic | S8 004-0-0053 | CO2 |
| SenseAir K30 / K33 / eSENSE | 9600 | classic | S8 004-0-0053 | CO2 |
| SenseAir K33 ICB | 9600 | classic | S8 004-0-0017 | CO2 |
| Sensirion SCD30 | 19200 | classic | — | CO2, temperature, humidity |

## Multi-parameter

| Sensor | Baud | Mode | Signals |
|---|---|---|---|
| Air Master AM7 Plus | 19200 | classic | PM2.5, PM10, HCHO, VOCs, CO₂, temperature, humidity |
| Sensirion SEN55 (UART) ¹ | 115200 | multi-command | PM1.0–PM10, RH, temperature, VOC, NOx |
| Sensirion SEN63C via KEL I²C-to-USB | 9600 | multi-command | PM1.0–PM10, RH, temperature, CO2 |
| Sensirion SEN66 via KEL I²C-to-USB | 9600 | multi-command | PM1.0–PM10, RH, temperature, VOC, NOx |
| Sensirion SCD41 via KEL I²C-to-USB | 9600 | multi-command | CO2, temperature, RH |

¹ Sensirion documents the SEN5x as I²C-only. The UART protocol was reverse-engineered on a SEN55 (firmware 2.0); leave the SEL pin floating to select UART. Details: [SEN5x UART Protocol](SEN5x-UART-Protocol).

## Credits

- TERA NextPM — thanks to Michael Lažan ([senzorvzduchu.cz](https://senzorvzduchu.cz/)) for testing.

## Your sensor isn't here?

Many sensors can be added with only a JSON file — no code changes. See [Adding a New Sensor](Adding-a-New-Sensor).
