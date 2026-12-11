# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 146 — v1.86 — Weather icons that match the condition, moon phase on clear nights (#41)
`script.js`: `moonIcon()`, `wxIconFor()`, `nwsKind()`, `nwsIcon()`, `nwsIconFor()`, `wxMetarIcon()`; used in `nwsSlotTxt()` (Local Weather and Drive Weather), `waWeatherLine()` (report: storms, snow, then rain in the next 6 hours win over the first hour) and the Airport Weather row head (from the METAR). Version 1.85 → 1.86, `script.js?v=92`. Icons: ☀️ clear, 🌤️ mostly clear or sunny, ⛅ partly, ☁️ cloudy, 🌧️ rain, ⛈️ storms, 🌨️ snow, 🌫️ fog, 💨 windy; clear night 🌑–🌘; a partly cloudy night shows ☁️ (Claude's choice).
Worked? Yes. Tests: 7 (t41, rain and cloud icons on the report and Drive Weather, copy) + clear-night run (🌑 on Dec 10) + 20 (t30) + 8 (t41 extra). JS errors: 0. Not checked: a daytime sun icon in a live run (the test clock was at night); the "windy" and fog icons; the moon phase against a real calendar.

### Build 147 — v1.87 — WhatsApp Report: one update (#43)
`script.js`: `WA_IDS`/`waFresh()`/`waClean()` (new "Next stop" block, unticked, just before End Date; old layouts get it there), `waBuild()` (`leg`, `one`, `flightLines` combine connecting flights; Flight Home only with the last stop ticked; Next line), `waZoneLine()` wording (`- 1 hr`, `+ 2 hr`, `same time`), `waTemp()`/`waCelsius()`, `waDraw()` (Objective Icon box on its row, no note; °C tick on the Weather row; "Combine connecting flights" tick), `waSave()` (`comb`, `c`). `styles.css`: `#waIcon` 2 em + padding, `.wa-x`. Version 1.86 → 1.87, `script.js?v=93`, `styles.css?v=59`.
Worked? Yes. Tests: 18 (t43) + 7 (t43b) + 28 (t38, 7 expected misses: 12 blocks, new zone wording, old copy check) + 16 parser. JS errors: 0. Screenshot checked on a 390 px phone width. Not checked: Flight Home showing on a multi-stop trip when the last stop is ticked (the test trip had no return flight airports; the one-stop trip shows it); a 3-flight chain; a trip with no Setup unit change on a Celsius Setup.

### Build 148 — v1.88 — WhatsApp Report: six speed buttons and "Save as:" (#46)
`script.js`: `waSlots` (six), the load of saved slots (up to six), `waDraw()` (Save row: "Save as:" and six number buttons). `styles.css`: `.wa-slots` wraps, `.wa-slot` one third wide (two rows of three). Version 1.87 → 1.88, `script.js?v=94`, `styles.css?v=60`.
Worked? Yes. Tests: 11 (t46: six buttons, old slots 1 and 3 kept, two rows, no sideways scroll, save to 6, load, empty tap, reload) + 28 (t38, 2 more expected misses that assume three buttons). JS errors: 0. Screenshot checked at 390 px: the six number buttons wrap to a second line.

### Build 149 — v1.89 — WhatsApp Report: "Save to:" button, tap a speed button (#47)
`script.js`: `waSaveOn()`, `waSaveUI()`, `waDraw()` (Save row), the click handler (a speed button saves when Save to: is on, else loads; the numbered save buttons are gone), the name `input` handler. `styles.css`: `.wa-arrow`. Version 1.88 → 1.89, `script.js?v=95`, `styles.css?v=61`.
The replace question reuses the phone's own `confirm()` pop-up (the same pattern as the offline refresh), so it can not hide behind the panel.
Worked? Yes. Tests: 16 (t47: button and arrow, save to empty without a question, load when off, Replace, Cancel keeps the name and highlight, no name = "Layout N", tap on/off, reload). JS errors: 0. Screenshot checked at 390 px. Not run again: the older t38 checks that assume numbered save buttons.

### Build 150 — v1.90 — Clear cache: a smooth loading bar (#48)
`sw.js`: `populate(onStep)` counts files as each is saved and the `refill` message sends `{ progress, total }`. `script.js`: `dl` state, `dlFrame()`, `dlStart()`, `dlEnd()`, the Clear cache handler, a `message` listener. `index.html`: `#dlBar`. `styles.css`: `.dl-bar`, `.dl-fill`, `.dl-pct`. Version 1.89 → 1.90, `script.js?v=96`, `styles.css?v=62`.
The bar eases to each real mark (files saved / 22), at most 80% of the bar per second, and creeps on between marks. It reaches 100% when the download ends, then hides. Without counts from an old `sw.js` it creeps to about 80% and finishes when the download ends.
Worked? Yes. Tests: 10 (t48: bar hidden, shown, 153 frames, biggest jump 1.4% (first run 6.6%, fixed with the speed cap), never backwards, 100% then hidden, note) + 3 (failure: error line, bar gone). JS errors: 0. Screenshot of the Offline card at 50% checked. Not checked: an old `sw.js` running (no counts), a real slow phone network.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #49 | Remove the gate and the Layover Ground RTT button from the app | v1.91 |

### #49 Remove the gate and the Layover Ground RTT button from the app
Not yet authorized to build. Jon (2026-12-11): delete the gate number from the app entirely. A wrong or late gate could cause a missed flight and legal trouble, and he does not want the app showing it at all.
- [ ] **Wizard flight steps:** remove the whole "Auto-Filled via Flight Tracker API" box (its only content is the greyed-out Gate box). Same on Outbound, Return and every flight.
- [ ] **Dashboard flight card:** remove the "GATE: —" part of the line, so it reads `CONFIRMATION: <number>` alone. *(How the line reads after is Claude's pick. Change before authorizing if wanted.)*
- [ ] **Layover step, Ground RTT (Jon, 2026-12-11: never going to do it):** the greyed-out "Ground RTT / Coming soon" button is removed from the Dashboard Layover step. The Layover step itself stays (its flights, times and weather are real). The dead code behind it goes too: `LAYOVER_SPEED_ON`, the layover entries in the Ground RTT list, in `dashRttReason()` and in `dashCompassTarget()`, and the walking mode (`driveWalk()` and what only it uses) if the Layover step was its only user; I check that before removing, and anything shared stays. The compass and Ground RTT tests are run again, since that code is shared. *(Scope of the dead-code removal is Claude's reading of "never going to do it". Change before authorizing if wanted.)*
- [ ] Nothing else changes. The code search found gate in only these two places (no parser, report or import field uses it). The unused `.autofill-box` style is removed too. *(Added by Claude. Change before authorizing if wanted.)*

## Build Planner

Resolved, built, dropped, or superseded items are not kept here. Their history lives in the Build Log (and `BUILD_LOG_ARCHIVE.md`). Items are numbered (#1, #2, ...); the Queue uses the same numbers.

### #2 Inventory: what Setup and the Trip Wizard really do today (re-checked 2026-12-11, after Build 150)
Audit only; nothing here is decided. Checked against the code and the Build Log, not re-tested on a phone.

**Real (works)**
- **Setup:** saves for real; home address lookup (Lookup Address, Nominatim) with latitude and longitude; Suggest Nearest Airport; Home Airport; speed, distance and temperature units (used by the driving screens, the weather cards and the report); backup export and import; Offline status with Clear cache and a loading bar.
- **Trip Wizard:** saved trips with real dates, computed status and progress, create / edit / delete, Past trips, Starts / Ends at home switches, restore checklist; forms for every step type with confirmation numbers and gentle validation; Add Another Flight / Stop; rearrange flights; Import Itinerary from .ics, PDF or pasted text; Text Clipboard Parser on Flight, Rental, Hotel, Uber and Destination; layover calculation with warnings.
- **Dashboard weather:** airport weather rating (METAR/TAF), Local Weather (hotel, Objective, near home), Drive Weather with ESTIMATE ONLY label and weather icons.
- **WhatsApp Report:** tick blocks you can move, stop picker, six speed buttons, bold and italic, connecting flights, Next stop, time zone line, weather with a °C or °F tick.
- **Offline mode:** the app works without a connection once saved.

**Not real yet:** nothing is left in this list. The gate box and the Dashboard gate line are queued for removal (#49). The Layover Ground RTT is dropped for good (Jon, 2026-12-11: never going to do it). The rest moved to Planner #4. (Checked 2026-12-11: a code search for "coming soon", "disabled", "not available", placeholder and demo text, then a scan of every Wizard and Dashboard step in the running app, including a trip with a layover.)

**Greyed out only until it has what it needs (real, not placeholders):** Lookup Address and Suggest Nearest Airport (need a home address), Validated (already done), Copy Address and Ground RTT on Home, Uber Home, Hotel and Objective (need an address), Clear cache (needs the offline copy and a connection), Import buttons (need something to import).
**"Not available yet" messages (real states, not placeholders):** the airport weather line, the forecast beyond about 6 days, offline without a saved forecast, no location permission.
**What I could not check from here:** anything that needs a phone: GPS, compass, the torch, installing the app, and how it looks on your phone's real screen.

### #4 Step 4: the other real-logic items
Jon (2026-12-11): the gate lookup is dropped for good, and the gate is to be removed from the app (queued as #49). Reason: a wrong gate could send him the wrong way through an airport, cause a missed flight, and lead to legal trouble. The airline's own app and the airport screens stay the source for gates. Relay, route map and FAA delays are dropped too. A confirmation number plus last name only works inside an airline's booking system, so there is no lookup from it; pasting an email into Import Itinerary is built (Build 58).

**Still open**
- USPS/CASS address validation (Nominatim "Validated" only finds the position).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today the app stores data in localStorage.
- Compass and cockpit telemetry are live from GPS; still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Reordering stops (flights can be moved; stops cannot).
- Profile details (name, demographics): skipped on purpose, nothing uses them. Saved Addresses: dropped (only home and the home airport are saved).
- A "Coming soon" Text Clipboard Parser button exists in the code as a fallback, but no step reaches it (every step type has a working parser), so it never shows. It can be deleted when someone is in that code.
