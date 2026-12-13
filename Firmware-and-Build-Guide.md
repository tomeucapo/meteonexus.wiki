# Firmware & Build Guide

The repository contains two independent CMake AVR projects that share common drivers in `src/common/`:
1. **Master Firmware (`src/CMakeLists.txt`):** Sources in `src/weatherstation/` + `src/common/`.
2. **LoRa Remote Firmware (`src/lora_remote/CMakeLists.txt`):** Sources in `src/lora_remote/main.c` + `src/common/`.

## Prerequisites

Install CMake and the AVR GCC toolchain on Linux / WSL:

```sh
sudo apt update
sudo apt install cmake gcc-avr binutils-avr avr-libc avrdude
```

## Building the Master Firmware

From the root of the repository:

```sh
cmake -S src -B src/build
cmake --build src/build
```

Outputs:
* `src/build/firmware.elf`
* `src/build/firmware.hex`

### Memory Footprint (Master)
Measured with `avr-size` on the current build:
* **Flash (`text`+`data`):** ~26.6 KB / 32 KB (~81 %)
* **SRAM (`data`+`bss`):** ~1486 B / 2048 B (~72.6 %) — includes the 1024-byte SSD1306 framebuffer (`ssd1306_buffer`). All strings, font tables (`font5x7`), and the twelve 24×24 weather forecast icons (`forecast_icons`) are stored in Flash (`PROGMEM`) so they consume **0 bytes of SRAM**. The linker does not enforce the SRAM limit, so keep an eye on the `avr-size` output when adding features.

## Building the LoRa Remote Firmware

```sh
cmake -S src/lora_remote -B src/lora_remote/build
cmake --build src/lora_remote/build
```

Outputs:
* `src/lora_remote/build/firmware_remote.elf`
* `src/lora_remote/build/firmware_remote.hex`

Because the remote firmware reads the `PD5`–`PD7` DIP switch at startup, **the same `firmware_remote.hex` binary works for all remote nodes (`1`–`8`)**.

### Optional Compile-Time Flags (Remote)

* **UART Diagnostics (`-DLORA_DEBUG_UART=ON`):** Enables 9600 8N1 debug output on `PD1/TXD` showing boot node ID, BME280 readings, battery voltage in mV, and SX127x SPI/TX status:
  ```sh
  cmake -S src/lora_remote -B src/lora_remote/build_debug -DLORA_DEBUG_UART=ON
  cmake --build src/lora_remote/build_debug
  ```
* **Base Node ID (`-DLORA_NODE_ID=<1..8>`):** Useful if a board does not have the DIP switch populated:
  ```sh
  cmake -S src/lora_remote -B src/lora_remote/build_node2 -DLORA_NODE_ID=2
  cmake --build src/lora_remote/build_node2
  ```
* **Switched battery divider (`-DVIN_DIVIDER_SWITCHED=ON`):** Optional low-power variant — the bottom end of the VIN divider goes to GPIO `PC1` instead of GND and is only driven during the ADC reading, cutting the divider's continuous ~12 µA draw. **Requires rewiring** that divider node to `PC1`; off by default.

## Cooperative Scheduler & Watchdog (Master)

`main.c` runs a small cooperative scheduler (`scheduler.c`, task list in
`task.c`) refreshed by Timer0 at 1 ms. Current tasks (`src/weatherstation/task.c`):

| Task | Period | Role |
| :--- | :---: | :--- |
| `task_serial` | 5 ms | UART CLI; strictly **byte-budgeted** per call so a noisy RX line cannot starve the rest |
| `task_anemo` | 50 ms | Wind speed from the Timer1 input-capture period |
| `task_button`, `task_mcp_led` | 50 / 100 ms | OLED view button (debounced) and MCP23017 LED mirroring |
| `task_rain_rate` | 250 ms | Rainfall rate (mm/h) from tip deltas |
| `lora_task` | 100 ms | LoRa RX polling and node-link expiry (180 s) |
| `display_update_if_idle` | 1000 ms | SSD1306 refresh when the OLED is idle |
| `task_sensors` | 2000 ms | DS18B20 conversion (non-blocking start/read) and indoor BME280 |
| `task_log` | 60000 ms | Per-node EEPROM records + predictor sample (see [LoRa Protocol & Datalogger](LoRa-Protocol-and-Datalogger)) |

**Watchdog safety net:** an 8-second watchdog (`WDTO_8S`) is enabled after
boot; the main loop kicks it every iteration (long tasks such as the EEPROM
dump kick it internally too). If a task ever blocks forever, the MCU resets
instead of staying dead. The scheduler records which task was running and
for how long in `.noinit` memory, so after a watchdog reset the UART banner
reports where it hung:

```text
RESET=WATCHDOG
LAST_TASK=serial STALL_MS=8123
```

(`LAST_TASK=NONE` if the main loop was not inside any task, e.g. interrupts
starving it.) The `TEST WDT` serial command deliberately blocks the serial
task to verify this report end-to-end (see [Serial CLI & OLED Views](Serial-CLI-and-OLED-Views)).

### Robustness fixes (all-sensors-connected operation)

* **SPI vs. 1-Wire on `PB2` (`SS`):** external DS18B20 cable noise can pull
  `SS` low and drop the SPI peripheral out of master mode. `spi_transfer()`
  now detects the lost master bit, re-arms it and is bounded by a transfer
  timeout (returns `0xFF` instead of hanging forever); the DS18B20 driver
  always leaves `PB2` as a driven-high output before re-enabling SPI.
* **I²C bus recovery:** `twi_bus_recover()` runs at boot (and on bus errors)
  because I²C slaves may power up after the MCU and leave SDA/SCL stuck.

## Remote Node Low-Power Refinements

* **`sx127x_sleep()` is now verified:** it goes through standby, requests
  LoRa sleep, reads `OP_MODE` back and falls back to FSK sleep on units that
  ignore the first request (some RFM95W samples otherwise sat in standby at
  ~1.6 mA). Wake-up contract: `sx127x_send()`/`sx127x_set_rx()` restart from
  standby; `sx127x_poll_rx()` assumes the radio is already awake.
* The radio is put to sleep **immediately after init** (it otherwise idles in
  continuous RX at ~11 mA during the initial inter-node stagger).
* `DIO0` (`PD4`) and `MISO` (`PB4`) get internal pull-ups while the module
  sleeps, so their floating inputs don't burn shoot-through current.
* The BME280 is explicitly put back to sleep after each forced conversion.
* **Switched battery divider** (`-DVIN_DIVIDER_SWITCHED=ON`, see above):
  `PC1` gates the divider's GND end; the firmware waits ~10 ms after
  enabling it (RC of the 100 nF on `PC0`) before converting, then leaves
  `PC1` in high impedance. With `-DLORA_DEBUG_UART=ON`, the loop also prints
  `OP_MODE` after sleep (`000` = sleeping, `001` = standby, `101` = RX).

## Flashing & AVR Fuses

Both projects provide a `flash` target configured for `avrdude` (`dragon_isp`):

```sh
cmake --build src/build --target flash
cmake --build src/lora_remote/build --target flash
```

### Recommended Fuses for 8 MHz Operation (`F_CPU = 8000000UL`)
* **8 MHz External Crystal (Remote Board `Y1`):**
  * `LFUSE = 0xFF` (`CKDIV8` unprogrammed, full-swing/low-power crystal oscillator)
  * `HFUSE = 0xD9`
  * `EFUSE = 0xFF` (or `0xFD` for 2.7 V BOD)
* **8 MHz Internal RC Oscillator:**
  * `LFUSE = 0xE2` (`CKDIV8` unprogrammed)
