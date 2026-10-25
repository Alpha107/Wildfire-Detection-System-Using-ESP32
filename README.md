<h1 align="center">🔥 Wildfire Detection System · ESP32</h1>

<p align="center">Smoke and flame sensors raise a local alarm and send a timestamped SMS alert.</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-IoT-orange" alt="ESP32">
  <img src="https://img.shields.io/badge/alerts-GSM%20SMS-red" alt="GSM">
  <img src="https://img.shields.io/badge/status-docs%20only-lightgrey" alt="Status">
</p>

> **Status:** design write-up only. Firmware, diagrams and photos aren't in this repo yet
> ([details](#status--known-issues)).

## Overview

- **Senses** smoke (MQ-2 / MQ-7) and flame (IR) continuously.
- **Alerts** on site with a buzzer and LEDs, and remotely by SMS through a GSM module.
- **Timestamps** each event with an RTC, so alerts keep the right time through power cuts.

## How it works

```mermaid
flowchart LR
    S["Smoke sensor<br/>MQ-2 / MQ-7"] --> E["ESP32"]
    F["Flame sensor<br/>IR"] --> E
    R["RTC<br/>DS3231"] --> E
    E --> B["Buzzer + LEDs"]
    E --> G["GSM SIM800<br/>SMS alert"]
```

## Hardware

| Part | Role |
|---|---|
| ESP32 | Controller |
| MQ-2 / MQ-7 | Smoke and gas |
| IR flame sensor | Fire |
| DS3231 / DS1307 RTC | Event timestamps |
| SIM800 / SIM900 | SMS alerts |
| Buzzer, LEDs | Local alarm |

## Status & known issues

**What's missing from the repo:** source code, diagrams and photos (linked before but never uploaded).

**Problems found while building**
- **False alarms:** sunlight triggers IR flame sensors, and ambient smoke trips the MQ sensors.
- **Late alerts:** weak GSM signal delayed SMS delivery.
- **Calibration:** MQ sensors need warm-up time and recalibration as temperature and humidity change.
- **Power:** the GSM module's transmit bursts drew current spikes that destabilised the supply.

## Roadmap

- [ ] Upload firmware, diagrams and photos
- [ ] Require smoke AND flame (or a short confirm window) before alerting
- [ ] Multiple nodes over LoRa; solar power for remote sites
- [ ] Cloud log and map of alerts
