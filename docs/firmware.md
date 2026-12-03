# Firmware

The emonTH3 firmware is a bare-metal C17 application targeting the Microchip **ATSAML10E15A** (Arm Cortex-M23) microcontroller. Unlike the Arduino-based emonTH2 firmware, emonTH3 uses a unified firmware image where radio frequency (`433.92 MHz` / `433.00 MHz`), serial logging, external `DS18B20` sensor count, and pulse counting are all configured at runtime over UART and stored in non-volatile memory (`NVM`).

## Available Firmware

Pre-built binaries are located in the [`emonth3/firmware/bin/`](../firmware/bin) directory and on the [OpenEnergyMonitor/emonTH3-fw](https://github.com/openenergymonitor/emonTH3-fw) GitHub releases page:

- `emonTH-<version>-<git-rev>.bin` — Raw binary for UART serial bootloader uploads
- `emonTH-<version>-<git-rev>.hex` — Intel HEX image for SWD programmers
- `emonTH-<version>-<git-rev>.elf` — ELF image with debug symbols (used with `arm-none-eabi-addr2line` and SWD debuggers)

Firmware version numbering follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`). Build metadata (git commit, compiler version, build timestamp) is embedded in the binary and printed at boot or via the `v` serial command.

```{note}
**Unified Radio Format:** emonTH3 transmits exclusively in the **LowPowerLabs** (`RFM69`) packet format with AES-128 encryption. There are no separate JeeLib Classic or JeeLib Native firmware builds. Use `x0` (`433.92 MHz`, default) for emonPi2 / emonPi3 / LowPowerLabs receivers, or `x1` (`433.00 MHz`) for older `433.00 MHz` receivers.
```

---

## Updating Firmware via Serial Bootloader (UART)

Every emonTH3 is factory-programmed with a `1 KB` UART serial bootloader ([bootloader_uart_saml10](https://github.com/openenergymonitor/bootloader_uart_saml10/)) located at `0x00000000–0x000003FF`, with the application starting at `0x00000400`. No external SWD debugger is required for normal firmware updates.

### 1. Connect the USB-to-UART Programmer

Connect a `3.3 V` logic-level USB-to-UART adapter (such as the standard 6-pin OpenEnergyMonitor / FTDI programmer) to the 6-pin header `J7` (bottom-right of PCB, aligning `GND` on the programmer with `⏚` at the top of `J7`):

| `J7` Pin | Silkscreen | Programmer Connection |
|---|---|---|
| 1 (Bottom, square pad) | — | *(Unconnected / NC)* |
| 2 | `Tx` | Programmer `RX` (`RXD`) |
| 3 | `Rx` | Programmer `TX` (`TXD`) |
| 4 | — | *(Unconnected / NC — `VCC` not connected)* |
| 5 | — | *(Unconnected / NC)* |
| 6 (Top) | `⏚` | Programmer `GND` |

```{important}
`J7` intentionally leaves the `VCC` pin unconnected so a USB programmer does not conflict with the battery/boost rail. Keep `2 × AAA` batteries installed (or an external supply fitted) while updating firmware.
```

### 2. Enter Bootloader Mode

1. Press and hold the **`BOOT`** tactile button (`SW2`, next to `J7`).
2. While holding `BOOT`, power on the emonTH3 (or press and release the **`RESET`** button `SW3` at the bottom edge of the PCB).
3. Release `BOOT`. The **`STAT`** LED (`D1`) will **blink rapidly** to confirm the device is waiting in the serial bootloader.

### 3. Upload the Binary

- **From an emonPi / emonBase**: Connect the USB-to-UART cable to the emonPi / emonBase and use the firmware upload tool at `Setup > Admin > Update > Firmware` (select the detected serial port, e.g. `ttyUSB0`, and the emonTH3 `.bin` image).
- **From a PC / command line**: Follow the upload script instructions in the [openenergymonitor/bootloader_uart_saml10](https://github.com/openenergymonitor/bootloader_uart_saml10/) repository using the `.bin` file.

---

## Compiling from Source

### Prerequisites

Compiling the firmware requires the **GNU Arm Embedded Toolchain** (`arm-none-eabi-gcc`) and **Python 3** (used by the build metadata scripts).

On Debian / Ubuntu:

```bash
sudo apt-get install gcc-arm-none-eabi python3
```

Verify the compiler is on your `PATH`:

```bash
arm-none-eabi-gcc --version
```

If your toolchain is installed outside `PATH`, set `TC_PATH` in `emonth3/firmware/Makefile` (for example `TC_PATH = /opt/arm-gnu-toolchain/bin/`).

### Build Commands

```bash
cd emonth3/firmware
make -j
```

The build produces `build/emonTH.elf`, `build/emonTH.hex`, and `build/emonTH.bin`, prints section memory usage via `arm-none-eabi-size`, and copies versioned outputs into `bin/`:

- `bin/emonTH-<nearest-tag>-<git-describe>.elf`
- `bin/emonTH-<nearest-tag>-<git-describe>.hex`
- `bin/emonTH-<nearest-tag>-<git-describe>.bin`

To remove build artifacts and generated binaries:

```bash
make clean
```

### Helper Scripts (`scripts/`)

A Python virtual environment can be created in `scripts/` if needed:

```bash
cd emonth3/firmware/scripts
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
```

- `build_info.py`: Generates `src/emonTH_build_info.c` at build time with git revision, compiler version, build timestamp, host, and release tag.
- `version_info.py`: Formats the output binary filename from git tags and commit hash.
- `elf_size.sh`: Runs `elf-size-analyze` on `build/emonTH.elf` for per-function flash/RAM breakdown.
- `led_pulse.py`: Generates the `ledIntensity[]` PWM lookup table used for the 5-second startup breathing LED effect.

---

## SWD Programming & Debugging (`J2`, Unpopulated)

For bare-chip recovery, flashing the bootloader itself, or hardware debugging, a standard **10-pin 1.27 mm ARM Cortex-M SWD** SMD footprint (`J2`, `DNP` by default) is provided near the bottom of the PCB:

- Bootloader images and fuse protection hex files are included in `emonth3/firmware/assets/`:
  - `assets/saml10BL.hex` — UART serial bootloader
  - `assets/saml10_bootprot_1k.hex` — `BOOTPROT` fuse setting protecting the `1 KB` bootloader region
- **Runtime Assertions**: Firmware assertions (`EMONTH_ASSERT(cond)`) halt into a breakpoint and record the program counter in `g_assert_info`. With an SWD debugger attached, you can resolve the exact file and line number using:

```bash
arm-none-eabi-addr2line -e build/emonTH.elf <PC_ADDRESS>
```

---

## Code Architecture & Porting

- **No compile-time feature flags**: All sensor, radio, pulse, and serial options are configured at runtime through the serial CLI and stored in Data Flash (`NVM`).
- **Board definition**: Pin mappings, SERCOM assignments, and timer definitions live in `src/board_def.h` and `src/board_def.c`.
- **Hardware abstraction**: Top-level application logic in `src/emonTH.c` interacts solely through `driver_<PERIPHERAL>.h` (`ADC`, `CLK`, `DMAC`, `EIC`, `NVM`, `PORT`, `RTC`, `SAML`, `SERCOM`, `TIME`) and `periph_*.h` drivers (`HDC2010`, `DS18B20`, `SensirionCO2`, `rfm69`).
- **Code style**: A `.clang-format` configuration and `install-hooks.sh` pre-commit hook are provided for contributors.
