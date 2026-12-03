# Technical

This page documents the emonTH3 hardware architecture, ultra-low-power design, sampling lifecycle, pinouts, RF protocol, and mechanical specifications.

---

## Low-Power Architecture

The emonTH2 achieved multi-year battery life on `2 × AA` cells using an ATmega328p and a constantly enabled `LTC3525` boost converter (`~60 µA` system sleep floor). The emonTH3 reduces sleep consumption dramatically—allowing even longer runtime from smaller **`2 × AAA`** cells—through four hardware and firmware techniques:

1. **TPS61291 Boost Converter with Bypass Mode (`U4`)**:
   - The `TPS61291` is controlled by the MCU via `REG_EN` (`PA00` → `EN/BYP`), with `VSEL` tied to `GND` at startup to select `3.3 V` output.
   - During deep sleep (`STANDBY`), the firmware pulls `REG_EN` LOW (`regDisable()`), placing `U4` into **Bypass mode**: the boost switching stage shuts down completely and `+BATT` passes straight through to `+3V3` at ultra-low quiescent current. The `ATSAML10E15A` stays in `STANDBY` RAM retention down to `1.62 V`.
   - On wakeup, `regEnable(true)` drives `REG_EN` HIGH and delays `128 µs` for the `3.3 V` rail to stabilize before driving the `RFM69W`, `HDC2010`, `DS18B20`, or CO₂ sensors.

2. **ATSAML10E15A Clock & Sleep Gating**:
   - Active core clock uses the internal `OSC16M` at `8 MHz` (`ONDEMAND = 1` in standby).
   - Low-power timers (`TC0`, `TC1`) and the `RTC` run from `OSCULP32K / 32` (`1.024 kHz`; `RTC` further prescaled `/256` to `4 Hz`).
   - Unused peripherals (`TRAM`, `FREQM`, `OPAMP`, `CCL`, `TRNG`, `PTC`, `DAC`, `EVSYS`) are clock-masked in `MCLK`, unused GPIO pins are configured as inputs with pull-down, and `SERCOM` blocks (`I2C`, `SPI`, `UART`) are disabled whenever idle.

3. **Switched External Sensor Power**:
   - **`DS18B20` 1-Wire (`PWR_EXT`, `PA04`)**: Powered only during boot discovery and during the `800 ms` 12-bit conversion/read window, then switched off.
   - **CO₂ Expansion (`EXT_EN`, `PA24`)**: Power-cyclable `SCD41` / `SCD43` modules are turned off between samples (default `600 s`), while the `STCC4` is placed in I²C sleep mode (`0x3650`) between reports.

4. **Optional External 5 V Power Path (`U7` + `D2`, DNP on `v1.3`)**:
   - Standard `v1.3` boards are built for battery operation with the 5-way screw terminal `J5` (`U7`, `D2`, `D3`, `J1`, and sense divider `R2`/`R14`/`R15` are marked `DNP`).
   - When populated, `5 V DC` applied to `J1` (`5V`) feeds the `AP2112K-3.3` LDO (`U7`), illuminates Red LED `D3`, and supplies `+BATT` through Schottky diode `D2` without backfeeding the `5 V` rail from the batteries (or backfeeding the `5 V` regulator when on battery), while `PA27` (`5V_EXT_SENSE`) monitors external `5 V` presence.

---

## Measurement & Transmission Cycle

At each `RTC` wake interval (`EVT_WAKE_TIMER`, default `55 s`), the firmware executes the following sequence (`src/emonTH.c`):

1. **Wake & Boost**: Wake from `STANDBY` and enable `TPS61291` boost mode (`128 µs` settle to `3.3 V`).
2. **Parallel Internal Sampling**:
   - Enable `SERCOM0` (`I2C` at `400 kHz`) and start an `HDC2010` single-shot T/RH conversion (`0x40`).
   - Simultaneously trigger a 10-bit `ADC` conversion of `+BATT` (`PA02` / `AIN0`, `INTVCC2` `3.3 V` reference, `250 kHz` ADC clock).
   - Sleep in `STANDBY` until both `HDC2010` `DRDY` (`PA25`) and `ADC` `RESRDY` interrupts fire; disable `I2C`.
3. **External Sensor Sampling**:
   - If a Sensirion `STCC4` is present (`0x64`): send internal T/RH compensation values from `HDC2010`, wake `STCC4`, perform single-shot CO₂ measurement (`~500 ms` sleep), read result, and return `STCC4` to sleep.
   - Read accumulated `pulseCnt` (counted asynchronously in `STANDBY` via `EIC` external interrupt channel 3 on `PA03` and debounced by `TC1`).
   - If external `DS18B20` sensors are enabled and detected: assert `PWR_EXT`, send Skip-ROM + Convert-T (`0xCC 0x44`), enter `STANDBY` for `800 ms` via `TC0`, read each sensor's scratchpad via Match-ROM (`0x55`) with CRC8 verification, and power off `PWR_EXT`.
