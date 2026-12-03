# Configuration

- Battery operation (`2 × AAA`) is standard (with an optional `DNP` footprint for `5 V DC` via `J1`).
- Transmits readings from internal temperature & humidity (`HDC2010`), optional external `DS18B20` temperature(s), battery voltage, pulse count, and optional CO₂ readings (`STCC4` / `SCD4x`).
- All runtime settings are configured via the UART serial interface (`J7`) at startup and persisted in non-volatile Data Flash (`NVM`).

---

## Connecting via Serial (`J7`)

Connect a `3.3 V` FTDI / USB-to-UART adapter to the 6-pin serial header **`J7`** (located at the bottom-right corner of the PCB; align `GND` on the programmer with `⏚` at the top of `J7`):

| `J7` Pin | Silkscreen | Signal | Connect To |
|---|---|---|---|
| 1 (Bottom, square pad) | — | `NC` | Unused |
| 2 | `Tx` | `PA08` (UART TX) | Adapter `RX` (`RXD`) |
| 3 | `Rx` | `PA09` (UART RX) | Adapter `TX` (`TXD`) |
| 4 | — | `NC` | Unused (`VCC` not connected) |
| 5 | — | `NC` | Unused |
| 6 (Top) | `⏚` | `GND` | Adapter `GND` |

```{note}
**Power while configuring:** `J7` intentionally leaves `VCC` unconnected so the USB adapter does not conflict with the battery rail. Keep `2 × AAA` batteries installed when using the serial console.
```

Open a serial terminal (such as `minicom`, `picocom`, `screen`, or PlatformIO / Arduino Serial Monitor) with:

- **Baud rate**: `115200`
- **Format**: `8N1` (8 data bits, no parity, 1 stop bit)
- **Line ending**: `CR` or `LF` (Newline / Both NL & CR)

---

## Entering Configuration Mode

At power-on or after pressing the **`RESET`** button (`SW3`), the emonTH3 prints its startup banner (board type, 128-bit unique serial ID, last reset cause, firmware version, and git build info) and pulses the `STAT` LED (`D1`) for **5 seconds**:

```text
==== emonTH3 ====

> Board:
  - emonTH3
  - Serial:     ...
  - Last reset: Power on cold reset
> Firmware:
  - Version:    ...
  - Build:      ...

> Press any key within 5 seconds to enter configuration.
4....3....2....1....
```

Press **any key** within the 5-second window to enter configuration mode (`STAT` LED turns solid ON). If no key is pressed within 5 seconds, the emonTH3 finishes initializing its radio and sensors and begins normal low-power operation.

```{note}
Unlike the emonTH2 (which required `+++`), emonTH3 enters configuration mode on **any** received character during the 5-second boot window. Configuration is only accessible during this startup window; press `RESET` (`SW3`) to re-enter it.
```

---

## Serial Command Reference

| Command | Description | Arguments & Valid Values |
|---|---|---|
| `?` | Show command help text | None |
| `a <a> [t]` | Configure CO₂ sensors (`STCC4` / `SCD4x`) | `a`: altitude above sea level in metres (`0–65535`, default `0`)<br>`t`: optional `SCD4x` sample interval in seconds (`>= reportTime` and `<= 65535`, default `600`) |
| `c<n>` | Enable/disable runtime UART data output | `0`: OFF (default), `1`: ON |
| `d<n>` | Set data acquisition / report period | `n`: seconds (`5..16384`, must not exceed CO₂ sample interval; default `55`) |
| `e<n>` | Set max number of external `DS18B20` sensors | `0`, `1` (default), or `4` |
| `f` | Exit configuration mode, lock settings, and continue boot | None |
| `j<n>` | Select serial data output format | `0`: Key:Value, `1`: JSON (default) |
| `l` | List current settings (Key:Value format + save status) | None |
| `lh` | List current settings (human-readable format + save status) | None |
| `m <x> [<y> <z>]` | Configure pulse counting | `x`: `0` OFF (default), `1` ON<br>`y` (when `x=1`): `n` no pull, `d` pull-down, `u` pull-up<br>`z` (when `x=1`): minimum pulse period in ms (`0..255`, default `25`) |
| `n<n>` | Set base RF Node ID | `n`: `1..60` (default `27`; DIP switches add `0..3` at boot) |
| `p<n>` | Set RFM69 transmit power level | `n`: `1..31` corresponding to `-17 dBm` to `+13 dBm` (default `31` = `+13 dBm`) |
| `r` | Restore factory default settings (in RAM until `s` is run) | None |
| `rs` | Restore last saved settings from `NVM` | None |
| `s` | Save current settings to `NVM` (Data Flash) | None |
| `v` | Print board and firmware version information | None |
| `w<n>` | Enable/disable RFM69 wireless transmission | `0`: OFF, `1`: ON (default) |
| `x<n>` | Set `433 MHz` frequency variant | `0`: `433.92 MHz` (default), `1`: `433.00 MHz` |

### Detailed Command Notes

