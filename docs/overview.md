# Overview

The **emonTH3** (_Energy Monitor Temperature Humidity 3_) is an open-source, ultra-low-power, wireless temperature, humidity, pulse-counting, and optional CO₂ monitoring node designed for the [OpenEnergyMonitor](https://openenergymonitor.org) ecosystem.

Data from the emonTH3 is transmitted via sub-GHz wireless RF (`433.92 MHz` default, LowPowerLabs format) to an emonPi / emonBase web-connected base-station for logging, processing, and graphing in Emoncms.

![emonTH3 PCB](img/emonth3.png)

The emonTH3 is a complete hardware and firmware evolution of the [emonTH2](https://docs.openenergymonitor.org/emonth2/index.html), built around modern ultra-low-power components to increase battery life, reduce system cost, and expand sensor capability without requiring firmware recompilation.

## What's New in emonTH3

- **Modern 32-bit MCU**: Microchip `ATSAML10E15A` Arm Cortex-M23 microcontroller (`8 MHz`) with deep `STANDBY` sleep and hardware RTC wakeups, replacing the ATmega328p.
- **TI HDC2010 Internal Sensor**: Ultra-low-power `HDC2010` temperature and humidity sensor (`I2C` with hardware `DRDY` interrupt), replacing the Si7021.
- **TPS61291 Boost/Bypass Power Architecture**: The boost converter enters low-quiescent **Bypass mode** during sleep and boosts cleanly to `3.3 V` only when sampling and transmitting, extending multi-year battery life on **2 × AAA** cells (replacing 2 × AA).
- **Optional I²C CO₂ Sensor Expansion**: Dedicated 5-pin I²C expansion header (`J6`) with auto-detection for Sensirion **STCC4** (`SEK-STCC4`) and **SCD4x** (`SCD40`, `SCD41`, `SCD43`) CO₂ sensors.
- **Runtime-Configurable Multi-Sensor Support**: Supports `0`, `1`, or `4` external `DS18B20` temperature sensors selectable over serial without recompiling the firmware.
- **External 5 V Power Isolation**: Dedicated `AP2112K-3.3` LDO and `FDN306P` P-MOSFET power-path switch on the `5 V` screw terminal prevent backfeeding the AAA batteries when externally powered.
- **Built-in Serial Bootloader & NVM Config**: Update firmware over UART without an external programmer, and store all configuration settings in CRC-protected Data Flash (`NVM`).

## Features

- Wireless temperature, humidity, pulse-counting, and optional CO₂ monitoring node
- Communicates with emonPi / emonPi2 / emonPi3 / emonBase via RFM69 (`433.92 MHz` default, LowPowerLabs format with AES-128 encryption; `433.00 MHz` compatibility mode available)
- Multi-year battery life on `2 × AAA` batteries (not included), or optional `5 V DC` external power via screw terminal
- Up to 4 × emonTH3 units selectable via onboard DIP switches (Node IDs `27–30` by default), or up to 60 nodes (`1–60`) via serial configuration
- Internal temperature and humidity (`HDC2010`)
- Support for up to 4 × external `DS18B20` temperature probes on switched 1-Wire power
- Interrupt-driven digital pulse counting input (`P`) with configurable pull-up, pull-down, or high-impedance mode and debounce timer
- Optional Sensirion `SEK-STCC4` or `SCD4x` CO₂ sensor via I²C expansion socket (`J6`)
- Optional UART serial data output (`115200 8N1`) in JSON or Key:Value format

## Hardware Specifications

| Subsystem | Component / Specification |
|---|---|
| **Microcontroller** | Microchip `ATSAML10E15A-MUT` (Arm Cortex-M23 @ `8 MHz`, `32 KB` Flash with `1 KB` bootloader, `4 KB` SRAM, `2 KB` Data Flash) |
| **Internal T/H Sensor** | Texas Instruments `HDC2010` (`I2C` addr `0x40`, `DRDY` interrupt, 16-bit raw resolution, reported in `0.1 °C` / `0.1 %RH`) |
| **External Temperature** | Up to 4 × `DS18B20` on switched 1-Wire bus (`-55 °C` to `+125 °C`, 12-bit conversion, onboard `4.7 kΩ` pull-up) |
| **Optional CO₂ Expansion** | 5-pin `2.54 mm` header `J6` (`SDA`, `SCL`, `3V3`, `GND`, `EN`), supporting Sensirion `SEK-STCC4` (`0x64`) and `SCD40` / `SCD41` / `SCD43` (`0x62`) |
| **Pulse Input** | Interrupt-driven digital input (`PA03`) with configurable internal pull-down / pull-up / none and `0–255 ms` minimum pulse period |
| **RF Radio** | HopeRF `RFM69W` with `ANT-433-HETH` helical antenna, LowPowerLabs format, `433.92 MHz` default (configurable `433.00 MHz`) |
| **Power Supply** | `2 × AAA` batteries (`BT1`, Keystone `2468`) via `TPS61291` `3.3 V` boost/bypass converter, or `5 V DC` via `AP2112K-3.3` LDO |
| **Serial & Debug** | 5-pin `2.54 mm` UART/GPIO header `J4` (`115200 8N1`) + 10-pin `1.27 mm` ARM SWD header `J2` |
| **Dimensions & Enclosure** | PCB `76.5 × 79.0 mm` (v1.1); Camden Boss `CBRS01VBK` vented room sensor enclosure (`86 × 86 × 25.5 mm`) |

## PCB Layout & Floorplan

![emonTH3 PCB Floorplan](img/emonth3_floorplan.png)

As with all OpenEnergyMonitor hardware, the emonTH3 hardware design and firmware are fully open-source:

- Hardware repository: [openenergymonitor/emonTH3](https://github.com/openenergymonitor/emonTH3)
- Firmware repository: [openenergymonitor/emonTH3-fw](https://github.com/openenergymonitor/emonTH3-fw)
