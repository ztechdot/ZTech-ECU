<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="logo_light.png">
    <img alt="Z TECH." src="logo_light.png" width="200">
  </picture>
  <h2>Engine Control Unit</h2>
</div>

<p align="center">
  <img alt="Status"   src="https://img.shields.io/badge/Status-in%20development-yellow">
  <img alt="Firmware" src="https://img.shields.io/badge/Firmware-v0.19-blue">
  <img alt="MCU"      src="https://img.shields.io/badge/MCU-STM32F401-orange">
  <img alt="Engine"   src="https://img.shields.io/badge/Engine-2--stroke%20%C2%B7%201%20cyl-lightgrey">
  <img alt="Tuning"   src="https://img.shields.io/badge/Tuning-TunerStudio/VETuner-informational">
  <img alt="License"  src="https://img.shields.io/badge/License-Proprietary-red">
</p>

<p align="center">
  <b>An engine management system (ECU) for small single-cylinder
  two-stroke engines, based on the STM32F401.</b>
</p>

---
<div align="center">
  <picture>
    <img alt="ZTech ECU" src="Board & Schematic/ZTech_ECU_v0.1_Board_Front.png" width="680">
  </picture>
</div>

## About

ZTech ECU is an engine management system – hardware, firmware and
configuration in one place. It runs a single-cylinder two-stroke engine: ignition, fuel
injection (Alpha-N), electronic **separate lubrication** via a metering oil pump (no premix
required), an optional **electronic throttle (drive-by-wire)** and a **speed limiter**.
Tuning is done through TunerStudio/VETuner over USB or Wi-Fi.

> **Proprietary software and hardware.** All rights reserved. See [LICENSE](LICENSE).

## Features

### Ignition
- **Hardware-precise timing:** timer output compare fires the coil with 0.5 µs resolution, independent of the main loop
- **Ignition map** over RPM, fixed timing while cranking
- **Battery-compensated dwell** with a hard limit to protect coil and IGBT
- **Per-tooth tracking:** spark timing is refined on every tooth as RPM changes

### Fuel injection (Alpha-N)
- **VE table** over throttle position × RPM, injection once per revolution
- **Corrections:** warm-up, cranking enrichment, after-start, acceleration, intake air temperature, barometric pressure
- **Injector dead time** compensated for battery voltage
- **Overrun fuel cut** and a **limp-home mode** on TPS failure
- **Fuel pump control** with prime on key-on and shutdown when the engine stops

### 2-stroke oil pump (separate lubrication)
- **Electronic separate lubrication** via a pulsed metering pump – no premix needed
- **Fuel-proportional metering:** oil is dosed from the fuel actually injected, holding a constant oil : fuel ratio
- **Set up in physical units:** mixture ratio (1 : X), oil volume per stroke, injector flow
- **Idle / overrun floor**, **prime strokes** on power-on, pump stroke-rate limiting

### Electronic throttle (drive-by-wire)
- **Switchable in TunerStudio** between a simple cable throttle and an electronic throttle
- Position control with feed-forward for the return spring, automatic learning of both end stops, redundant sensor plausibility checks, fail-safe limp mode

### Speed limiter
- **PI controller on wheel speed**, set up in TunerStudio
- Electronic throttle: limits the throttle opening. Cable throttle: spark retard + spark cut (injection keeps running)

### Crank decoder
- **Flexible trigger wheels:** single tooth, 4-1, and 5–32 teeth with 1 or 2 missing
- **VR or Hall sensor**, selectable trigger edge
- **Robust sync** and noise filtering with a sync-loss counter

### Sensors & diagnostics
- TPS (optional second sensor for plausibility), coolant and intake air temperature, battery voltage, wheel speed
- **Barometric pressure:** BMP280 over SPI
- **Sensor supply reference:** the 5 V supply is measured and the ratiometric sensors are corrected for supply drift
- **Fault detection:** open and short circuit on all sensors, with fallback values
- **Watchdog** restarts the ECU if the firmware hangs

### Tuning with TunerStudio/VETuner
- **USB (CDC) and Wi-Fi** via an on-board ESP32 web bridge: live data, tables and burning from the browser
- **Live data, datalogging and table editors**
- **Power-fail safe storage:** two alternating EEPROM slots with checksum

### Under the hood
- **STM32F401** (84 MHz, FPU), C++, LL drivers
- **Non-blocking design:** all time-critical tasks run on interrupts and timer hardware

## Inputs & Outputs

| Channel  | Function                           | Notes                                   |
|----------|------------------------------------|-----------------------------------------|
| **IGN**  | Ignition coil driver               | 1× output · no need for external CDI    |
| **INJ**  | Injector driver                    | 1× output · high-impedance injectors    |
| **OIL**  | 2-stroke oil pump driver           | pulsed metering / dosing pump           |
| **FP**   | Fuel pump driver                   |                                         |
| **ETB**  | Throttle motor driver              | DC motor, H-bridge · optional           |
| **TPS**  | Throttle position sensor           | Hall or potentiometer (1- or 2-track)   |
| **APPS** | Pedal / twist-grip sensor          | Hall (1- or 2-track) · for electronic throttle |
| **CKP**  | Crankshaft position sensor         | Hall or VR                              |
| **WSS**  | Wheel speed sensor                 | Hall                                    |
| **CLT**  | Coolant / engine temperature       | NTC thermistor                          |
| **IAT**  | Intake air temperature             | NTC thermistor · optional               |
| **BARO** | Barometric pressure                | BMP280 over SPI · optional              |
| **VBAT** | Battery voltage sensing            |                                         |

<sub>Hall = Hall-effect sensor · VR = variable reluctance · NTC = negative-temperature-coefficient thermistor</sub>

## Documentation

Full documentation coming soon.

## Usage and contributions

This project is proprietary. The source code, schematics and layouts may not be copied,
modified, distributed or manufactured without written permission. External contributions
(pull requests) are not accepted.

## License

Copyright (c) 2026 [Dein Name]. All rights reserved. See [LICENSE](LICENSE).
