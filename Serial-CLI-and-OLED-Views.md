# Serial CLI & OLED Views

## 1. Master Serial CLI (`9600 8N1`)

Connect to the master's FT232 USB-serial port at **9600 baud, 8N1**. The firmware presents an interactive prompt (`> `) with character echo; commands are terminated by `CR` or `LF` and are case-insensitive.

| Command | Description | Example Response |
| :--- | :--- | :--- |
| `HELP` | Print available commands | Command list |
| `GET LOCAL WIND` | Read current wind speed | `WIND SPEED=12.4 km/h` |
| `GET LOCAL RAIN` | Read rain counter, total mm, and rate | `RAIN_COUNT=5`, `RAIN_MM=1.00`, `RAIN_RATE=2.40 mm/h` |
| `GET LOCAL DS18B20` | Read exterior DS18B20 temperature | `TEMP=18.5 C` (or `TEMP_ERR`) |
| `GET LOCAL BME` | Read indoor BME280 + dew point | `BME_TEMP=21.30 C`, `BME_HUM=54.2 %RH`, `BME_PRESS=1015.40 hPa`, `DEWPOINT=11.7 C` |
| `GET LOCAL FORECAST` | Print current weather forecast string | `PRED: TIEMPO ESTABLE` |
| `GET REMOTE 1 BME` | Read remote LoRa node 1 telemetry | `EXT1_LINK=OK`, `EXT1_AGE=14 s`, `EXT1_TEMP=16.20 C`, `EXT1_HUM=62.5 %RH`, `EXT1_PRESS=1014.00 hPa`, `EXT1_BATTERY=4.12 V`, `EXT1_SEQ=42`, `EXT_BAD=0` |
| `GET REMOTE 2 BME` | Read remote LoRa node 2 telemetry | `EXT2_LINK=OK/NO`, ... |
| `RESET RAIN` | Zero the rain-tip counter | `RAIN RESET OK` |
| `DUMP` | Dump all EEPROM logged records | `LOG_COUNT=...`, `LOG <HH:MM:SS> W=... T=... R=... H=... P=...`, `LOG_END` |
| `VIEW` | Advance to the next OLED screen | `VIEW=TEXT`, `VIEW=BME`, `VIEW=EXT1`, `VIEW=GRAPH`, `VIEW=FORECAST` |
| `SET MCP ON <pin>` | Turn on MCP23017 output (`A0..A6`, `B0..B7`) | `MCP_ON=A0` |
| `SET MCP OFF <pin>` | Turn off MCP23017 output (`A0..A6`, `B0..B7`) | `MCP_OFF=B3` |
| `LORA INIT [DETAIL]` | Re-initialize local SX127x (optional register dump) | `LORA_INIT_STATUS=OK`, `SX127X_VERSION=0x12` |
| `LORA PROBE` | Read SX127x `RegVersion` (`0x42`) | `LORA_PROBE_VERSION=0x12 STATUS=OK` |

*(Legacy `@GET_*` aliases such as `@GET_ANEMO`, `@GET_RAIN`, `@GET_TEMP`, `@GET_BME`, `@GET_EXT1`, `@GET_EXT2`, and `@FORECAST` are also supported).*

---

## 2. SSD1306 OLED Views (128×64)

Pressing the button on **MCP23017 `GPA7`** or sending `VIEW` over UART cycles through 5 screens:

### View 0 — `ESTACION METEO` (Main Summary)
Left-aligned labels and right-aligned values:
* **`WIND`:** Anemometer speed (`km/h`)
* **`RAIN`:** Rainfall rate (`mm/h`)
* **`OUT TEMP`:** Exterior DS18B20 temperature (`C`)
* **`IN TEMP`:** Indoor BME280 temperature (`C`)
* **`RUN TIME`:** System uptime (`H:MM:SS`)

### View 1 — `NODO LOCAL` (Indoor BME280)
* **`TEMP`:** Temperature (`C`)
* **`HUM`:** Relative humidity (`%`)
* **`PRES`:** Barometric pressure (`hPa`)

