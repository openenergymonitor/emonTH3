# Install

Data from the emonTH3 is transmitted via wireless RF (`433.92 MHz` default, LowPowerLabs format) to an emonPi / emonHP web-connected base-station for logging, processing, and graphing in Emoncms.

With `2 × AAA` batteries fitted and a matching `emonhub.conf` node decoder configured on your emonPi / emonHP he emonTH3 begins reporting automatically every **55 seconds**.

![emonTH3 PCB](img/emonth3.png)

## Standard Setup

### 1. Power Up

- Insert **2 × AAA** batteries into the onboard battery holder (`BT1`), observing the `+` and `-` polarity markings.

```{warning}
Never connect `5 V` to either of the `3V3` terminals on `J5`, as this will damage the microcontroller, radio, and sensors.
```

### 2. Indicator LED (`STAT`)

The onboard Red `STAT` LED (`D1`) provides visual feedback at boot and during initial transmissions:

- **Startup configuration window (5 s)**: Smoothly pulses (breathes) for 5 seconds immediately after power-on or reset while waiting for serial configuration input.
- **Configuration mode**: Remains **solid ON** while inside the serial configuration menu.
- **Normal operation**: Flashes once (`500 ms`) for each of the **first 5 transmissions** to confirm the node is running, then stays **OFF** to conserve battery life.
- **Bootloader mode**: Blinks rapidly when entered by holding the `BOOT` button (`SW2`) during power-on or reset.
- **Hardware fault**: Blinks rapidly indefinitely (`100 ms` toggle) if the `RFM69` radio or `HDC2010` sensor fails to initialize at startup.

### 3. Enclosure & Airflow

The emonTH3 PCB (`76.5 × 79.0 mm`) fits the vented **Camden Boss CBRS01VBK** room sensor enclosure (`86 × 86 × 25.5 mm`). Ensure the PCB is oriented so the `HDC2010` sensor has unobstructed airflow through the enclosure vents (indicated by the `-- VENT -->` marking on the PCB floorplan) and avoid mounting the enclosure above heat sources or in direct sunlight.

### 4. EmonHub & Emoncms Setup

On your emonPi / emonBase, ensure `emonhub.conf` includes a node decoder matching the emonTH3's Node ID.

```{note}
**Important difference from emonTH2:** The emonTH3 packet adds a `co2` field at the end and scales both `external temperature` and `battery` to `0.01` (instead of `0.1`). Make sure you use the emonTH3 decoder below rather than an emonTH2 decoder.
```

**Note: after running Admin > Full Update on the emonPi / emonTH the emonHub node decoder for the emonTH3 should be automatically installed.**

**Default decoder (0 or 1 external temperature sensor, e.g. Node ID 30):**

```ini
[[30]]
    nodename = emonth3_30
    [[[rx]]]
        names = temperature, external temperature, humidity, battery, pulsecount, co2
        datacodes = h, h, h, h, L, h
        scales = 0.1, 0.01, 0.1, 0.01, 1, 1
        units = C, C, %, V, p, ppm
```

**Four external temperature sensors decoder (when configured with `e4`):**

```ini
[[27]]
    nodename = emonth3_27
    [[[rx]]]
        names = temperature, external temperature1, external temperature2, external temperature3, external temperature4, humidity, battery, pulsecount, co2
        datacodes = h, h, h, h, h, h, h, L, h
        scales = 0.1, 0.01, 0.01, 0.01, 0.01, 0.1, 0.01, 1, 1
        units = C, C, C, C, C, %, V, p, ppm
```

```{note}
The emonTH3 transmits every **55 seconds** by default (configurable via `d<n>`). When creating Feeds in Emoncms, select a **60 s** feed interval (or an interval matching your configured report period). See [Log Locally](../emoncms/intro-rpi.md) and [Remote Logging](../emoncms/intro-remote.md) for Emoncms setup details.
```

#### Frequency 

The emonTH3 transmits on **433.92 MHz** using the **LowPowerLabs** RFM69 format (compatible with emonPi2, emonPi3 and emonHP). We were previously using `433.0Mhz` which is out of band for ISM.

The emonHub configuration on the receiver will need to be updated to receive on `433.92Mhz`, by adding `freqBand = 49` to the `[[SPI]]` section. See example:

