# Meteonexus Wiki

Welcome to the documentation wiki for the **Meteonexus Weather Station** — an 8 MHz AVR-based meteorological station with local wind, rain, temperature, humidity, and barometric pressure sensors, an SSD1306 OLED display with weather-icon forecasting, I²C EEPROM datalogging, a watchdog-supervised cooperative scheduler, and battery-powered **SX127x (RFM95W) LoRa remote sensor nodes**. A Python collector in `tools/` streams every measurement to **Telegraf → InfluxDB → Grafana** over the master's USB-serial port (see [Metrics: Telegraf & InfluxDB](Metrics-Telegraf-and-InfluxDB)).

<p align="center">
  <img src="https://raw.githubusercontent.com/tomeucapo/atmega328weatherstation/main/images/all_system.jpg" alt="Complete ATmega328P weather station system running" width="700">
</p>

## System Architecture

```text
+-------------------------------------------------------------------------+
|                        MASTER STATION (ATmega328P @ 8 MHz)              |
|                                                                         |
|  [Anemometer] ---> PB0 (ICP1 Timer1 Input Capture)                      |
|  [Rain Gauge] ---> PB1 (PCINT1, 100 ms debounce)                        |
|  [DS18B20]    ---> PB2 (1-Wire exterior temperature)                    |
|                                                                         |
|  I2C Bus (PC4=SDA, PC5=SCL @ 100 kHz):                                  |
|    +-- 0x20 MCP23017 (GPIO expansion: LEDs + GPA7 view button)          |
|    +-- 0x3C SSD1306  (128x64 OLED: 5 views + 24x24 forecast icons)      |
|    +-- 0x54 EEPROM   (24LC64 / 24AA515 circular datalogger)             |
|    +-- 0x76 BME280   (Indoor temperature, humidity, pressure)           |
|                                                                         |
|  SPI Bus (PB3/PB4/PB5 + PD5=CS, PD4=RST, PD3=DIO0):                     |
|    +-- SX1276/78 (RFM95W 868 MHz LoRa receiver) <---+                   |
|                                                     |                   |
|  UART (PD0/PD1 @ 9600 8N1 via FT232 USB):           | LoRa 868 MHz      |
|    +-- Interactive CLI (`HELP`, `GET ...`, `DUMP`)  | SF9 / BW125 / CRC |
+-----------------------------------------------------|-------------------+
                                                      |
+-----------------------------------------------------v-------------------+
|  HOST (Raspberry Pi / PC): tools/weatherstation_telegraf.py            |
|    Polls the CLI over USB-serial -> InfluxDB Line Protocol on stdout   |
|    -> Telegraf (inputs.execd) -> InfluxDB -> Grafana                    |
+-------------------------------------------------------------------------+
                                                      |
+-----------------------------------------------------|-------------------+
|                  LORA REMOTE NODES 1..8 (ATmega328P @ 3.3 V / 8 MHz)    |
|                                                                         |
|  +--- BME280 (0x76, forced mode) ---> Temp, Humidity, Pressure          |
|  +--- Battery Divider (330k/10k on PC0/ADC0) ---> VIN in mV             |
|  +--- DIP Switch (PD5..PD7 to GND) ---> Node ID (1..8)                  |
|  +--- Watchdog Power-Down Sleep (~64 s TX cycle)                        |
+-------------------------------------------------------------------------+
```

## Wiki Sections

1. **[Hardware & Schematics](Hardware-and-Schematics)** — Pinouts, I²C/SPI buses, level shifting, battery voltage divider, DIP switch node ID wiring, and links to all KiCad PDF schematics.
2. **[Firmware & Build Guide](Firmware-and-Build-Guide)** — Building the Master and Remote targets with CMake and `avr-gcc`, UART diagnostics, fuse bits, and `PROGMEM`/SRAM optimization.
3. **[Serial CLI & OLED Views](Serial-CLI-and-OLED-Views)** — Complete serial command table, OLED screens, and the 12 Zambretti-style weather forecast states and icons.
4. **[LoRa Protocol & Datalogger](LoRa-Protocol-and-Datalogger)** — The 17-byte LoRa v3 binary packet specification, CRC-16/CCITT, multi-node collision avoidance, and the multi-node EEPROM log record structure.
5. **[Metrics: Telegraf & InfluxDB](Metrics-Telegraf-and-InfluxDB)** — The Python collector in `tools/`: configuration (INI/environment/CLI), `execd` vs `exec` integration, measurement/field reference, and troubleshooting.

## Quick Links

* [PCBWay Project Page](https://www.pcbway.com/project/shareproject/Anemometer_with_ATMega128P_fbefd825.html)
* [Master Schematic (PDF)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/anemometre.pdf)
* [IOExtension Schematic (PDF)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/IOExtension/IOExtension/IOExtension.pdf)
* [Local LoRa/BME280 Schematic (PDF)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/lora_bme280_local/lora_bme280_local/lora_bme280_local.pdf)
* [Remote LoRa/BME280 Schematic (PDF)](https://github.com/tomeucapo/atmega328weatherstation/blob/main/schematic/lora_bme280_remote/lora_bme280_remote.pdf)
