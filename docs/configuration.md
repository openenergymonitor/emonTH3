# Configuration

Settings can be configured over the `115200 8N1` UART interface (`J7`) during the 5-second startup window and saved to non-volatile memory (`NVM`).

## Connecting via Serial (`J7`)

Connect a `3.3 V` FTDI / USB-to-UART programmer to the 6-pin header **`J7`** (bottom-right of PCB, aligning `GND` with `⏚` at the top):

| `J7` Pin | Label | Connect To |
|---|---|---|
| 1 (Bottom) | — | Unconnected (`NC`) |
| 2 | `Tx` | Programmer `RX` |
| 3 | `Rx` | Programmer `TX` |
| 4 | — | Unconnected (`VCC` not connected) |
| 5 | — | Unconnected (`NC`) |
| 6 (Top) | `⏚` | Programmer `GND` |

```{note}
Keep `2 × AAA` batteries installed while configuring, as `J7` leaves `VCC` disconnected.
```

Open a serial terminal at **115200 baud, 8N1** (CR or LF line ending).

## Entering Configuration Mode

At power-on or after pressing **`RESET`** (`SW3`), the emonTH3 prints its board/firmware banner and pulses the `STAT` LED for **5 seconds**. Press **any key** within those 5 seconds to enter configuration mode (`STAT` LED turns solid ON).

## Serial Commands

| Command | Description | Arguments |
|---|---|---|
| `?` | Show help text | None |
| `a <a> [t]` | Configure CO₂ sensor | `a`: altitude in metres (`0` default)<br>`t`: optional `SCD4x` interval in seconds (`>= reportTime`, default `600`) |
| `c<n>` | Enable UART data output | `0`: OFF (default), `1`: ON |
| `d<n>` | Set report period (s) | `5..16384` (must not exceed CO₂ sample interval; default `55`) |
| `e<n>` | External `DS18B20` sensor slots | `0`, `1` (default), or `4` |
| `f` | Exit configuration and continue boot | None |
| `j<n>` | Serial output format | `0`: Key:Value, `1`: JSON (default) |
| `l` / `lh` | List settings | `l`: Key/Value, `lh`: human-readable |
| `m <x> [<y> <z>]` | Configure pulse counting | `x`: `0` OFF (default), `1` ON<br>`y`: `n` no pull, `d` pull-down, `u` pull-up<br>`z`: debounce period in ms (`0..255`, default `25`) |
| `n<n>` | Set base Node ID | `1..60` (default `27`; DIP switches add `0..3`) |
| `p<n>` | Set RF transmit power | `1..31` (`-17 dBm` to `+13 dBm`; default `31`) |
| `r` / `rs` | Restore settings | `r`: factory defaults, `rs`: last saved `NVM` |
| `s` | Save settings to `NVM` | None |
| `v` | Print board and firmware info | None |
| `w<n>` | Enable RFM69 radio | `0`: OFF, `1`: ON (default) |
| `x<n>` | Set `433 MHz` frequency | `0`: `433.92 MHz` (default), `1`: `433.00 MHz` |

```{note}
Always run **`s`** before exiting (**`f`**) to persist changes across resets.
```

## Default Settings

- **Node ID**: Base `27` (`27–30` with `SW1` DIP switches) | **Network Group**: `210`
- **Report Period**: `55 s` | **External Sensors**: `1` (`e1`) | **Pulse**: OFF (`m 0`)
- **Radio**: ON (`w1`), `433.92 MHz` (`x0`), LowPowerLabs AES-128, power `31` (`+13 dBm`)
- **Serial Output**: OFF (`c0`), JSON (`j1`) | **CO₂**: `0 m` altitude, `600 s` `SCD4x` interval

## Data Output

### Wireless RF Payload (`RFM69` LowPowerLabs)

Transmitted in little-endian binary format (`14 bytes` for `e0`/`e1`; `20 bytes` for `e4` with four `tempExternal` slots):

| Order | Field | Type | Scale | Unit |
|---|---|---|---|---|
| 1 | `tempInternal` | `int16_t` (`h`) | `0.1` | `°C` |
| 2 | `tempExternal` (×1 or ×4) | `int16_t` (`h`) | `0.01` | `°C` |
| 3 | `humidityInternal` | `uint16_t` (`h`) | `0.1` | `%RH` |
| 4 | `battery` | `uint16_t` (`h`) | `0.01` | `V` |
| 5 | `pulse` | `uint32_t` (`L`) | `1` | `p` |
| 6 | `co2` | `uint16_t` (`h`) | `1` | `ppm` |

### Serial Output (`c1`)

JSON (`j1`, default):

```json
{"temp":21.5,"tempex1":19.8,"humidity":52.4,"batt":3.012,"pulse":42,"co2":580}
```

Key:Value (`j0`):

```text
temp:21.5,tempex1:19.8,humidity:52.4,batt:3.012,pulse:42,co2:580
```