```
    [[SPI]]
        Type = EmonHubRFM69LPLInterfacer
        [[[init_settings]]]
            nodeid = 5
            networkID = 210
            resetPin = 24     # remove line if hardware is emonBase RFM69 SPI
            selPin = 16       # remove line or change to selPin = 26 if hardware is emonBase RFM69 SPI
            freqBand = 49    # 49 = 433.92 MHz (new frequency) change to 43 = 433 MHz for legacy
        [[[runtimesettings]]]
            pubchannels = ToEmonCMS,
```
Run Admin > Full update to pull in the latest emonHub changes that support 433.92Mhz

Changing from `433.0Mhz` to `433.92Mhz` will result in older emonTH2 units running the factory firmware being unable to communicate with the emonPi / emonBase. We have emonTH2 firmware available that will work on `433.92Mhz`. 

---

## Changing the emonTH3 Node ID

### DIP Switch Configuration (`SW1`)

The 2-position DIP switch (`SW1`, labelled `ID0` and `ID1`) is read at power-on / reset and adds `0–3` to the configured **base Node ID** (default base ID: `27`):

| `ID0` (Switch 1) | `ID1` (Switch 2) | Offset | Resulting Node ID (Base = 27) |
|------------------|------------------|--------|-------------------------------|
| OFF              | OFF              | +0     | `27`                          |
| ON               | OFF              | +1     | `28`                          |
| OFF              | ON               | +2     | `29`                          |
| ON (factory pos) | ON (factory pos) | +3     | `30`                          |

```{note}
Wait to change DIP switches while powered off, or press the `RESET` button (`SW3`) after changing them — the switches are only sampled at boot.
```

### Serial Configuration

If you are using more than 4 emonTH3 units (or want a custom Node ID between `1` and `60`), change the base Node ID via the serial configuration menu using the `n<id>` command and save with `s`. The DIP switches still add `0–3` to whatever base Node ID you set.

---

## Screw Terminal Pinout

The 5-way `3.5 mm` screw terminal block (`J5`) on the left edge of the PCB provides all external sensor and pulse connections (listed from **top to bottom**):

| Pin | Silkscreen Label | Signal | Function |
|-----|------------------|--------|----------|
| 1 (Top) | `3V3` | `PWR_EXT` (`PA04`) | **Switched** `3.3 V` power for external `DS18B20` sensor(s) only |
| 2 | `1W` | `ONEWIRE` (`PA05`) | 1-Wire data bus (includes onboard `4.7 kΩ` pull-up to `PWR_EXT`) |
| 3 | `⏚` | `GND` | Ground |
| 4 | `P` | `PULSE` (`PA03`) | Digital pulse counting input |
| 5 (Bottom) | `3V3` | `+3V3` | **Continuous** regulated `3.3 V` supply (e.g. for optical pulse sensor) |

*(Note: A 6th `5V` silkscreen marking appears below `J5` for the optional `DNP` 6-way terminal `J1` footprint.)*

---

## Add: External Temperature Sensor(s) (`DS18B20`)

The emonTH3 natively supports **0, 1, or 4** external `DS18B20` 1-Wire temperature sensors without requiring any firmware modification or recompilation.

### Wiring

Connect the `DS18B20` sensor(s) to the top three terminals of `J5`:

- **Red (`VCC`)**: Pin 1 — `3V3` (top terminal, switched `PWR_EXT` rail)
- **White / Yellow (`DATA`)**: Pin 2 — `1W` (no external pull-up resistor needed; `R6` `4.7 kΩ` is fitted on-board)
- **Black (`GND`)**: Pin 3 — `⏚` (`GND`)

```{tip}
Always connect `DS18B20` power to the **top** `3V3` terminal (`PWR_EXT`), not the lower continuous `3V3` terminal. The firmware turns `PWR_EXT` on only during sensor discovery and `750 ms` 12-bit conversions, keeping sleep current near zero.
```

### Single vs. Multiple Sensors (`e0`, `e1`, `e4`)

- By default, the firmware is set to **`e1`** (1 external sensor slot). If no `DS18B20` is detected at startup, the slot reports the unused sentinel value (`300.00 °C`).
- To use **up to 4 external `DS18B20` sensors**:
  1. Connect the additional `DS18B20` sensors in parallel to `3V3` (top), `1W`, and `⏚`.
  2. Connect via serial (see [Configuration](configuration.md)), run `e4` followed by `s` to save, then `f` (or reset).
  3. Update `emonhub.conf` to the 4-external-sensor decoder shown above (`external temperature1` through `external temperature4`).
