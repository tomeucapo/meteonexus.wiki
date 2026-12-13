# LoRa Protocol & Datalogger

## 1. LoRa Radio Configuration (`src/common/sx127x.c`)

Both the master and remote nodes configure the SX1276/78 (RFM95W / Ra-02) transceiver with identical physical parameters:

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Frequency (`SX127X_FREQ_HZ`)** | `868000000UL` (868 MHz) | Configurable for 433 MHz modules |
| **Spreading Factor (SF)** | `SF9` | Balanced range and airtime (~185 ms for 17 B) |
| **Bandwidth (BW)** | `125 kHz` | Standard LoRa narrowband |
| **Coding Rate (CR)** | `4/5` | Explicit header + hardware payload CRC enabled |
| **Sync Word** | `0x12` | Private LoRa network sync word |
| **TX Power** | `~14 dBm` (`PA_BOOST`) | Low battery drain during ~185 ms TX burst |

---

## 2. LoRa Binary Frame v3 (`src/common/lora_proto.h`)

Packets are **17 bytes**, packed, little-endian (`lora_weather_t`):

| Offset | Field | Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `magic0` | `uint8_t` | 1 B | `'W'` (`0x57`) |
| `1` | `magic1` | `uint8_t` | 1 B | `'X'` (`0x58`) |
| `2` | `type` | `uint8_t` | 1 B | `1` (`LORA_TYPE_WEATHER`) |
| `3` | `version` | `uint8_t` | 1 B | `3` (`LORA_VERSION`) |
| `4` | `node_id` | `uint8_t` | 1 B | Node identifier (`1`..`8` via DIP switch, up to `255` in protocol) |
| `5..6` | `seq` | `uint16_t` | 2 B | Monotonic packet sequence number |
| `7..8` | `temp_x10` | `int16_t` | 2 B | Temperature in $0.1^\circ\text{C}$ (e.g. `215` = $21.5^\circ\text{C}$) |
| `9..10` | `hum_x10` | `uint16_t` | 2 B | Relative humidity in $0.1\%\text{RH}$ (e.g. `542` = $54.2\%$) |
| `11..12` | `press_hpa` | `uint16_t` | 2 B | Barometric pressure in $\text{hPa}$ (e.g. `1013`) |
| `13..14` | `battery_mv` | `uint16_t` | 2 B | Remote `VIN` battery voltage in $\text{mV}$ (e.g. `4120` = $4.12\text{ V}$) |
| `15..16` | `crc` | `uint16_t` | 2 B | **CRC-16/CCITT** (`poly=0x1021`, `init=0xFFFF`) over bytes `0..14` |

### Backward Compatibility
`lora_parse_weather()` transparently accepts:
* **v3 (17 B):** Full support (`node_id` + `battery_mv`).
* **v2 (17 B):** `node_id` supported; `battery_mv` reported as `0` (`NO_DATA`).
* **v1 (14 B):** Legacy single-node frame mapped to `node_id = 1`.

---

## 3. Multi-Node Timing & Channel Capacity

* Each remote node sleeps for **8 watchdog cycles × 8 s = ~64 s** between transmissions.
* At boot, nodes with `node_id > 1` apply an initial stagger (`sleep_8s()` slots) to separate transmissions after a simultaneous power-up.
* Because the ATmega328P internal 128 kHz watchdog oscillator has natural chip-to-chip drift, long-term channel access behaves as **Pure ALOHA** with a vulnerability window of $2 \times 0.185\text{ s} = 0.37\text{ s}$ per $64\text{ s}$ period:
  * **2 nodes:** ~0.6 % collision probability
  * **4 nodes:** ~1.7 % collision probability
  * **8 nodes:** ~4.0 % collision probability
* The master station only marks a node offline (`EXTn_LINK=NO`) after **`LORA_TIMEOUT_MS = 180000` (180 s)** without a valid frame (~3 transmission periods).

---

## 4. I²C EEPROM Datalogger — Multi-Node (`src/weatherstation/datalogger.c`)

The master logs **24-byte records** to the external I²C EEPROM (`0x54`,
24LC64/24AA515 circular buffer, magic `0x5A16`) — **one record per node**:
node `0` is the master itself (its local sensors only) and each LoRa remote
(`1..`) logs its own BME280 readings, but only when a **new frame** (`seq`)
arrives, so the EEPROM is never wasted on duplicates.

### Record layout (`datalogger_record_t`, serialized to 24 B)

| Field | Type | Description |
| :--- | :--- | :--- |
| `uptime_s` | `uint32_t` | Seconds since boot (monotonic tick ÷ 1000) |
| `wind_x10` | `uint16_t` | Wind speed ($\times 10\text{ km/h}$); master only |
| `temp_x10` | `int16_t` | Temperature ($\times 10^\circ\text{C}$) |
| `rain_tips` | `uint32_t` | Cumulative rain gauge tips; master only |
| `hum_x10` | `uint16_t` | Relative humidity ($\times 10\%$) |
| `press_x10` | `uint16_t` | Pressure ($\times 10\text{ hPa}$) |
| `battery_mv` | `uint16_t` | Remote battery in mV (v2/v1 frames report `0`) |
| `node_id` | `uint8_t` | Originating node (`0` = master, `1..` = remotes) |
| `flags` | `uint8_t` | Validity bitmask — which fields this node actually measures |

`flags` bits: `HAS_WIND` (1<<0), `HAS_TEMP` (1<<1), `HAS_RAIN` (1<<2),
`HAS_HUM` (1<<3), `HAS_PRESS` (1<<4), `HAS_BATTERY` (1<<5). Fields whose bit
is clear are stored as zero so a node never leaves misleading values. The
master sets `HAS_ALL` (0x1F, everything except battery) for its aggregated
predictor sample and a local-only subset for its own node-0 record; remotes
set `TEMP|HUM|PRESS` plus `BATTERY` when the frame carries it.

* Use `DUMP [nodo]` to output records chronologically over UART, optionally
  filtered by node ID (see [Serial CLI & OLED Views](Serial-CLI-and-OLED-Views)).
  Each line is `LOG <nodo> <HH:MM:SS> <wind> <temp> <rain> <hum> <press>
  <battery>`, with `-` for magnitudes the node doesn't measure and battery
  in volts (e.g. `3.28`). The dump kicks the watchdog per record — a full
  dump can exceed the 8 s timeout.
* **Predictor aggregation** (`task_log`): the `pred_add_sample()` values mix
  sources by priority — pressure prefers the local BME280 (0.1 hPa,
  continuous, no link gaps), humidity prefers the outdoor remote node,
  temperature averages DS18B20 + remote when both are available, each with
  documented fallbacks. The OLED/forecast therefore stay sane even with a
  node offline.

### Radio sleep robustness

`sx127x_sleep()` (shared driver) now verifies the mode change: standby →
LoRa sleep → read back `OP_MODE`, falling back to FSK sleep on units that
ignore the first request (otherwise some RFM95W samples stay in standby at
~1.6 mA instead of sleeping at µA level). See
[Firmware & Build Guide](Firmware-and-Build-Guide) for the remote-node
low-power details.