### View 2 — `NODO REMOTO 1` (LoRa Remote Node)
* **`TEMP`:** Exterior temperature (`C`)
* **`HUM`:** Exterior humidity (`%`)
* **`PRES`:** Barometric pressure (`hPa`)
* **`BATT`:** Remote battery voltage (`V`)
* **`EDAD`:** Seconds since last packet received (`s`), or `SIN ENLACE` if offline (>180 s)

### View 3 — `TEMP` (64-Sample Temperature Graph)
Auto-scaled 64-sample historical plot with current temperature at top and `min..max C` range at bottom.

### View 4 — `PREVISION` (Weather Forecast + 24×24 Icon)
Displays a **24×24 pixel weather icon** centered on pages 1–3 (`PROGMEM`) and the word-wrapped forecast text on pages 5–7.

---

## 3. Forecast States & Icons (`src/weatherstation/prediction.c`)

The prediction engine stores a 12-sample ring buffer (`pred_sample_t`, 8 bytes per sample) and evaluates pressure trend ($\Delta P$), absolute pressure, relative humidity, dew-point spread ($T - T_d$), wind speed, and active rainfall:

| Enum (`pred_state_t`) | 24×24 OLED Icon | Forecast Text (`PROGMEM`) | Condition Summary |
| :--- | :--- | :--- | :--- |
| `PRED_STATE_NO_DATA` | Hourglass | `INSUFICIENTES DATOS` | Fewer than 3 historical samples collected |
| `PRED_STATE_STORM` | Cloud + lightning + rain | `LLUVIA + EMPEORANDO` | Active rain (`rain_rate > 0`) and falling pressure ($\Delta P < -0.5\text{ hPa}$) or strong wind ($> 25\text{ km/h}$) |
| `PRED_STATE_RAINING` | Cloud + rain curtain | `LLOVIENDO ACTUALMENTE` | Active rain (`rain_rate > 0`) |
| `PRED_STATE_RAIN_LIKELY` | Cloud + heavy drops | `LLUVIA PROBABLE/INMINENTE` | $P < 1005\text{ hPa}$, $\Delta P < -1.0\text{ hPa}$, $\text{RH} > 80\%$ |
| `PRED_STATE_RAIN_POSSIBLE` | Cloud + drops + down arrow | `POSIBLE LLUVIA (BAJADA PRESION)` | Rapid pressure drop ($\Delta P < -1.5\text{ hPa}$) and $\text{RH} > 75\%$ |
| `PRED_STATE_SUNNY` | Radiant sun | `MEJORANDO / SOLEADO` | $\Delta P > +1.0\text{ hPa}$, $\text{RH} < 70\%$, wind $< 15\text{ km/h}$ |
| `PRED_STATE_ANTICYCLONE` | Sun + High-pressure `H` | `ESTABLE / ANTICICLON` | $P > 1023\text{ hPa}$, steady/rising pressure, $\text{RH} < 60\%$ |
| `PRED_STATE_FOG` | Cloud + fog banks | `NIEBLA/ROCIO PROBABLE` | $\text{RH} > 90\%$ and $T - T_d < 2.0^\circ\text{C}$ |
| `PRED_STATE_WINDY` | Wind gusts | `VIENTOS FUERTES + INESTABLE` | Wind $> 25\text{ km/h}$ and $\Delta P < -0.5\text{ hPa}$ |
| `PRED_STATE_IMPROVING` | Sun behind cloud + up arrow | `TENDENCIA A MEJORAR` | $\Delta P > +0.5\text{ hPa}$ |
| `PRED_STATE_WORSENING` | Double cloud + down arrow | `TENDENCIA A EMPEORAR` | $\Delta P < -0.5\text{ hPa}$ |
| `PRED_STATE_STABLE` | Partial sun + cloud | `TIEMPO ESTABLE` | Default steady state |
