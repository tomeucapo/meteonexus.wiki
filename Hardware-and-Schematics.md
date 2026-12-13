# Hardware & Schematics

<p align="center">
  <img src="https://raw.githubusercontent.com/tomeucapo/atmega328weatherstation/main/images/base_station.jpeg" alt="Base station" width="380">
  <img src="https://raw.githubusercontent.com/tomeucapo/atmega328weatherstation/main/images/remote_node.jpeg" alt="LoRa remote node" width="380">
</p>

## 1. Master Station (`schematic/anemometre.kicad_sch`)

The master board runs an **ATmega328P at 8 MHz** powered via USB (5 V) with an onboard FT232 USB-to-serial bridge and an optocoupled pulse input capable of handling 24 V industrial anemometers.

### Master Pinout

| ATmega328P Pin | Signal / Function | Notes |
| :--- | :--- | :--- |
| `PB0` (`ICP1`) | Anemometer pulse input | Timer1 Input Capture; optocoupled input |
| `PB1` (`PCINT1`) | Rain gauge input | Normally closed (NC) reed switch, 100 ms software debounce |
| `PB2` (`SS`) | DS18B20 1-Wire data | Requires 4.7 kΩ pull-up to VCC; SPI is paused during 1-Wire reads |
| `PB3` / `PB4` / `PB5` | SPI `MOSI` / `MISO` / `SCK` | Connected to local SX127x LoRa module |
| `PC4` / `PC5` | I²C `SDA` / `SCL` | 100 kHz TWI bus shared by 4 peripherals |
| `PD0` / `PD1` | UART `RXD` / `TXD` | 9600 8N1 connected to onboard FT232 USB-serial |
| `PD3` | LoRa `DIO0` | SX127x interrupt/status pin |
| `PD4` | LoRa `RESET` | SX127x hardware reset |
| `PD5` | LoRa `NSS` (`CS`) | SX127x SPI chip-select (keep pulled up so ISP does not select radio) |
| `PD6` | Status LED | Blinks at 1 Hz (500 ms toggle via Timer0) |

### Shared I²C Bus (`PC4`/`PC5`, 100 kHz)

| I²C Address | Device | Role |
| :--- | :--- | :--- |
| `0x20` | **MCP23017** | 16-bit I/O expander (`GPA7` = view button with pull-up, `GPA0..6` & `GPB0..7` = outputs/LEDs) |
| `0x3C` | **SSD1306** | 128×64 monochrome OLED display |
| `0x54` | **24LC64 / 24AA515** | I²C EEPROM for circular datalogger |
| `0x76` | **BME280** | Indoor temperature, relative humidity, and barometric pressure |

> **Note on SPI & 1-Wire (`PB2`):** Because `PB2` is the hardware SPI `/SS` pin on the ATmega328P, if `PB2` is driven low while configured as an input, the AVR SPI peripheral switches from Master to Slave mode. The firmware automatically disables SPI (`spi_disable()`) before communicating with the DS18B20 on `PB2` and re-enables SPI Master mode afterward.

---

## 2. LoRa Remote Node (`schematic/lora_bme280_remote/lora_bme280_remote.kicad_sch`)

The remote node is a low-power, battery-operated board built around:
* **MCU:** ATmega328P-P running at **3.3 V / 8 MHz**
* **Regulator:** **MCP1700-3302E/TT** 3.3 V LDO (quiescent current ~1.6 µA) with **AO3401A** P-MOSFET reverse-polarity protection on `VIN` (3.7–6 V)
* **Sensor:** **BME280** (`0x76`) on I²C (`PC4`/`PC5`), operated in *forced mode* (sleeps between samples)
* **Radio:** **RFM95W-868S2** (SX1276) mounted on two 1×8 2.0 mm headers (`J6` = pins 1–8, `J7` = pins 9–16)

### Remote Pinout