4. **Data Transmission**:
   - **Serial** (if `c1`): Format JSON or Key:Value string and transmit via `DMAC` channel 0 (`IDLE` sleep while DMA completes).
   - **RFM69** (if `w1`): Enable `SERCOM1` (`SPI` at `4 MHz`), pack `PackedData_1Ext_t` (`14 B`) or `PackedData_4Ext_t` (`20 B`), perform CSMA RSSI check, transmit AES-128 encrypted LowPowerLabs packet, return `RFM69W` to retention sleep, and disable `SPI`.
5. **Startup LED Indication**: Flash Red `STAT` LED (`D1`) for `500 ms` on the first 5 transmissions only.
6. **Return to Sleep**: Disable `TPS61291` boost (`regDisable()` → Bypass mode) and re-enter `STANDBY` sleep until the next `RTC` event (or pulse / `SCD4x` interrupt).

---

## Hardware Architecture & Pin Mapping

### Microcontroller Peripheral Assignment (`ATSAML10E15A`)

| Peripheral | Firmware Alias | Description | Usage |
|---|---|---|---|
| `ADC` | — | 10-bit ADC (`250 kHz`, `INTVCC2` ref) | Battery voltage (`+BATT` on `PA02` / `AIN0`) |
| `DMAC` | — | DMA Controller (Channel 0) | Non-blocking UART TX |
| `EIC` | — | External Interrupt Controller | `EXTINT[3]` Pulse (`PA03`), `EXTINT[4]` `HDC2010` `DRDY` (`PA25`) |
| `PORT` | — | GPIO & Pull Control | Switches, LED, power enables, 1-Wire |
| `SERCOM0` | `SERCOM_I2CM` | I²C Host (`400 kHz`) | `HDC2010` (`0x40`) + CO₂ expansion (`J6`) |
| `SERCOM1` | `SERCOM_SPI` | SPI Host (`4 MHz`, Mode 0) | `RFM69W` radio module |
| `SERCOM2` | `SERCOM_UART` | UART (`115200 8N1`, Alt mux) | Configuration CLI & serial data output (`J7`) |
| `TC0` | `TIMER_LP` | 16-bit Timer (`1.024 kHz`) | Low-power sleep delays (`>= 75 ms`) & boot LED PWM |
| `TC1` | `TIMER_PULSE` | 16-bit Timer (`1.024 kHz`) | Pulse minimum period / debounce mask window |
| `TC2` | `TIMER_DELAY` | 16-bit Timer (`8 µs` res) | Microsecond & RFM69 CSMA timeout delays |
| `RTC` | — | 16-bit Real-Time Counter (`4 Hz`) | Main report wakeup & `SCD4x` sample cadence |

### MCU Pinout (`board_def.h` & Schematic)

| Logical Pin | Signal Name | Function |
|---|---|---|
| `PA00` | `REG_EN` | `TPS61291` boost enable / bypass control |
| `PA01` | *(Unused)* | Input with internal pull-down |
| `PA02` | `+BATT` (`AIN0`) | Battery voltage ADC input |
| `PA03` | `PULSE` | Screw terminal `P` pulse input (`EIC` `EXTINT[3]`) |
| `PA04` | `PWR_EXT` | Switched `3.3 V` power for 1-Wire `DS18B20` (`J5` pin 1) |
| `PA05` | `ONEWIRE` | 1-Wire data bus (`J5` pin 2, `4.7 kΩ` pull-up `R6` to `PWR_EXT`) |
| `PA06` | `NODE_ID0` | DIP switch `SW1` bit 0 (active LOW with internal pull-up) |
| `PA07` | `NODE_ID1` | DIP switch `SW1` bit 1 (active LOW with internal pull-up) |
| `PA08` | `UART_TX` | `SERCOM2` PAD0 → `J7` pin 2 (`Tx`) |
| `PA09` | `UART_RX` | `SERCOM2` PAD1 → `J7` pin 3 (`Rx`, `R11` `100 kΩ` pull-up footprint `DNP`) |
| `PA10` | *(Unused)* | Unconnected on `v1.3` |
| `PA11` | `GPIO0` | `BOOT` pushbutton (`SW2`, active LOW) |
| `PA14` | `LED` | Red `STAT` LED `D1` (active HIGH via `1 kΩ` `R7`) |
| `PA15` | `RFM_IRQ` | `RFM69W` `DIO0` interrupt (`1 kΩ` `R9`; `470 kΩ` `R3` `DNP`) |
| `PA16` | `MOSI` | `SERCOM1` SPI MOSI → `RFM69W` |
| `PA17` | `~SS` | `SERCOM1` SPI chip select → `RFM69W` |
| `PA18` | `MISO` | `SERCOM1` SPI MISO → `RFM69W` |
| `PA19` | `SCK` | `SERCOM1` SPI SCK → `RFM69W` |
| `PA22` | `I2C_SDA` | `SERCOM0` I²C SDA (`4.7 kΩ` `R4`) → `HDC2010` & `J6` |
| `PA23` | `I2C_SCL` | `SERCOM0` I²C SCL (`4.7 kΩ` `R5`) → `HDC2010` & `J6` |
| `PA24` | `EXT_EN` | I²C expansion enable (`1 kΩ` `R1`; `470 kΩ` `R8` `DNP`) → `J6` pin 1 |
| `PA25` | `HDC_DRDY` | `HDC2010` `DRDY/INT` (`EIC` `EXTINT[4]`) |
| `PA27` | `5V_EXT_SENSE` | External `5 V` presence sense |
| `PA30` | `SWDCLK` | ARM SWD clock (`J2` pin 4) |
| `PA31` | `SWDIO` | ARM SWD data (`J2` pin 2) |

