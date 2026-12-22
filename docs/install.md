# Install

Data from the emonTH3 is transmitted via wireless RF (`433.92 MHz`, LowPowerLabs format) to an emonPi / emonHP base-station for logging, processing, and graphing in Emoncms.

With `2 × AAA` batteries fitted and a matching `emonhub.conf` decoder on your emonPi / emonHP, the emonTH3 starts reporting automatically every **55 seconds**.

![emonTH3 PCB](img/emonth3.png)

## Standard Setup

### 1. Power Up

- Insert **2 × AAA** batteries into the onboard battery holder (`BT1`), observing `+` and `-` polarity.

```{warning}
Never connect `5 V` to either of the `3V3` terminals on `J5`, as this will damage the microcontroller, radio, and sensors.
```

### 2. Indicator LED (`STAT`)

- **Startup (5 s)**: Smoothly pulses for 5 seconds at power-on/reset while waiting for serial configuration.
- **Configuration mode**: Solid **ON**.
- **Normal operation**: Flashes once (`500 ms`) for the **first 5 transmissions**, then stays **OFF** to save battery.
- **Bootloader / hardware fault**: Blinks rapidly (in bootloader mode, or continuously if the radio or `HDC2010` sensor fails to initialize).

### 3. Enclosure & Airflow

The PCB fits the vented **Camden Boss CBRS01VBK** room sensor enclosure (`86 × 86 × 25.5 mm`). Orient the board so the `HDC2010` sensor has clear airflow through the vents (`-- VENT -->` on the floorplan) and mount away from direct sunlight or heat sources.

### 4. EmonHub & Emoncms Setup

Run **Admin > Full Update** on your emonPi / emonHP to install the latest emonTH3 `emonhub.conf` decoders and `433.92 MHz` support.

```{note}
**Difference from emonTH2:** The emonTH3 packet adds a `co2` field and scales `external temperature` and `battery` to `0.01` (instead of `0.1`).
```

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
The emonTH3 reports every **55 s** by default. When creating Feeds in Emoncms, select a **60 s** feed interval. See [Log Locally](../emoncms/intro-rpi.md) and [Remote Logging](../emoncms/intro-remote.md).
```

#### Frequency

The emonTH3 transmits on **433.92 MHz** (`LowPowerLabs` format, compatible with emonPi2, emonPi3, and emonHP). Older `433.00 MHz` receivers need `freqBand = 49` in the `[[SPI]]` section of `emonhub.conf`:

```ini
[[SPI]]
    Type = EmonHubRFM69LPLInterfacer
    [[[init_settings]]]
        nodeid = 5
        networkID = 210
        resetPin = 24     # remove line if hardware is emonBase RFM69 SPI
        selPin = 16       # remove line or change to selPin = 26 if hardware is emonBase RFM69 SPI
        freqBand = 49     # 49 = 433.92 MHz (change to 43 = 433.00 MHz for legacy)
    [[[runtimesettings]]]
        pubchannels = ToEmonCMS,
```

Run **Admin > Full Update** to pull in `433.92 MHz` support. Note that switching a receiver from `433.00 MHz` to `433.92 MHz` stops it receiving older emonTH2 units unless they are updated to `433.92 MHz` firmware (or the emonTH3 is switched to `433.00 MHz` via `x1`).

---

## Changing the Node ID

### DIP Switches (`SW1`)

The 2-way DIP switch (`ID0`, `ID1`) is read at boot and adds `0–3` to the base Node ID (default base `27`):

| `ID0` (Switch 1) | `ID1` (Switch 2) | Resulting Node ID |
|---|---|---|
| OFF | OFF | `27` |
| ON | OFF | `28` |
| OFF | ON | `29` |
| ON (factory pos) | ON (factory pos) | `30` |

Press `RESET` (`SW3`) or power-cycle after changing DIP switches. For more than 4 units, set a custom base Node ID (`1–60`) via serial (`n<id>`).

---

## Screw Terminal Pinout (`J5`)

Listed from **top to bottom** on the left edge of the PCB:

| Pin | Label | Function |
|---|---|---|
| 1 (Top) | `3V3` | **Switched** `3.3 V` power (`PWR_EXT`) for `DS18B20` sensor(s) only |
| 2 | `1W` | 1-Wire data bus (onboard `4.7 kΩ` pull-up fitted) |
| 3 | `⏚` | Ground (`GND`) |
| 4 | `P` | Digital pulse input (`PULSE`) |
| 5 (Bottom) | `3V3` | **Continuous** `3.3 V` supply (e.g. for optical pulse sensor) |

---

## Add: External Temperature Sensor(s) (`DS18B20`)

Connect up to 4 `DS18B20` sensors in parallel to the top three terminals of `J5`:

- **Red (`VCC`)**: Pin 1 — `3V3` (top switched terminal, to save battery during sleep)
- **White / Yellow (`DATA`)**: Pin 2 — `1W` (no external pull-up needed)
- **Black (`GND`)**: Pin 3 — `⏚`

By default the firmware expects 1 external sensor (`e1`). To use 4 sensors without recompiling, connect via serial ([Configuration](configuration.md)), enter `e4` then `s` to save, and switch `emonhub.conf` to the 4-sensor decoder above. Use `e0` to disable 1-Wire scanning. Unused slots report `300.00 °C` (`302.00 °C` = out of range, `304.00 °C` = sensor error).

---

## Add: External Pulse Sensor

```{important}
Pulse counting is **disabled by default** on emonTH3. Enable it via serial configuration (`m 1 <pull> <period>`) and save with `s`.
```

### Optical LED Pulse Sensor

Remove the RJ45 plug, strip the outer sheath, and wire to `J5`:

- **Red (`VCC`)**: Pin 5 — `3V3` (bottom continuous `3.3 V` terminal)
- **Black (`GND`)**: Pin 3 — `⏚`
- **Blue (`PULSE`)**: Pin 4 — `P`

Enable via serial with internal pull-down and `25 ms` debounce:

```text
m 1 d 25
s
```

### Wired / Reed-Switch / S0 Pulse Input

Choose the pull mode in `m 1 <pull> <period_ms>` to match your sensor:

- **`u` (pull-up)**: Volt-free contact / reed switch / S0 output wired between `P` and `⏚` (`GND`).
- **`d` (pull-down)**: Active-high pulse output or contact wired between `3V3` (Pin 5) and `P` (Pin 4).
- **`n` (no pull)**: External pull resistor fitted.

If a mechanical reed switch double-counts, increase `<period_ms>` (`0–255`) or fit a `0.1 µF` capacitor across the switch. Use Emoncms's **`wh_accumulator`** input process to track cumulative pulse totals across battery changes.

---

## Add: Optional CO₂ Sensor (`J6`)

Plug a supported Sensirion CO₂ add-on board into the 5-pin I²C header `J6` (`SDA`, `SCL`, `3V3`, `⏚`, `EN`):

- **Sensirion `SEK-STCC4`** (`0x64`) — recommended for battery operation; uses `HDC2010` T/RH compensation and sleeps between samples (~`20 s` startup reconditioning).
- **Sensirion `SCD40` / `SCD41` / `SCD43`** (`0x62`) — `SCD41`/`SCD43` power-cycle every `600 s` by default; `SCD40` runs continuously (high power draw).

```{important}
Orient the CO₂ add-on board **upwards towards the helical antenna**, away from the `HDC2010` sensor below `J6`.
```

Sensors are auto-detected at boot. Set altitude compensation (metres) if needed via serial (`a <altitude_m>` then `s`).
