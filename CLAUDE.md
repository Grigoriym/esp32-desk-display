# ESP32 Desk Info Display

## Concept
A WiFi-connected desk companion on a small OLED screen: live clock (NTP) + current
weather, running all the time, with the panel lit for 5 minutes after the knob
is touched (since 2026-11-01). First "real" project after the esp32 lessons repo — not a
tutorial exercise, meant to actually sit on the desk.

## Hardware
**Part facts live only in Homebox** (`http://192.168.0.139:34899`, since
2026-10-03): every electronic part the user owns has one entry with its
pinout and pin order, voltage, current draw, I2C address, measured
dimensions, mounting, quirks, test status, ports/MACs, counts. Read one with
`python3 ../grappim-watcher/docs/esp32/inventory/parts.py show <part>`;
`parts.py` lists everything, `parts.py find
<text>` searches (read-only, API key from `~/.config/grappim/homebox.env`).
**A new fact about a part goes in its Homebox entry, never here** (one
source of truth per fact, no copies): the user does it in the UI, or a
session through the API with the user's OK. This file holds only what is
specific to this build: its pins, decisions, milestones, driver notes, its
enclosure. Before suggesting a part or a purchase, check what's there.
Homebox doesn't track what's free or which project uses a part: ask the
user. Rules that span parts:
`../grappim-watcher/docs/esp32/WIRING_RULES.md`, `ENCLOSURE_PLAYBOOK.md`,
`FIRMWARE_PLAYBOOK.md` (same folder).

- **Board moving to the ESP32 mini #2** (user, 2026-10-18: "found a good
  board for it"). Same
  module, so the firmware and GPIO numbers carry over; it flashes on
  `/dev/ttyACM0`. Mounting: female headers soldered on the carrier first,
  then the mini's male headers plugged into them (long pins down, plastic
  under the mini) and soldered on the can side; the user solders.
  The carrier is built (2026-10-20: mini in four 10-pin sockets, straight
  pin headers for the modules, Dupont jumpers) and `enclosure/enclosure.scad`
  models it (measurements: `enclosure/README.md`, Carrier). Since
  2026-10-25 the mini #2 is this build's board; it replaced the DevKit 30-pin
  (`/dev/ttyUSB0`). The blue GPIO2
  LED is off in this firmware.