| ATmega328P Pin | Signal / Function | Notes |
| :--- | :--- | :--- |
| `PB0` | `TX_ACTIV` LED | Lights up during LoRa packet transmission |
| `PB1` | `STATUS` LED | Stays on during boot until BME280 & SX127x initialize; blinks on error |
| `PB3` / `PB4` / `PB5` | SPI `MOSI` / `MISO` / `SCK` | RFM95W SPI bus |
| `PC0` (`ADC0`) | Battery voltage sense | Connected to `VIN` via 330 kΩ / 10 kΩ divider + 100 nF capacitor |
| `PC1` (`ADC1`) | Expansion / divider gate | Free by default; in the optional switched-divider variant (`-DVIN_DIVIDER_SWITCHED=ON`) it gates the battery divider's GND end — see below |
| `PC2`..`PC3` (`ADC2..3`) | Expansion header `J13` | Free analog/digital inputs |
| `PC4` / `PC5` | I²C `SDA` / `SCL` | BME280 sensor (`0x76`) and `J12` I²C header |
| `PD1` (`TXD`) | Debug UART output | Optional 9600 8N1 diagnostics (`-DLORA_DEBUG_UART=ON`) on `J10` |
| `PD2` | RFM95W `NSS` (`CS`) | 10 kΩ pull-up to +3.3 V for ISP isolation |
| `PD3` | RFM95W `RESET` | 10 kΩ pull-up to +3.3 V |
| `PD4` | RFM95W `DIO0` | LoRa `TxDone` signal |
| `PD5` / `PD6` / `PD7` | **Node ID DIP Switch** | 3-bit hardware node ID selector (`1`–`8`), active-low to `GND` |

### Node ID Configuration via DIP Switch (`PD5`..`PD7`)

Connect a 3-position DIP switch or 2×3 jumper block between `PD5`, `PD6`, `PD7` and `GND` (**no external pull-up resistors needed**):

| `PD7` (bit 2) | `PD6` (bit 1) | `PD5` (bit 0) | Node ID | Initial TX Offset |
| :---: | :---: | :---: | :---: | :---: |
| OFF (open) | OFF (open) | OFF (open) | **1** | 0 s |
| OFF (open) | OFF (open) | **ON (`GND`)** | **2** | 32 s |
| OFF (open) | **ON (`GND`)** | OFF (open) | **3** | 16 s |
| OFF (open) | **ON (`GND`)** | **ON (`GND`)** | **4** | 24 s |
| **ON (`GND`)** | OFF (open) | OFF (open) | **5** | 32 s |
| **ON (`GND`)** | OFF (open) | **ON (`GND`)** | **6** | 40 s |
| **ON (`GND`)** | **ON (`GND`)** | OFF (open) | **7** | 48 s |
| **ON (`GND`)** | **ON (`GND`)** | **ON (`GND`)** | **8** | 56 s |

**Zero-current sleep design:** At boot, `read_node_id()` in `src/lora_remote/main.c` enables the internal pull-ups on `PD5..PD7` for 10 µs, reads `PIND`, and immediately **disables the internal pull-ups on any pin shorted to `GND`**. Open pins stay pulled up internally to +3.3 V, and closed pins stay tied to `GND` by the switch with **0 µA leakage current** during `SLEEP_MODE_PWR_DOWN`.

### Battery Voltage Divider (`PC0` / `ADC0`)

<p align="center">
  <img src="images/battery_divider.svg" alt="Battery Voltage Divider Schematic (R8 330k, R7 10k, C3 100nF to PC0/ADC0)" width="620">
</p>

$$\text{VIN (mV)} = \frac{\text{ADC} \times 3300 \times (330 + 10)}{1023 \times 10}$$

> **Optional switched divider:** the divider draws `VIN / 340 kΩ` (~12 µA at
> 4.2 V) continuously. If the bottom end (junction of the 10 kΩ resistor and
> GND) is wired to **`PC1`** instead of GND and the firmware is built with
> `-DVIN_DIVIDER_SWITCHED=ON`, the MCU drives `PC1` low only during the ADC
> reading (waiting ~10 ms for the 100 nF on `PC0` to settle) and leaves it in
> high impedance the rest of the time, cutting that drain entirely. Default
> builds keep the classic hardwired-to-GND divider shown above.

## 3. PDF Schematics

* **[Master Station (`schematic/anemometre.pdf`)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/anemometre.pdf)**
* **[IO Expansion (`schematic/IOExtension/IOExtension/IOExtension.pdf`)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/IOExtension/IOExtension/IOExtension.pdf)**
* **[Local LoRa + BME280 (`schematic/lora_bme280_local/lora_bme280_local/lora_bme280_local.pdf`)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/lora_bme280_local/lora_bme280_local/lora_bme280_local.pdf)**
* **[Remote LoRa + BME280 (`schematic/lora_bme280_remote/lora_bme280_remote.pdf`)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/lora_bme280_remote/lora_bme280_remote.pdf)**