- To disable external 1-Wire scanning completely (e.g. if no probe is fitted), set `e0` and save with `s`.

```{note}
If an external sensor is configured but fails a CRC check, loses presence, or reads outside `-55 °C` to `+125 °C`, the firmware reports sentinel values of `304.00 °C` (sensor failed) or `302.00 °C` (out of range). Unused slots report `300.00 °C`.
```

---

## Add: External Pulse Sensor

The emonTH3 includes an interrupt-driven pulse counter on terminal `P` (`PA03`) that continues counting pulses while the microcontroller is in deep `STANDBY` sleep.

```{important}
Unlike the emonTH2, pulse counting is **disabled by default** on the emonTH3. You must enable it via the serial configuration command `m 1 <pull> <period>` and save with `s`.
```

### Optical LED Pulse Sensor Wiring

Remove the RJ45 plug from the OpenEnergyMonitor Optical LED Pulse Sensor and strip back the outer sheath to expose the three wires, then connect to `J5`:

- **Red (`VCC`)**: Pin 5 — `3V3` (lower continuous `3.3 V` terminal)
- **Black (`GND`)**: Pin 3 — `⏚` (`GND`)
- **Blue (`PULSE`)**: Pin 4 — `P`

Enable pulse counting in serial configuration with pull-down enabled and a `25 ms` minimum pulse period:

```text
m 1 d 25
s
```

### Wired / Reed-Switch / S0 Pulse Output

The `P` input supports three internal pull configurations via `m 1 <y> <z>`:

- **`u` (Internal pull-up)**: Connect a volt-free contact, reed switch, or S0 output between `P` (`SO+`) and `⏚` (`SO-`) with no external resistor required.
- **`d` (Internal pull-down)**: Use for active-high pulse outputs or contacts wired between continuous `3V3` (Pin 5) and `P` (Pin 4).
- **`n` (No internal pull)**: Use when your external circuit already provides its own pull-up or pull-down resistor.

The third argument `<z>` (`0–255 ms`) sets the hardware pulse mask window (`TC1`) to suppress contact bounce on mechanical or reed switches. If a reed switch still double-counts, increase `<z>` or fit a `0.1 µF` capacitor across the switch contacts.

### Emoncms Input Processing

To track cumulative pulse totals across battery changes or resets, use the **`wh_accumulator`** input process in Emoncms, which detects resets to zero and continues accumulating from the last recorded total.

---

## Add: Optional CO₂ Sensor (`J6`)

The emonTH3 includes a 5-pin `2.54 mm` I²C expansion header (`J6`) for plugging in a Sensirion CO₂ add-on board:

| Pin (Left → Right) | Silkscreen | Signal | Function |
|---|---|---|---|
| 5 | `SDA` | `I2C_SDA` (`PA22`) | I²C data (`4.7 kΩ` pull-up to `+3V3`) |
| 4 | `SCL` | `I2C_SCL` (`PA23`) | I²C clock (`4.7 kΩ` pull-up to `+3V3`) |
| 3 | `3V3` | `+3V3` | `3.3 V` supply |
| 2 | `⏚` | `GND` | Ground |
| 1 | `EN` | `EXT_EN` (`PA24`) | Switched enable signal (via `1 kΩ` `R1`) |

### Supported CO₂ Sensors

- **Sensirion `SEK-STCC4`** (`I2C` address `0x64`) — recommended for battery operation:
  - Auto-detected at boot; performs an automatic ~`20–22 s` reconditioning cycle on power-up.
  - Uses live temperature and relative humidity readings from the onboard `HDC2010` for compensation before each measurement, then enters low-power sleep between reports.
- **Sensirion `SCD40` / `SCD41` / `SCD43`** (`I2C` address `0x62`):
  - Auto-detected at boot.
  - `SCD41` and `SCD43` are power-cycled via `EN` (`EXT_EN`) and sampled on the configurable `scd4x_period` (default `600 s` / 10 minutes) to preserve battery life.
  - `SCD40` does not support power-cycled single-shot operation and remains powered continuously in periodic mode (recommended only when externally powered).

```{important}
**Board Orientation:** When fitting the CO₂ add-on board into `J6`, orient the CO₂ module **upwards towards the helical antenna** (`AE1`), away from the `HDC2010` sensor below `J6`.
```

If your installation is significantly above sea level, configure altitude compensation (in metres) via serial configuration:

```text
a <altitude_m> [scd4x_interval_s]
s
```