- **Modules in this build**, all I2C ones in parallel on D21 (SDA) / D22 (SCL),
  all on 3V3 (addresses: each part's entry, and `KNOWN_I2C` in `main/main.c`):
  | Part | Here |
  |---|---|
  | OLED SSD1315 | panel default orientation in the case (see Display driver notes) |
  | DS3231 RTC | boot time source since 2026-09-23 |
  | BME280 | read since 2026-09-23 (`main/bme280.c`) |
  | SCD41 CO2 | `main/scd41.c` since 2026-09-26 |
  | KY-040 | switches screens since 2026-09-24 |
- **Pin table for every module lives in `docs/WIRING.md`**; keep it updated
  when wiring changes. **Current state (2026-09-26): everything is on a
  solderless plastic breadboard.** A first all-soldered perfboard attempt
  (modules in female sockets, ESP32 plugged down into sockets) was abandoned
  and moved back to the breadboard. The final soldered board is designed
  together with the enclosure (ROADMAP task 15): a carrier board sized to
  the case, keyed connectors out to each module.
- **Parts history**: ordered 2026-09-17 (sourced away from AliExpress,
  brand-name sellers, to avoid EU import duty; exact per-item source not
  logged), arrived and tested 2026-09-19 via `esp32-hw-checks`: no DOA units,
  no substitutions. Milestones 1-4 were built on this hardware.
- **Not part of this build**: ESP32-WROVER-B DevKit (not ordered; the Freenove
  kit's WROVER is free, no longer held for anything, 2026-10-25),
  MQ-135 (air quality) and RC522 (RFID) discussed as optional future adds, a
  2.4"-3.5" ILI9341/ILI9488 touch TFT as a future colour version.

## Power & bus budget (guardrail — check before wiring any new module)
Per-part current draw is in each part's Homebox entry; the rules (3V3 regulator and USB
cap ~500 mA, keep the summed peak under ~450 mA, I2C pull-ups in parallel, 3V3
not 5V, 5V parts on VIN, battery runtime) are in
`../grappim-watcher/docs/esp32/WIRING_RULES.md`.

**This build's total** (ESP32 + WiFi, OLED, DS3231, BME280, KY-040, SCD41):
**~135-175 mA typical, ~585 mA peak**. The peak is the worst case only if an
SCD41 pulse (short) lands on a WiFi TX burst: brief; watch for
`PWR NO` / brownout. No extra bulk cap is fitted for the SCD41.

Here:
- New module → add its draw to the total above, re-check the peak.
- Four I2C modules are on the bus, each with its own pull-ups (limit: ~5-6).
- New I2C address → add it to `KNOWN_I2C` in `main/main.c` (boot log warns on
  any unknown address).
- Runtime check: status screen `PWR NO` / log `last reset was a BROWNOUT`
  means the supply sagged.

## Software / ESP-IDF components used
| Need | Component |
|---|---|
| I2C bus | `esp_driver_i2c` |
| BME280 | hand-rolled driver (`main/bme280.c`): chip-ID check, factory calibration, Bosch datasheet integer compensation, forced mode x1 oversampling |
| SCD41 (CO2) | hand-rolled `main/scd41.c`: stop, then **low-power periodic mode** (one reading per 30 s, ~3 mA); the main loop polls data-ready every 5 s (`tick_co2()`), first reading ~20-30 s after boot. CRC + conversion pure in `main/scd41_parse.c` (host-tested against the datasheet's examples). Its own temp reads a few °C high (self-heating), so indoor temp stays the BME280's. Shown as `CO2 812` on INDOOR p6 right, `CO2 OK/NO` boot cell. **Self-calibration (ASC) left on, factory defaults** (decided 2026-09-26): boot log `scd41: ASC enabled 1, target 400 ppm, initial period 44 h, standard period 156 h`. ASC only counts unbroken stretches of >= 4 h of measuring and assumes the lowest CO2 of each period is fresh air; the display runs overnight (counts) and the window is usually open at the desk (the fresh-air anchor). Nothing is written to the sensor's EEPROM (`persist_settings`, 2000-write limit, never on boot). If readings ever look low (e.g. a winter with little airing), turn ASC off + one-off FRC outdoors (0x362f, ~420 ppm, after 3 min running) |
| KY-040 encoder | hand-rolled `main/encoder.c`: rotation decoded in a GPIO any-edge ISR (4 steps/detent), button polled + debounced in its own task, both pushed to a FreeRTOS queue read by the main loop. The decode/debounce logic itself is pure, in `main/encoder_decode.c` (host-tested) |
| OLED framebuffer + text rendering | hand-rolled minimal SSD1306 driver (`main/display.c`) — decided against a component-manager package |
| WiFi station | `esp_wifi`, `esp_netif`, `nvs_flash` |
| Clock sync | SNTP (`esp_netif_sntp`) |
| Weather fetch | `esp_http_client` + `mbedtls` (`esp_crt_bundle_attach` for TLS, Open-Meteo is HTTPS-only) |
| Air quality + pollen | Open-Meteo air-quality API (free, no key), fetched right after the weather on the same 15-min cadence, same `http_get()` in `main/weather.c`; parsed in `main/air_parse.c` |
| DWD weather warnings | Bright Sky `/alerts` (free, no key, `tz=Europe/Berlin`), fetched after the air quality on the same cadence via `http_get()` into a 16 KB heap buffer (each warning is ~1 KB of German + English text); parsed in `main/alerts_parse.c`. Shown on HOME page 1, under the clock. A failed fetch blanks it rather than keep a stale one |
| Public holidays | Nager.Date (free, no key), `main/holidays.c` + pure `main/holidays_parse.c`: Berlin's (`DE-BE` + nationwide), fetched once a year (and the next year's after 26 Dec), shown on HOME page 1 unless a DWD warning is out. Its TLS chain is GTS Root R4 cross-signed by the old GlobalSign Root CA (not in the bundle), so `CONFIG_MBEDTLS_CERTIFICATE_BUNDLE_CROSS_SIGNED_VERIFY=y` (`sdkconfig.defaults`, ~700 B heap); symptom without it: `No matching trusted root certificate found` / `ESP_ERR_HTTP_CONNECT`. A new HTTPS host failing that way → check its chain with `openssl s_client -showcerts` |
| HTTP GET | `main/http.c` `http_get(url, buf, size)`, shared by weather/air/alerts/holidays; big responses (alerts 16 KB, holidays 8 KB) get a heap buffer for the fetch only |
| BVG departures | `esp_http_client` against the **official VBB API** (HAFAS ReST `departureBoard`, access ID + base URL in `bvg_secrets.h`, since 2026-10-17; **test system** `vbb.demo.hafas.cloud` until VBB opens production, which needs their terms accepted), in its own FreeRTOS task (`main/bvg.c`) so a slow/down API never blocks the main loop. ~4.2 KB of JSON per departure (notes, product info; no parameter found that trims it): fetched into a 32 KB heap buffer, and `bvg_parse.c` hands **one departure object at a time** to cJSON (whole response as a tree ~100 KB, one ~15 KB). Heap lowest since boot went 116 -> 60 KB with it (2026-10-17). Errors come back as `errorCode`/`errorText` in the JSON (logged) |
| Dashboard upload | `esp_http_client` plain-HTTP POST of InfluxDB line protocol every 60 s, in its own task (`main/metrics.c`, 4 KB stack) so a down server never blocks the main loop; record and lines built by the pure `main/metrics_format.c` (host-tested). Lines carry the device's time. A failed upload goes to the `backlog` flash partition via the pure `main/backlog_ring.c` (host-tested on a fake flash, incl. power loss at every byte): 40 B per minute, ~44 days, oldest dropped when full, nothing written while uploads work; sent 12 per POST once the server answers. A 400/422 drops the batch (it would never pass); 401/5xx keep it. Log: `upload failed, saving ...`, `sent N saved readings`, `backlog empty`. **`metrics_record_t` layout change = new `MAGIC` in `backlog_ring.c`**. Lines are tagged `device=desk,room=<METRICS_ROOM>` (`metrics_secrets.h`, since 2026-11-27: the flip clock, `../esp32-flipclock`, uploads to the same server as `device=clock`; this display is `bedroom`, the clock `office`; change `METRICS_ROOM` and reflash when it moves). Server side (InfluxDB 2 + Grafana, Docker Compose, the dashboard generator) is its own repo since 2026-11-27, `../esp32-home-dashboard` (was `server/` here); runs on the always-on home box, Grafana at `http://192.168.0.139:34897/`. `METRICS_TOKEN` must be the `INFLUX_TOKEN` of *that* server's `.env`: a token from another install gets `401`. To query InfluxDB from here, use the token in `main/metrics_secrets.h`. **Testing the backlog**: temporarily set `METRICS_PORT` to an unused port, flash, capture ~3.5 min, restore the port, flash again (`idf.py flash` leaves the partition alone), look for `sent N saved readings`, and query those minutes in InfluxDB. The server itself is a closed laptop that doesn't restart after a power cut |
| Phone page + JSON API | `esp_http_server` + mDNS (`espressif/mdns`, component manager) in `main/web.c`: `http://desk.local`, page embedded from `main/web_index.html` (`EMBED_TXTFILES`), JSON built by the pure `main/web_api.c` (host-tested). Commands go to the main loop through the encoder queue (`input_event_t`, `main/input.h`). Contract for clients in `docs/API.md` + `docs/api/status.example.json` (a host test fails if the firmware's JSON drifts from that file: **API change → update both**). No auth, LAN only. Since 2026-09-26 (ROADMAP 11); the Android app (ROADMAP 12) is a separate repo |
| JSON parsing | `cJSON` — **not bundled** in this ESP-IDF version (v6.1-dev); pulled via the component manager (`main/idf_component.yml` → `espressif/cjson`), lands in gitignored `managed_components/` |

## Display driver notes (`main/display.c`)
- Letters A-Z (added 2026-09-23 for the boot status screen) are the classic
  Adafruit GFX glcdfont 5x7 bitmaps, not hand-derived — all rendered correctly
  first time. `C` deliberately kept as the original open-sided variant. Anything
  outside A-Z/0-9/`:`/`-`/`/` (incl. space) renders blank. `/` is also
  glcdfont (added 2026-09-23 for the date).
- Digits and weather icons are **hand-derived bitmaps**. Found one real
  transcription bug on hardware (digit '9' had a missing mid-row bit). Since
  2026-09-25 they're checked on the host as ASCII art (`test/test_font.c`,
  `test_icon_art` in `test/test_weather_parse.c`, helper `test/art.h`):
  **new glyph/icon → draw the expected picture in the test first**, run
  `tools/test.sh`, and a wrong bit prints drawn vs expected with `<--` on
  the bad row. Still eyeball it on the panel after flashing.
- The font (glyph tables, `font_blit()`, `font_text_width()`) lives in the
  pure `main/font.c` since 2026-09-25; all three `display_draw_*` text
  functions go through `font_blit()`, which also drops glyphs past either
  edge (the old centered-text loop wrote out of bounds on too-long text).
- Boot grid cells are `"%-8s%s"` = 10 chars (59px) per column, which exactly fills
  128px with the two columns flush left/right. A status name longer than 8 chars
  or a status longer than 2 breaks the alignment/overlaps — keep names ≤ 8.
- **Main task stack is 8 KB** (`sdkconfig.defaults`, since 2026-09-24; also
  set in the gitignored `sdkconfig`). The 3584 default was just enough for
  the weather fetch and overflowed on the first BVG fetch (TLS + bigger
  JSON): symptom was a reboot the moment the screen was opened, log
  `A stack overflow in task main has been detected`. Any task doing an
  HTTPS fetch + cJSON parse needs ~8 KB. Crash captures: include
  `overflow|Guru|Backtrace|rst:` in the `serial_log.py` regex, or the panic
  gets filtered out.
- **Flash layout** (since 2026-09-25, in `sdkconfig.defaults`): 4 MB flash
  (`CONFIG_ESPTOOLPY_FLASHSIZE_4MB`, the IDF default assumed 2 MB) and
  `partitions.csv` (since 2026-11-01): 1.5 MB app, 29% free, 2.5 MB readings
  backlog. Before that the
  app was in a 1 MB partition with 4% left. Almost all of the ~980 KB is
  ESP-IDF (WiFi ~370 KB, TLS/crypto ~200 KB, lwIP ~100 KB); this project's
  own code is ~10 KB. `sdkconfig.defaults` only applies when `sdkconfig`
  is regenerated: after changing it, delete the local `sdkconfig` and build.
  **`tools/size_check.sh`** (in CI after the build) fails below 15% free
  (`MIN_FREE_PCT`), well before the build's own hard stop at 100%.
- **RAM guardrail** (`main/health.c`, since 2026-09-25): 60 s after boot
  and every 5 min, logs free heap (now / lowest since boot / largest block)
  and each task's worst-case stack headroom (`health:` tag), with a warning
  under 40 KB heap or 1 KB stack. Baseline 2026-09-25 after a weather + BVG
  fetch: heap lowest 145 KB; stack left main 4.8 KB (of 8), bvg 4.4 KB (of
  8), enc_button 1.6 KB (of 2), sys_evt 1.7 KB; metrics 2.5 KB (of 4, after
  uploads, 2026-09-25). A new task goes in `TASKS[]` there. The 60 s report
  can come **before a task's first real run**, so its number is meaningless
  there: to see bvg's, open the BVG screen before it; metrics' first upload
  is at ~69 s, so read its number from the 5-min report (a `serial_log.py`
  capture of ~390 s, since the script resets the board). The "60 s" is
  60 main-loop ticks, and boot fetches that block the loop push it back:
  since the alerts + holidays fetches (2026-09-25) it lands at **~75 s**, so
  a 70 s capture misses it; use 90 s. After those two fetches: heap lowest
  139 KB, stack left main 4.5 KB. After the web API (2026-09-26, with
  requests served during the capture): heap lowest 116 KB, stack left
  httpd 2.4 KB (of 4), mdns 2.2 KB, main 4.2 KB, bvg 4.2 KB.
- `snprintf` into a buffer that can't hold the worst case fails the build
  (`-Werror=format-truncation`): size buffers for the longest possible
  value, not the typical one.
- **`CONFIG_FREERTOS_HZ=100`** here and in `esp32-hw-checks` (10 ms tick, see
  the firmware playbook): why the encoder is decoded in an ISR.
- **Pure logic is checked on the host before flashing** by `tools/test.sh`
  (see Host unit tests), incl. `utc_to_epoch()` and the TZ rule's switch
  dates (`test/test_clock_time.c`, against glibc: it checks the rule string,
  not picolibc's parser of it).
- **Idle off**: panel off after `PANEL_IDLE_OFF_SECONDS` (5 min, since
  2026-11-01) without a knob or web command, polling `/api/status` doesn't
  count. The firmware keeps running and fetching.
- **Brightness**: on/off only (why: the OLED's Homebox entry). Contrast
  is 0x40 (was 0xCF, no visible difference).
- Panel orientation: `0xA1`/`0xC8` in the init sequence (SSD1306 default),
  since the OLED went into the case (2026-10-29); on the breadboard it was
  mounted upside-down and used `0xA0`/`0xC0`. New mounting → flip these two
  bytes, not the wiring.

## Data source decisions (decided)
- **Weather API**: Open-Meteo (free, no signup/API key), HTTPS.
- **Location**: hardcoded, central Berlin (lat 52.52, long 13.405). No GPS.
- **RTC (DS3231)**: stores **UTC**, so the DST flip below never touches it. At boot
  `clock_rtc_init()` sets system time from it (skipped if absent or its OSF flag
  says the time is invalid); after every successful NTP sync the firmware writes
  the fresh time back. Boot log line `system time set from RTC` / `RTC not used`
  is the quickest way to check whether a swapped-in module works.
- **Timezone**: POSIX TZ rule `LOCAL_TZ` = `CET-1CEST,M3.5.0,M10.5.0/3` in
  `main/clock.c` (since 2026-09-23), so the Berlin DST switch is automatic —
  replaced the old hand-flipped `UTC_OFFSET_HOURS`. Because TZ is now set,
  `mktime()` means *local* time: RTC→epoch conversion uses the TZ-independent
  `utc_to_epoch()` helper instead (verified against glibc `timegm` for
  2000-2100, and the 2026-10-25 / 2027-03-28 switch moments, on the host).
- **BVG departures**: stop/direction IDs, VBB access ID in gitignored
  `main/bvg_secrets.h` (the stop IDs from the old community wrapper work
  unchanged as VBB `extId`s). Direction is filtered with VBB's
  `direction=<next stop id>` (not the destination name, which misses
  short-turning trains), line types with `products=<bitmask>` (1 S, 2 U, 4
  tram, 8 bus, ...). `rtTime` (live, delay included) is used when present,
  else `time`; `"cancelled": true` trips are skipped. Before 2026-10-17 the
  source was the community wrapper `v6.bvg.transport.rest`, dropped for its
  months of 503s (ROADMAP 4b). Quick check of the key/stop from the PC:
  `curl "<VBB_BASE_URL>/departureBoard?accessId=<id>&id=<stop>&format=json&maxJourneys=3"`.
  Tried to shrink the response (2026-10-17), none worked: `notes=0`,
  `withNotes=0`, `passlist=0`, `minimal=1` are ignored; `attributes=!`
  drops every departure; `rtMode` takes only `OFF`/`SERVER_DEFAULT`. On the
  test system (2026-10-17) `trip` (journey planner) and `arrivalBoard` give
  data; `himsearch` (disruptions) and `journeyPos` (live vehicle positions)
  came back empty, unknown whether that's the test system or a quiet day.
  **Checking a fetch on the board without the knob**: poll
  `http://desk.local/api/status` every few seconds during the
  `serial_log.py` capture; polling keeps the BVG fetch active like the
  screen does (`bvg:` log line).
- **Weather refresh cadence**: every 15 minutes (`WEATHER_REFRESH_SECONDS` in
  `main/main.c`), decided 2026-09-19 — gentle on the API, fresh enough for a desk
  display.

## Secrets
Decided: plain gitignored header, `main/wifi_secrets.h` (real credentials, never
committed) with `main/wifi_secrets.h.example` as the committed template. Same
for `bvg_secrets.h` and `metrics_secrets.h` (dashboard host + InfluxDB token;
empty host = upload off; plus `METRICS_ROOM`). A new
`*_secrets.h` also needs its `cp ... .example` line in `.github/workflows/ci.yml`. `.gitignore`
already excludes `*_secrets.h` and `sdkconfig`.

## Build / flash
Flashing and checking a build on the board: use the `esp32-flash-verify` skill
(generic routine); this section keeps only what's specific to this repo.
`. ~/esp/esp-idf/export.sh && idf.py -p /dev/ttyACM0 build flash` (same for
`../esp32-hw-checks`; remember to flash this project back after a swap).
Flash traps (transient errors, **checking the flash actually happened** with a
case-insensitive `-iE "error|failed|Done"` filter, which build is running):
`../grappim-watcher/docs/esp32/FIRMWARE_PLAYBOOK.md`.

## Code style (since 2026-09-25)
`tools/format.sh` formats all tracked C sources with clang-format (style in
`.clang-format`, CLion picks it up too); `tools/format.sh --check` only
reports and fails, for CI. Run it before committing. clang-format (and
clang-tidy) come from ESP-IDF's optional `esp-clang` tool, installed with
`python $IDF_PATH/tools/idf_tools.py install esp-clang`. Hand-aligned
tables that clang-format would flatten go between
`// clang-format off` / `// clang-format on` (see `weather_icon_for_code()`).
`format.sh`, `lint.sh` and CI pick files via `git ls-files`: a **new file is
skipped until it's `git add`-ed**, so the check says OK locally and CI then
fails on it. Stage new files before running the checks.

## CI (since 2026-09-25)
`.github/workflows/ci.yml`: on every push/PR, in the `espressif/idf:latest`
container (= ESP-IDF master, what this is developed on): firmware build,
`tools/size_check.sh`, `tools/format.sh --check`, `tools/test.sh`,
`tools/lint.sh`. The gitignored
`*_secrets.h` are replaced by their `.example` templates there. Locally, run
the same scripts before pushing. The image's ESP-IDF is newer than the
local checkout, so CI's firmware comes out ~15 KB bigger (996 vs 981 KB on
2026-09-25): judge the flash budget by CI's number.

## Static analysis (since 2026-09-25)
`tools/lint.sh` runs clang-tidy (checks in `.clang-tidy`, the detekt config
here; every exclusion there says why) on all tracked `main/*.c`; any finding
fails it. clang-tidy needs clang-compatible flags, so the script configures
a separate `build/clang` tree with `IDF_TOOLCHAIN=clang` and **its own copy
of `sdkconfig`**: configuring clang against the shared `./sdkconfig` flips
its toolchain options, and the next normal build then recompiles everything.
The firmware itself is still built by gcc in `build/`. Tried and dropped:
feeding the gcc `build/compile_commands.json` to clang-tidy (rewriting the
compiler, stripping gcc-only flags) fails on the C library headers
(picolibc is selected via gcc `-specs=`), so the clang tree is required. A finding that's a
false positive gets `// NOLINTNEXTLINE(<check>): <reason>` (see
`weather_parse.c`: the analyzer can't see into cJSON.c). Two that bit new
code (2026-09-25): a `va_start`/`vsnprintf`/`va_end` helper got a
`valist.Uninitialized` false positive (`metrics_format.c` uses a `PUT()`
macro around `snprintf` instead), and assigning an `int8_t` (e.g. WiFi
`rssi`) to `int` trips `bugprone-signed-char-misuse` unless cast
explicitly. `main/CMakeLists.txt` `REQUIRES` is explicit: a new ESP-IDF
header (e.g. `esp_timer.h`) fails the gcc build until its component is
added there.
**Never configure clang against the shared `./sdkconfig`** (e.g. a bare
`idf.py -D IDF_TOOLCHAIN=clang reconfigure`): besides the toolchain it
switches the C library from picolibc to newlib (`CONFIG_LIBC_NEWLIB=y`), and
that sticks after going back to gcc. Newlib is bigger: the firmware grew
~55 KB and overflowed the 1 MB app partition (2026-09-25). Fix: regenerate
`sdkconfig` (delete it, `idf.py build`) or set `CONFIG_LIBC_PICOLIBC=y`.

## Host unit tests (since 2026-09-25)
`tools/test.sh` (after sourcing `export.sh`) builds `test/test_<name>.c`
against `main/<name>.c` with the PC's gcc, ASan/UBSan on, and runs it:
the `./gradlew test` here. Unity (the C test framework) comes from
`$IDF_PATH`, cJSON from `managed_components/` (exists after one `idf.py
build`). Only pure logic is testable this way, so code worth testing goes in
files with **no ESP-IDF includes**: that's why JSON parsing lives in
`weather_parse.c` / `bvg_parse.c`, split from the HTTP fetch in
`weather.c` / `bvg.c` (same for `clock_time.c` / `clock.c`,
`encoder_decode.c` / `encoder.c`, `font.c` / `display.c`), and what each screen shows lives in `screens.c`
(`screen_layout()` fills text rows from a `screen_data_t`; `main.c` only
draws them). New screen = a `screen_t` value + a `layout_*()` + a test. A test that
needs a second pure source (e.g. `test_screens` → `air_parse.c`) gets it
from `extra_sources()` in `tools/test.sh`. Fixtures in `test/fixtures/` (see its README:
`vbb_ok.json` is hand-written, for the cases the real capture lacks).

## Serial monitoring
`idf.py monitor` doesn't work in Claude Code (no TTY). Use
**`tools/serial_log.py [seconds] [regex]`** with the IDF python env
(`~/.espressif/python_env/idf6.2_py3.14_env/bin/python`); it resets the board.
How to use it and its traps (empty first read, panic tags in the regex, checks
that need the user's hands, ask what the screen shows when a capture looks
wrong): `../grappim-watcher/docs/esp32/FIRMWARE_PLAYBOOK.md`.

## Build milestones (rough order)
1. ✅ I2C bring-up — SSD1306 shows static text (2026-09-19)
2. ✅ WiFi station connects, logs IP in monitor (2026-09-19)
3. ✅ NTP sync, live clock rendered on screen (2026-09-19)
4. ✅ HTTP + JSON weather fetch, rendered alongside the clock (2026-09-19)
5. 🔶 Polish — in progress: weather icon (sun/cloud/rain/snow/storm, 8x8, mapped
   from Open-Meteo's WMO weathercode) and 15-min refresh cadence done
   (2026-09-19); layout is single always-on screen, not cycling. Icon+temperature
   now drawn side by side on one row via `display_draw_icon_and_text()` rather than
   stacked on separate pages (2026-09-20). Network robustness added (2026-09-20):
   NTP sync retries with backoff (**the retry was a no-op until 2026-09-23**:
   `esp_netif_sntp_init()` refuses a second init, so every retry after a failure
   errored "already initialized"; now deinit-ed on failure) instead of `ESP_ERROR_CHECK`-aborting the device
   on a transient failure right after WiFi comes up (this used to crash-loop the
   board on a slow/flaky network); weather fetch backs off from 30s toward the
   normal 15-min cadence on failure instead of leaving a stale reading up for the
   full interval. DS3231 wired in as the boot time source (2026-09-23). Boot
   **status screen** (2026-09-23): HELLO + a two-column grid of `NAME OK` cells
   (`SPLASH_*` in `main/main.c`: OLED|PWR, RTC|BME on pages 2-3; WIFI|NTP,
   WEATHER on pages 5-6) going `--` → `OK`/`NO`, then the main screens straight after the
   last step (the 3s hold was dropped 2026-09-25). Since 2026-09-24 there are
   three, switched with the KY-040 (turn = next/prev, wraps; press = panel
   off/on since 2026-09-25, was HOME; a turn while off only wakes it):
   page 0 of every screen is time flush left + date `DD/MM/YYYY` flush right;
   HOME has the DWD warning if any, else the next holiday (p1, ROADMAP tasks 9/10), icon+outdoor temp
   (p3), `IN 25C 43H` (p5) and the rain hint (p7, see ROADMAP task 6), OUTDOOR has
   sunrise/sunset and wind/today's max UV, AIR (since 2026-09-25) has the
   European AQI and the two strongest pollen types, INDOOR has temp/humidity and whole
   hPa pressure (font has no `%`/`.`). `draw_screen()` rewrites pages 1-7 in
   full on every change (blank pages via `display_draw_text(page, "")`), so
   switching needs no `display_clear()` and doesn't flicker. The main loop
   waits on the encoder event queue until the next 1s tick, so turns react
   immediately; a quick spin's queued clicks are applied, then drawn once. Boot also runs power/bus
   guardrails (2026-09-23): `PWR OK/NO` status cell (brownout reset reason) and an I2C scan
   against `KNOWN_I2C` — see Power & bus budget. `WEATHER NO` only reflects the first fetch — a transient failure
   there is normal and the 30s retry fills it in. Still open: anything further
   under Open questions below.

## Enclosure (ROADMAP 15, since 2026-09-28)
OpenSCAD (local 2021.01) in `enclosure/`, see its README. `export.sh
[file.scad] [var=value]` = clash check + STLs + PNG renders; `cardboard.py` =
1:1 A4 mock-up templates from the model. Modelling, clash-check and
printability lessons: `../grappim-watcher/docs/esp32/ENCLOSURE_PLAYBOOK.md`;
part dimensions and how each part can be held: its Homebox entry.
- **One model, `enclosure.scad`** (since 2026-10-18; the user wants no
  `_v<n>` files): the user's "v1 of the project" = the day-one modules,
  no battery, on the ESP32 mini carrier (modelled 2026-10-20; was the
  DevKit until then). Earlier models (ESP32 across the perfboard's 4 cm
  side, the cut carrier, the ESP32 mini) are in git history only. Four
  parts: body, front plate, base, hood (v1 also had 2 OLED clamps), shaped by what
  mukklet's printed cases taught. **v1 sent to print 2026-10-21**. `enclosure/stl/` = gitignored
  working output; each set sent to print is committed under
  `enclosure/printed/<date>-v<n>/` (the user wants to see past prints'
  mistakes; the model itself stays one file). Before a reprint: `enclosure/export.sh`
  (clash + pre-print asserts) and the open items in `enclosure/README.md`.
  **Printed parts back 2026-10-23**: all fit except the OLED's window
  (off toward the pin edge) and clamp bars (on SMD parts); v2 (front, base,
  hood) sent to print 2026-10-25: OLED screwed on through its holes, window
  on the measured glow, DS3231/BME280 screwed down, SCD41 under lips + a
  hood finger, carrier standoffs under its measured holes (ROADMAP 15;
  measuring checklists `enclosure/reprint.html`, `enclosure/holders.html`). `enclosure/assembly.html`
  = assembly order + every screw, for the user.
  **Assembled and running 2026-10-29: the build is done.** The user hit
  printing issues with v2 and worked around them (not told yet: ask before
  the next reprint).

## Roadmap
Next tasks live in `ROADMAP.md` as a checklist, one task per session — read it
at the start of a session and tick items off there when done.

## Open questions
- **Battery/accumulator autonomy** (raised 2026-09-17): user wants the option to run
  untethered, at least for short gaps — not fully scoped yet. Leaning toward a small
  LiPo + TP4056 charge module sized as backup/short-gap runtime (keeps the "always
  on" display concept intact) rather than a full multi-day-portable redesign, but
  not decided or ordered. Revisit once the base build works.
  Worked out 2026-09-28 (still not ordered, user will come back to it):
  a bare LiPo + TP4056 won't do: the DevKit's AMS1117 needs ~4.3 V+ on
  VIN and a LiPo gives 4.2-3.0 V, and a TP4056 can't power the load while
  charging. Plan instead: a LiPo UPS/power-bank module with 5 V output and
  pass-through charging (IP5306-type or MH-CD42) -> ESP32 VIN; the case's
  USB-C hole moves to that module (ESP32's own USB stays inside, for
  flashing with the case open). Cell: flat 803040 (~1000 mAh, ~6 h) or
  103450 (~2000 mAh, ~11 h; case maybe 5-10 mm deeper). Place: back-left
  upper corner above the DS3231, beside the knob (~35 x 35 x 20 mm free),
  away from the sensors and not over the ESP32's top vents. Optional
  divider to D34/D35 (ADC1) for a battery level on screen.
  **Parts chosen 2026-09-28; all in hand 2026-10-03, measured, nothing
  wired yet** (specs, sizes and what's still to test: their Homebox
  entries, `parts.py show 103745` / `FM5324` / `USB-C breakout` / `Slide
  switch`):
  - Cell: LiPo 103745, 2000 mAh (~11 h at this build's ~150 mA). Replaces
    the planned Soldered 803160. Doesn't fit the 35 x 35 corner above
    either: needs a new spot (flat on the floor / against the back wall).
  - Charge module (FM5324 chip, not the IP5306 the plan assumed): cell on
    BAT, VOUT -> ESP32 VIN through the switch. The plan relied on IP5306
    behaviour that is still **to test on this board**: auto-off under light
    load (we draw ~150 mA, would be fine); a short VOUT cut when the
    charger is plugged in -> the ESP32 reboots once (accepted if so; RTC
    keeps time); KEY on/off. KEY needn't be reachable from outside: the
    slide switch does on/off.
  - USB-C breakout: the case's USB-C hole. VBUS -> module VIN, GND -> GND,
    rest unconnected. Its CC resistors are what let C-to-C chargers work.
  - JST-PH 2.0 2-pin pigtail -> module BAT/GND, only if the module side
    wants a plug (the cell has one); check red/black polarity against the
    cell before plugging in.
  - Slide switch (VOUT -> ESP32 VIN): an **SS12D10** from the assortment,
    one reserved. The other types there are rated 0.5 A: marginal, since
    this line peaks near 0.6 A (WiFi TX + SCD41 pulse). Also 2x 100k on
    hand for the optional D34 divider.
  - Berrybase equivalents (one-shop order; user wary of LiPos from
    Amazon): module = CHB-214 "4in1 ... 5V / 2A" (same IP5306-type),
    USB-C = Adafruit ADA4090 ("Downstream", has the CC resistors; not
    needed, the PENGLIN one is in hand). Upgrade
    that avoids the plug-in reboot: Adafruit PowerBoost 1000 Charger
    (ADA2465, load sharing, micro-USB). Optional I2C fuel gauge instead
    of the divider: Soldered BQ27441 (SOL-333065).
  - If the plug-in reboot ever bothers: diode-OR (USB-C 5 V and module
    VOUT each through a 1N5819 into ESP32 VIN, ~4.7 V at VIN), or a
    1 F / 5.5 V supercap on VIN (needs inrush limiting). Unplug side not
    checked for a gap.
  - **2026-10-17 review (nothing bought yet; user will report back):**
    - **Plan stays the simple one**: FM5324 + cell + slide switch, accept
      a reboot on plug-in if it happens. Everything below is optional
      polish for that one reboot, not required. The user asked "don't we
      overengineer it?": lead with this, not with the upgrades.
    - **Cell swap**: the Amazon 103745 measures 38.5 mm long where a real
      103745 is ~47 mm, so its 2000 mAh is likely overstated (~1200-1500).
      Candidate replacement: Eckstein "LP103450 2000mAh JST-PHR-2"
      (PKNERGY, datasheet ZB07009: PCM S-8261 + 8205, cut-off 4.28 / 3.0 V,
      >= 1900 mAh, **max 1.5 A charge** and discharge, charge 10-45 C, max
      34.5 x 52.5 x 10.3 mm + 100 mm leads, has UN38.3). The drawing says
      **"Reverse Plug"**: check red/black against the board's +/- before
      the first connection; if swapped, re-pin the PH housing (none of
      the shop's plug adapters is PH to PH). Not yet in Homebox.
    - **Charger upgrade, if wanted** (user rejects micro-USB, so the
      PowerBoost 1000C above is out): Adafruit **4755** (bq24074, USB-C,
      load sharing, 1 A charge default, LOAD out <= 4.4 V) + Adafruit
      **4654** MiniBoost (TPS61023, 5 V / 1 A) into the 5 V pin; the boost
      is needed because the board regulator wants well above 3.3 V
      (DevKit AMS1117 ~4.3 V+, the mini's "73L33" unrated). Cheap
      alternative to the 1N5819 diode-OR: Adafruit **5830** LM66200 ideal
      dual diode (2.5 A, inputs up to 5.5 V), only useful if FM5324 VOUT
      has no gap on unplug.
    - **Ruled out**: DFRobot DFR0559 (load sharing undocumented), Seeed
      LiPo Rider Plus (up to 3 A charge), Waveshare Solar Power Manager
      (D) (SW6106 power-bank chip, 18650-sized), Waveshare Pico UPS (no
      boost, battery-level out), SparkFun 5V/1A booster and Battery
      Babysitter (micro-USB, no load sharing / no 5 V), plain chargers
      (TP4056, Adafruit 4410/1304/1905): no 5 V output.
- **WiFi connect timeout** (done 2026-09-25): `wifi_connect()` waits at most
  `WIFI_CONNECT_TIMEOUT_SECONDS` (15s), then boot shows `WIFI NO`/`NTP NO`/
  `WEATHER NO` and goes to the main screen on RTC time. WiFi keeps retrying
  in the background; the main loop runs NTP (every `NTP_RETRY_SECONDS`) and
  the weather fetch once `wifi_is_connected()`. Offline boot verified with a
  fake SSID; the catch-up once WiFi appears *after* boot was not tested
  on hardware (dropped, not needed).

## Relationship to `esp32` lessons repo
Separate git repo at `~/proj/esp32` (not a sibling of this folder), not a
subfolder of it — this is meant to be a standalone real build, not another
numbered lesson. Reuses concepts learned there (GPIO setup, debounce patterns,
`vTaskDelay` discipline) but doesn't share code.

## Relationship to `esp32-hw-checks`
Sibling folder (`../esp32-hw-checks`), created 2026-09-19: standalone
bring-up/test firmware for verifying boards and modules in isolation before
they're trusted in this firmware. A new sensor gets a check there first; what
each check does and when a part passed is in the part's Homebox entry. It is a git repo
since 2026-10-02 (local only, no remote) with its own `CLAUDE.md`: commit
changes there too.
