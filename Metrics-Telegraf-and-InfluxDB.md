# Metrics Pipeline: Telegraf & InfluxDB

The master's UART is the integration point for long-term monitoring. A small,
configurable Python collector (`tools/` in the repository) polls the station
over the FT232 USB-serial link, parses the `GET …` replies and prints
**InfluxDB Line Protocol** on stdout. Telegraf reads that stream and forwards
it to InfluxDB (and from there to Grafana, alerts, …):

```text
+------------------+   UART 9600 8N1   +-----------------------+   stdout   +----------+      +----------+      +----------+
| Master station   | <---------------- | weatherstation_       | ----------> | Telegraf | ----> | InfluxDB | ----> | Grafana  |
| (GET LOCAL …,    |   GET commands    | telegraf.py           |  Line Prot. | execd /  |      |          |      |          |
|  GET REMOTE …)   | ----------------> | (--once / --loop)     |             | exec     |      |          |      |          |
+------------------+   replies         +-----------------------+             +----------+      +----------+      +----------+
```

## Files (`tools/` in the repository)

| File | Purpose |
| :--- | :--- |
| `meteonexuscl.py` | The executable entry point Telegraf calls — it owns the CLI (`build_parser()`/`main()`) directly and imports the package internals. Python ≥ 3.8 + `pyserial` only. |
| `weatherstation/` (package) | The collector implementation, one module per concern: `config.py` (class `Config` + INI/env/CLI loading), `models.py` (class `Point`), `client.py` (class `StationClient` — owns the serial port: lazy open on first use from `Config`, `close()`/reopen, context-manager support; a transport can be injected for tests), `protocol.py` (class `StationProtocol` — wraps a `StationClient` and exposes parsed high-level queries: `get_wind()`, `get_rain()`, `get_ds18b20()`, `get_bme()`, `get_forecast()`, `get_remote(n)`; parsing lives here, not in the transport client), `collector.py` (calls `StationProtocol` → points), `output.py` (Line Protocol/JSON, wide/narrow), `log.py` (stderr traces), `runner.py` (`--once`/`--loop` orchestration and retries only). |
| `meteonexuscl.ini` | Example configuration (copy and adjust). |
| `telegraf/weatherstation.conf` | Telegraf snippet: `inputs.execd` (recommended) and `inputs.exec` (alternative). |
| `tests/` | Unit tests with a fake firmware — no hardware needed. One module per class under test (`test_config.py`, `test_client.py`, `test_protocol.py`, `test_collector.py`, `test_output.py`, `test_structure.py`) plus shared `fakes.py` (FakeSerial + helpers). |

Install the dependency with `sudo apt install python3-serial` or
`pip install pyserial`.

## Quick start (standalone, no Telegraf)

```sh
# One reading, printed as Line Protocol:
python3 tools/meteonexuscl.py --once --port /dev/ttyUSB0 --debug

# Resident mode, one reading every 30 s (Ctrl-C / SIGTERM to stop):
python3 tools/meteonexuscl.py --loop --port /dev/ttyUSB0 --interval 30

# JSON instead of Line Protocol (debugging/other collectors):
python3 tools/meteonexuscl.py --once --format json
```

`--debug` dumps the raw serial replies to **stderr**; stdout is reserved
exclusively for metrics, so it is always safe to pipe/redirect.

Run the tests with:

```sh
python3 -m unittest discover -s tools/tests -t tools
```

## Telegraf integration

Copy `tools/telegraf/weatherstation.conf` to
`/etc/telegraf/telegraf.d/weatherstation.conf` (adjust paths) — it contains
both variants; pick one:

* **`[[inputs.execd]]` (recommended):** Telegraf starts the script with
  `--loop` as a long-lived service input (`signal = "none"`,
  `data_format = "influx"`), supervises it and restarts it on failure
  (`restart_delay`). The script opens the serial port once, polls every
  `polling.interval` seconds and **flushes each batch immediately**. Its
  stderr lines become Telegraf log lines (`I!`/`W!`/`E!` prefixes).
* **`[[inputs.exec]]`:** Telegraf runs the script with `--once` at its own
  `interval` and kills it after `timeout` (default examples use `60s` /
  `15s`). Simpler to reason about, but it reopens the port every cycle.

> ⚠️ **One owner per port:** the FT232 can only have one reader. Use either
> execd *or* exec (and nothing else) on the same device, or every cycle will
> fail to open `/dev/ttyUSB0`.

The output section is configured separately as usual; the collector only
produces the input stream. **The output plugin must match your server
version** — this is a common gotcha:

| Server | Telegraf output | Grafana datasource / language |
| :--- | :--- | :--- |
| InfluxDB **1.x** (1.6, 1.13, …) | `[[outputs.influxdb]]` with `urls` + `database` | InfluxQL |
| InfluxDB **2.x** | `[[outputs.influxdb_v2]]` with `urls` + `token` + `organization` + `bucket` | Flux |

