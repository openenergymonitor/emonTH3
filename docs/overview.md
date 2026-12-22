<a class="btn" href="https://shop.openenergymonitor.com/emonth-temperature-humidity-node/">Buy in Shop</a>

# Overview

The **emonTH3** (_Energy Monitor Temperature Humidity 3_) is an open-source, ultra-low-power wireless temperature, humidity, pulse-counting, and optional CO₂ monitoring node for the [OpenEnergyMonitor](https://openenergymonitor.org) ecosystem.

Data from the emonTH3 is transmitted via wireless RF (`433.92 MHz`, LowPowerLabs format) to an emonPi / emonHP base-station for logging, processing, and graphing in Emoncms.

![emonTH3 PCB](img/emonth3.png)

The emonTH3 is an evolution of the [emonTH2](https://docs.openenergymonitor.org/emonth2/index.html), upgrading to a 32-bit Arm Cortex-M23 MCU, TI `HDC2010` sensor, and a `TPS61291` boost/bypass power architecture to achieve longer battery life on smaller `2 × AAA` batteries while adding CO₂ and multi-sensor support without recompiling firmware.

## What's New in emonTH3

- **Modern 32-bit MCU**: Microchip `ATSAML10E15A` Arm Cortex-M23 microcontroller (`8 MHz`) with deep `STANDBY` sleep and hardware RTC wakeups, replacing the ATmega328p.
- **TI HDC2010 Internal Sensor**: Ultra-low-power `HDC2010` temperature and humidity sensor (`I2C` with hardware `DRDY` interrupt), replacing the Si7021.
- **TPS61291 Boost/Bypass Power Architecture**: The boost converter enters low-quiescent **Bypass mode** during sleep and boosts cleanly to `3.3 V` only when sampling and transmitting, extending multi-year battery life on **2 × AAA** cells (replacing 2 × AA).
- **Optional I²C CO₂ Sensor Expansion**: Dedicated 5-pin I²C expansion header (`J6`) with auto-detection for Sensirion **STCC4** (`SEK-STCC4`) and **SCD4x** (`SCD40`, `SCD41`, `SCD43`) CO₂ sensors.
- **Runtime-Configurable Multi-Sensor Support**: Supports `0`, `1`, or `4` external `DS18B20` temperature sensors selectable over serial without recompiling the firmware.
- **Built-in Serial Bootloader & NVM Config**: Update firmware over UART and store all configuration settings in Data Flash (`NVM`).

## Features

- Wireless temperature, humidity, pulse-counting, and optional CO₂ monitoring node
- Communicates with emonPi / emonPi2 / emonPi3 / emonBase via RFM69 (`433.92 MHz` default, LowPowerLabs format with AES-128 encryption; `433.00 MHz` compatibility mode available)
- 5 year+ battery life on `2 × AAA` batteries (reduced to 3 years with Co2 sensor)
- Up to 4 × emonTH3 units selectable via onboard DIP switches (Node IDs `27–30` by default), or up to 60 nodes (`1–60`) via serial configuration
- Internal temperature and humidity (`HDC2010`)
- Support for up to 4 × external `DS18B20` temperature probes on switched 1-Wire power
- Interrupt-driven digital pulse counting input (`P`) with configurable pull-up, pull-down, or high-impedance mode and debounce timer
- Optional Sensirion `SEK-STCC4` or `SCD4x` CO₂ sensor via I²C expansion socket (`J6`)
- Optional UART serial data output (`115200 8N1`) in JSON or Key:Value format

## Hardware Specifications

| Subsystem | Specification |
|---|---|
| **Microcontroller** | Microchip `ATSAML10E15A-MUT` (Arm Cortex-M23 @ `8 MHz`, `32 KB` Flash, `4 KB` SRAM, `2 KB` Data Flash) |
| **Internal T/H Sensor** | TI `HDC2010` (`I2C` `0x40`, reported in `0.1 °C` / `0.1 %RH`) |
| **External Temperature** | Up to 4 × `DS18B20` on switched 1-Wire bus (`-55 °C` to `+125 °C`, onboard `4.7 kΩ` pull-up) |
| **Optional CO₂ Expansion** | 5-pin `2.54 mm` header `J6` supporting Sensirion `SEK-STCC4` (`0x64`) and `SCD40` / `SCD41` / `SCD43` (`0x62`) |
| **Pulse Input** | Digital interrupt input (`PA03`) with configurable pull-up/pull-down/none and `0–255 ms` debounce |
| **RF Radio** | HopeRF `RFM69W` + `ANT-433-HETH` helical antenna, LowPowerLabs format, `433.92 MHz` |
| **Power Supply** | `2 × AAA` batteries (`BT1`) via `TPS61291` `3.3 V` boost/bypass converter |
| **Serial Interface** | 6-pin `2.54 mm` FTDI-compatible UART header `J7` (`115200 8N1`) |
| **Dimensions & Enclosure** | PCB `76.5 × 79.0 mm` (`v1.3`); Camden Boss `CBRS01VBK` vented enclosure (`86 × 86 × 25.5 mm`) |

## PCB Floorplan

![emonTH3 PCB Floorplan](img/emonth3_floorplan.png)

As with all OpenEnergyMonitor hardware, the emonTH3 hardware design and firmware are fully open-source:

- Hardware repository: [openenergymonitor/emonTH3](https://github.com/openenergymonitor/emonTH3)
- Firmware repository: [openenergymonitor/emonTH3-fw](https://github.com/openenergymonitor/emonTH3-fw)
