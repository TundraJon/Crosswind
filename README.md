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

_Empty — nothing queued right now._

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

**Not real yet: the full list** (checked 2026-12-11: a code search for "coming soon", "disabled", "not available", placeholder and demo text, then a scan of every Wizard and Dashboard step in the running app, including a trip with a layover)
1. **Flight Tracker box:** every flight step in the Wizard shows "Auto-Filled via Flight Tracker API" with a greyed-out Gate box that holds "—". It does nothing. Waiting on Planner #4 (and #5).
2. **Layover step, Ground RTT:** the Dashboard Layover step shows the Ground RTT button greyed out with "Coming soon". The code is kept behind the off switch `LAYOVER_SPEED_ON`. Dropped (Planner #1, removed).
3. **Real address verification (USPS / CASS):** not built. Address lookup (Nominatim, "Validated") is real; it only finds the position.
4. **Profile details (name, demographics):** skipped on purpose; nothing uses them. Saved Addresses: dropped.
5. **Reordering stops:** not built (flights can be moved).
6. **Text Clipboard Parser "Coming soon" button:** the code has this fallback, but no step reaches it (every step type has a working parser), so it never shows.

**Greyed out only until it has what it needs (real, not placeholders):** Lookup Address and Suggest Nearest Airport (need a home address), Validated (already done), Copy Address and Ground RTT on Home, Uber Home, Hotel and Objective (need an address), Clear cache (needs the offline copy and a connection), Import buttons (need something to import).
**"Not available yet" messages (real states, not placeholders):** the airport weather line, the forecast beyond about 6 days, offline without a saved forecast, no location permission.
**What I could not check from here:** anything that needs a phone: GPS, compass, the torch, installing the app, and how it looks on your phone's real screen.

### #4 Flight gate numbers (and the other Step 4 items): parked
Jon (2026-12-11): leave the gate lookup parked. Nothing to do unless he picks it up again.
Why (Jon, 2026-12-11): he does not want a gate in the app he cannot rely on. A wrong gate sends him the wrong way through an airport (gate 47 shown, real gate 1, a 15-minute walk the other way). Gates change often, and free services show them late or only as estimates. Leaning toward dropping the gate lookup for good; the airline's own app and the airport screens stay the source for gates.
Jon (2026-12-11): wants to see the gate a flight leaves from, but it is not 100% required. No relay and no route map (both dropped, together with FAA delays, which needed the relay). If a free lookup from the page itself does not work, it is not worth having.

**Gate lookup: what the research found (2026-12-11, from search results and the providers' own pages; not tested live, this session's network blocks those hosts)**
- Every service below needs an API key. A static page cannot hide one, so the key would be one the user enters in Setup and keeps on the phone (Jon proposed this earlier; no server needed).
- **Aviationstack:** free plan 100 requests a month (older pages say 500, so the official page is the one to trust); free plan is for non-commercial use. HTTPS on the free plan is unclear: its official docs say HTTPS needs the Basic plan, its newer getting-started page says it does not. Without HTTPS, a page served over https cannot call it (the browser blocks it). Gate and terminal fields were not confirmed.
- **AirLabs:** its schedules call lists departure terminal and gate, described as estimated values. The free plan's request limit was not confirmed, and the gate fields may not be free-plan fields. Free keys may be capped at 50 rows per airport query. One report says new sign-ups were on a waiting list.
- **AeroDataBox (RapidAPI):** one source says a free basic tier with a hard limit of about 700 requests a month, not confirmed. Gate and free-plan terms not confirmed.
- **FlightAware AeroAPI:** lists actual gate and terminal as a data type. The Personal tier gives up to $5 of free usage a month and is for personal or academic use only, with a rate limit of about 10 result sets a minute. Whether the Personal tier includes the gate was not confirmed. It would likely be the closest fit for one user's few lookups.
- **Not verified for any of them:** whether a web page may call the service directly (CORS). That decides everything, and it can only be tested with a real key from a real browser. Gates usually appear only a few hours before departure and change often, so even a working lookup often shows nothing until the day.
- **Next step if Jon wants to go on:** sign up for one free key (AeroAPI Personal or Aviationstack), test one call from a page, and see whether it answers, includes the gate, and allows web pages. Nothing is built.
- A confirmation number plus last name only works inside an airline's own booking system; flight-data services take a flight number plus date, or a route plus date. Scraping an airline's site is brittle, breaks their rules, and sends the confirmation number to a third party. Pasting an email into Import Itinerary is already built (Build 58); a route lookup (airline, date, from and to airports) listing candidate flights is the open idea.

**Other Step 4 items still open**
- USPS/CASS address validation (Nominatim "Validated" only finds the position).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today the app stores data in localStorage.
- Compass and cockpit telemetry are live from GPS; still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN and loyalty IDs before selling.