### Test Points & Unpopulated Headers

- **`TP1`**: `+3V3` regulated/bypass rail (`V_+` pad)
- **`TP2`**: `GND` (`⏚` pad)
- **`TP3`**: `+BATT` battery voltage (`V_B` pad)
- **`J2`** *(DNP)*: 10-pin `1.27 mm` ARM SWD debug/programming footprint (`VTref`, `SWDIO`, `GND`, `SWDCLK`, `RESET`)
- **`J3`** *(DNP)*: 3-pin `2.54 mm` battery header (`GND`, `+BATT`, `+BATT`)

---

## RFM69 Radio & Packet Format

The `RFM69W` radio (with `L2 = 15 nH`, `C5 = 10 pF` matching network to the `ANT-433-HETH` helical antenna) is configured by `src/periph_rfm69.c` for LowPowerLabs interoperability:

- **Modulation**: FSK, no shaping (`DataModul = 0x00`)
- **Bitrate**: `55,555 bps`
- **Frequency Deviation**: `±50 kHz`
- **Sync Word**: `0x2D` followed by Network Group (`210` = `0xD2`)
- **Carrier Frequency**: `433.92 MHz` default (`x0`) or `433.00 MHz` (`x1`)
- **Encryption**: Hardware AES-128 enabled with OEM default key `89txbe4p8aik5kt3`
- **LPL Frame Header**: `[Length, Target=5 (emonBase/Pi), Source=NodeID, CTL=0x00]` followed by payload bytes and hardware CRC-16

### Packed Binary Structures (`src/emonTH.h`)

**`PackedData_1Ext_t` (14 bytes, used when `e0` or `e1`):**

| Offset | Size | Field | Encoding |
|---|---|---|---|
| `0` | 2 B | `tempInternal` | `int16_t`, `T(°C) × 10` |
| `2` | 2 B | `tempExternal` | `int16_t`, `T(°C) × 100` (`(raw * 6) + (raw >> 2)`) |
| `4` | 2 B | `humidityInternal` | `uint16_t`, `RH(%) × 10` |
| `6` | 2 B | `battery` | `uint16_t`, `V × 100` (`(adc * 3226) / 10000`) |
| `8` | 4 B | `pulse` | `uint32_t`, raw pulse count |
| `12` | 2 B | `co2` | `uint16_t`, CO₂ ppm (`0` if absent) |

**`PackedData_4Ext_t` (20 bytes, used when `e4`):**

Same fields, with `tempExternal[4]` occupying bytes `2..9` (`4 × int16_t`), shifting `humidityInternal` to offset `10`, `battery` to `12`, `pulse` to `14`, and `co2` to `18`.

### External Temperature Sentinel Values

Raw `DS18B20` readings (`1/16 °C` fixed point) map to the following OpenEnergyMonitor sentinel values after scaling (`0.01 °C` in RF packets, `0.1 °C` on serial):

| Condition | Raw (`1/16 °C`) | RF Value (`× 0.01 °C`) | Meaning |
|---|---|---|---|
| Unused / not fitted | `4800` | `30000` (`300.00 °C`) | Slot unused or no sensor found |
| Out of range | `4832` | `30200` (`302.00 °C`) | Reading outside `-55 °C .. +125 °C` |
| Sensor failed | `4864` | `30400` (`304.00 °C`) | Missing presence, bad CRC8, or spurious `85 °C` power-on reset value |

---

## Schematic & Mechanical Dimensions

- **PCB Dimensions (`v1.3`)**: `76.5 mm × 79.0 mm`
- **Mounting Holes**:
  - `H1–H4`: `3.2 mm` (`M3`) on `68.5 mm` horizontal × `45.0 mm` / `29.0 mm` vertical grid
  - `H5`: `2.7 mm` (`M2.5`) center-lower mounting hole
- **Enclosure**: Camden Boss `CBRS01VBK` (`86 × 86 × 25.5 mm`, vented room sensor enclosure)
- **Source Files**: See [emonTH3-schematic.pdf](../emonTH3-schematic.pdf), [emonTH3-floorplan.pdf](../emonTH3-floorplan.pdf), and the KiCad 9 design files in [`emonth3/`](../).

![emonTH3 Schematic](img/emonth3_schematic.png)