- **Saving Changes (`s`)**: Changes made in configuration mode take effect for the current boot, **but are lost on reset or power loss unless you run `s`**. Running `l` or `lh` shows whether there are unsaved changes (`There are unsaved changes. Command "s" to save.`), and exiting with `f` prints a reminder if changes were not saved.
- **Node ID & DIP Switches (`n<n>`)**: Setting `n<id>` sets the **base** Node ID (`1..60`, default `27`). At boot, the 2-way DIP switch (`SW1`, `ID0`/`ID1`) adds `0`, `1`, `2`, or `3` to this base value (`OFF/OFF = +0`, `ON/OFF = +1`, `OFF/ON = +2`, `ON/ON = +3`).
- **Report Period vs. CO₂ Sample Interval (`d<n>` and `a <a> <t>`)**:
  - The report interval `d<n>` can be set from `5 s` to `16384 s` (default `55 s`).
  - The firmware enforces `reportTime <= scd4x_period` (`600 s` default). If you want a report period longer than `600 s`, increase the CO₂ sample interval first with `a <alt> <t>`.
- **Pulse Counting (`m <x> [<y> <z>]`)**:
  - To disable: `m 0`
  - To enable with internal pull-down and `25 ms` debounce (e.g. optical pulse sensor or active-high pulse): `m 1 d 25`
  - To enable with internal pull-up and `25 ms` debounce (e.g. reed switch or volt-free S0 contact to `GND`): `m 1 u 25`
  - To enable with no internal pull (external pull resistor fitted): `m 1 n 25`
- **RF Transmit Power (`p<n>`)**:
  - Accepts `1..31` (`PA0` output level = `n - 18 dBm`, from `-17 dBm` at `p1` up to `+13 dBm` at `p31`).
  - Lowering transmit power (for example `p25` = `+7 dBm`) reduces peak RF transmit current and extends battery life when the emonTH3 is close to the emonPi / emonBase.
- **433 MHz Frequency (`x<n>`)**:
  - `x0` selects `433.92 MHz` (default, standard for emonPi2, emonPi3, and LowPowerLabs receivers).
  - `x1` selects `433.00 MHz` for compatibility with older `433.00 MHz` installations.
- **Serial vs. Wireless Output (`c<n>`, `w<n>`, `j<n>`)**:
  - Default is wireless only (`w1`, `c0`).
  - Enable serial output only: `w0` then `c1`.
  - Enable both wireless and serial output: `w1` then `c1`.
  - When `c1` is set, UART RX is disabled after boot to avoid standby power draw; UART TX outputs each sample via DMA in either JSON (`j1`, default) or Key:Value (`j0`) format.

---

## Default Settings Summary

| Setting | Default Value |
|---|---|
| Base Node ID | `27` (resulting ID `27–30` depending on `SW1` DIP switches) |
| Network Group | `210` (fixed in firmware) |
| Report Period | `55 s` |
| Radio Mode | `RFM69` ON (`w1`), Serial OFF (`c0`) |
| Radio Format & Encryption | LowPowerLabs, AES-128 enabled (default OEM key) |
| Radio Frequency | `433.92 MHz` (`x0`) |
| Radio Power | `31` (`+13 dBm`) |
| External `DS18B20` Slots | `1` (`e1`) |
| Pulse Counting | OFF (`m 0`; pull-down, `25 ms` mask when configured) |
| Serial Output Format | JSON (`j1`) |
| CO₂ Altitude / SCD4x Period | `0 m` / `600 s` |

---

## Data Output Formats

### Wireless RF Payload (`RFM69` LowPowerLabs)

The RF payload is packed in little-endian binary format. Two payload sizes exist depending on `e<n>`:

**Standard payload (`e0` or `e1` — 14 bytes):**

| Order | Field | C Type | `emonhub.conf` Code | Scale | Unit | Notes |
|---|---|---|---|---|---|---|
| 1 | `tempInternal` | `int16_t` | `h` | `0.1` | `°C` | Internal `HDC2010` temperature |
| 2 | `tempExternal` | `int16_t` | `h` | `0.01` | `°C` | External `DS18B20` (`300.00` = unused, `302.00` = out of range, `304.00` = failed) |
| 3 | `humidityInternal` | `uint16_t` | `h` | `0.1` | `%RH` | Internal `HDC2010` relative humidity |
| 4 | `battery` | `uint16_t` | `h` | `0.01` | `V` | Battery terminal voltage |
| 5 | `pulse` | `uint32_t` | `L` | `1` | `p` | Accumulated pulse count since boot |
| 6 | `co2` | `uint16_t` | `h` | `1` | `ppm` | CO₂ concentration (`0` if no CO₂ sensor fitted) |

**4-sensor payload (`e4` — 20 bytes):**

Identical to the standard payload, except field 2 is expanded to four consecutive `int16_t` (`h`) values (`tempExternal[0..3]`), each scaled by `0.01` (`°C`).

### Serial Output (`c1`)

When UART logging is enabled (`c1`), each measurement prints a line over `115200 8N1` UART containing:

- `temp` — Internal temperature (`°C`, 1 decimal place)
- `tempex1` .. `tempex4` — External `DS18B20` temperature(s) (`°C`, 1 decimal place; **omitted** for unused slots)
- `humidity` — Relative humidity (`%`, 1 decimal place)
- `batt` — Battery voltage (`V`)
- `pulse` — Accumulated pulse count
- `co2` — CO₂ concentration (`ppm`)

**JSON format (`j1`, default):**

```json
{"temp":21.5,"tempex1":19.8,"humidity":52.4,"batt":3.012,"pulse":42,"co2":580}
```

**Key:Value format (`j0`, compatible with EmonHub Serial Interfacer):**

```text
temp:21.5,tempex1:19.8,humidity:52.4,batt:3.012,pulse:42,co2:580
```
