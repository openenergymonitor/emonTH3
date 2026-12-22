# Firmware

See the [emonTH firmware repo](https://github.com/openenergymonitor/emonTH-fw).

To upload pre-built firmware over UART, follow the instructions in the [bootloader repository](https://github.com/openenergymonitor/bootloader_uart_saml10/) using a `3.3 V` [USB to UART programmer](https://shop.openenergymonitor.com/programmer-usb-to-serial-uart/).

## Entering Bootloader Mode

1. Connect your USB-to-UART programmer to the 6-pin header `J7` (aligning `GND` with `⏚` at the top of `J7`). Keep `2 × AAA` batteries fitted, as `VCC` on `J7` is not connected.
2. Hold **`BOOT`** (`SW2`) while powering on the board (or while pressing and releasing **`RESET`** `SW3`).
3. Release **`BOOT`** — the **`STAT`** LED blinks rapidly to confirm bootloader mode.
