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
* **Flash (`Program`):** ~25.0 KB / 32 KB (~76.3 %)
* **SRAM (`Data`):** 1475 B / 2048 B (72.0 %) — includes the 1024-byte SSD1306 framebuffer (`ssd1306_buffer`). All strings, font tables (`font5x7`), and the twelve 24×24 weather forecast icons (`forecast_icons`) are stored in Flash (`PROGMEM`) so they consume **0 bytes of SRAM**.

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