Pointing `influxdb_v2` at a 1.x server fails every write with **404**
(the `/api/v2/write` endpoint doesn't exist there) although the Line
Protocol you emit is perfectly valid — check the Telegraf log (see Logging
below) for exactly that error before blaming the format. The collector
output itself is plain Line Protocol and is accepted unchanged by both
generations (verified against InfluxDB 1.x: writes return 204 and every
field is stored with the expected type).

## Logging: making Telegraf tell you what it does

Telegraf logging is controlled by the global `[agent]` section — in the
**main** `/etc/telegraf/telegraf.conf`, not in the `telegraf.d/` fragment
(having two `[agent]` tables breaks startup):

```toml
[agent]
  debug = true                                  # debug level everywhere (gathers, flushes, write errors)
  logfile = "/var/log/telegraf/telegraf.log"    # empty = stderr / systemd journal
  logfile_rotation_interval = "24h"
  logfile_rotation_max_size = 52428800          # 50 MB per file
  logfile_rotation_max_archives = 5
```

* With `debug = true` Telegraf logs every gather/flush cycle and any
  InfluxDB write rejection (4xx/5xx) — quite verbose, hence the rotation.
  Turn it off once the installation is stable and keep only the per-plugin
  level (below).
* If `logfile` is empty and Telegraf runs under systemd, the log goes to the
  journal: `journalctl -u telegraf -f`.
* The weatherstation `execd` snippet sets **`log_level = "debug"`** so just
  that plugin is verbose even when the global level is not. The collector's
  own stderr lines (`I!`/`W!`/`E!` — serial port opened, warnings, errors)
  are relayed into the same log.
* One-off checks without touching the config:
  `telegraf --config … --debug` (foreground debug, Ctrl-C to stop) and
  `telegraf --config … --test --debug` (single gather, metrics to stdout,
  then exit).
* `tools/telegraf/telegraf.conf.example` is a complete standalone config
  with all of the above pre-set if you don't run the fragmented setup.

## Configuration

Precedence (lowest → highest): built-in defaults → INI file → environment
variables `WEATHERSTATION_<SECTION>_<KEY>` (e.g. `WEATHERSTATION_SERIAL_PORT`,
`WEATHERSTATION_POLLING_INTERVAL`) → command-line flags.

If `--config` is omitted, the collector looks for
`./meteonexuscl.ini`, then `meteonexuscl.ini` next to
the script, then `~/.config/weatherstation/telegraf.ini`.

```ini
[serial]
port = /dev/ttyUSB0
baudrate = 9600
command_timeout = 2.0      # seconds to wait for each command's reply

[polling]
mode = loop                # once | loop
interval = 60              # seconds between readings in loop mode

[station]
name = base                # value of the `station` tag
measurement_prefix = weather
remote_nodes = 1, 2        # LoRa nodes to poll (firmware accepts 1 and 2)

[sensors]
wind = true
rain = true
ds18b20 = true
bme = true
remote = true
forecast = false           # PRED: text field; disabled by default

[output]
format = influx            # influx | json
schema = wide              # wide | narrow (see "Seeing all metrics in Grafana")
include_timestamp = true   # epoch ns; false = Telegraf reception time
debug = false
```

CLI flags mirror the INI keys: `--port`, `--baudrate`, `--station`,
`--once` / `--loop`, `--interval`, `--format`, `--remote-nodes`,
`--no-timestamp`, `--debug`.

> **Choosing the interval:** local sensors refresh every ~2 s in the
> firmware, and LoRa nodes transmit every ~64 s, so 30–60 s is a sensible
> default. With a shorter interval watch the `age_s` field of the remote
> measurements alternate between fresh and stale values; that is expected.

## Measurements & fields

Three measurements are emitted (prefix configurable via
`station.measurement_prefix`); all points of a batch share one timestamp:

```text
weather,station=base ds18b20_ok=true,ds18b20_temp_c=21.3,rain_count=123i,rain_mm=36.9,rain_rate_mm_h=0.0,wind_kmh=12.345 1797188394006470723
weather_bme,station=base,location=indoor dewpoint_c=10.1,humidity_pct=48.0,present=true,pressure_hpa=1013.25,temp_c=22.5 1797188394006470723
weather_remote,station=base,node=1 age_s=12i,bad_frames=2i,battery_v=3.28,humidity_pct=55.0,link_ok=true,pressure_hpa=1013.0,seq=42i,temp_c=8.3 1797188394006470723
weather_remote,station=base,node=2 link_ok=false 1797188394006470723
```

| Measurement | Tags | Fields | Source command |
| :--- | :--- | :--- | :--- |
| `weather` | `station` | `wind_kmh`, `rain_count` (i), `rain_mm`, `rain_rate_mm_h`, `ds18b20_ok`, `ds18b20_temp_c`, `forecast` (optional string) | `GET LOCAL WIND/RAIN/DS18B20/FORECAST` |
| `weather_bme` | `station`, `location=indoor` | `temp_c`, `humidity_pct`, `pressure_hpa`, `dewpoint_c`, `present` | `GET LOCAL BME` |
| `weather_remote` | `station`, `node` | `link_ok`, `age_s` (i), `temp_c`, `humidity_pct`, `pressure_hpa`, `battery_v`, `seq` (i), `bad_frames` (i), `lora_present` (only when the radio is absent) | `GET REMOTE <n> BME` |

Semantics worth knowing:

* **Failures don't drop the point.** A missing/erroring sensor is reported
  with an `ok`/`present`/`link_ok` boolean and the remaining fields, so
  InfluxDB series stay continuous and absences are alertable. `battery_v`
  is omitted for v1/v2 frames that carry no battery (`NO_DATA`).
* **`rain_count` / `rain_mm` are cumulative** since boot (or the last
  `RESET RAIN`). Derive rain per period — Flux (2.x):
  `from(bucket:"weather") |> range(start:-1h) |> filter(fn:(r)=>r._field=="rain_mm") |> difference() |> sum()`;
  InfluxQL (1.x): `SELECT SUM("diff") FROM (SELECT DIFFERENCE("rain_mm") AS "diff" FROM "weather" WHERE "station"='base' AND time > now() - 1h)`.
* **`forecast`** is a *string* field (`PRED: TIEMPO ESTABLE`, …): handy for
  dashboards/alerts, not aggregable — hence disabled by default
  (`sensors.forecast`).

### Seeing all metrics in Grafana (wide vs narrow schema)

The default `wide` schema puts several fields in each point — the normal
InfluxDB shape, and the Line Protocol is verified correct (Telegraf parses
every line and field; InfluxDB 1.x accepts the writes and stores every
field — check with `SHOW FIELD KEYS`). But note how Grafana works: a query
selects **one field at a time**, so the other fields of the same point are
invisible until you change the selection — this is usually why "not all
metrics show up":

```flux
# InfluxDB 2.x (Flux)
from(bucket: "weather")
  |> range(start: -24h)
  |> filter(fn: (r) => r._measurement == "weather")
  |> filter(fn: (r) => r._field == "wind_kmh")        // ← change me per metric
```

```sql
-- InfluxDB 1.x (InfluxQL, Grafana "InfluxDB" datasource)
SELECT "wind_kmh" FROM "weather"
WHERE "station" = 'base' AND $timeFilter   -- ← change the field per metric
-- all fields of a measurement at once:
SELECT * FROM "weather_remote" WHERE "node" = '1' AND $timeFilter
```

If you prefer every metric as its own series in a single query, set
`output.schema = narrow` (`--schema narrow`). The collector then emits one
point per metric, with the metric name in a `field` tag and a single
`value` field:

```text
weather,field=wind_kmh,station=base value=12.345 1797188394006470723
weather,field=rain_count,station=base value=123i 1797188394006470723
weather_remote,field=temp_c,node=1,station=base value=8.3 1797188394006470723
```

One query now returns all of them (group/select by the `field` tag):

```flux
# InfluxDB 2.x (Flux)
from(bucket: "weather")
  |> range(start: -24h)
  |> filter(fn: (r) => r._measurement == "weather" and r._field == "value")
  |> group(columns: ["field", "station"])
```

```sql
-- InfluxDB 1.x (InfluxQL): one metric per query still, but "value" is the
-- only field to select and everything is browsable by the field=: tag:
SELECT "value" FROM "weather"
WHERE "field" = 'wind_kmh' AND "station" = 'base' AND $timeFilter
```

Types stay per-series in narrow mode (ints for `rain_count`/`age_s`/`seq`,
floats/bools/strings for the rest), so there are no field-type conflicts.
Switching schema changes the stored series — pick one and keep dashboards
consistent with it.

## Troubleshooting

| Symptom | Likely cause / fix |
| :--- | :--- |
| `could not open port …` / *Device or resource busy* | Another process owns the FT232 (a second Telegraf input, `minicom`, …). Keep a single owner. |
| Permission denied on `/dev/ttyUSB0` | Add your user to the `dialout` group: `sudo usermod -aG dialout $USER` (re-login required). |
| No points at all in `--once` | Exit code is non-zero and stderr explains why; try `--debug` to see raw replies. Check port/baudrate first. |
| Sensor fields missing but `*_ok=false` present | The sensor itself failed (DS18B20 `TEMP_ERR`, BME280 not found, LoRa link down >180 s). The collector is reporting correctly. |
| Garbled/truncated replies | The collector reads until the firmware prompt (`> `) or `serial.command_timeout`; raise it on slow links, and try `--debug`. |
| No weather data in Grafana, Telegraf log shows **404** on write | Output plugin/version mismatch: `[[outputs.influxdb_v2]]` against an InfluxDB **1.x** server (or vice versa). Use `[[outputs.influxdb]]` + `database` for 1.x. The Line Protocol itself is fine — direct writes to 1.x return 204. |
| Only one metric visible per panel | Normal for the wide schema: the query selects one field (`_field` in Flux, column in InfluxQL). Change the field per panel, use `SELECT *`, or switch the collector to `schema = narrow`. |
