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

### #6 Route map on the Drive Weather card (Leaflet)
Idea from Jon (2026-12-09, a suggestion he found: Leaflet + Nominatim + OpenRouteService). Nominatim is already used (address lookup) and OSRM already gives the route (the key-based OpenRouteService stays in #5). The new piece would be a small map of the drive with the weather stops pinned on it. Not designed; nothing is queued.
- **Open questions:** Leaflet must be saved as a file in the repo (no CDN link, the app works offline); the map pictures (tiles) come from the OpenStreetMap servers, need a network, are not meant for heavy app use (a sold app may need a tile service with a key), and need the credit line on the map; the map would be blank offline.

### #5 A small free relay (Cloudflare Worker) for services web pages cannot call
Jon chose this (option 1) over "no server, each user enters a key in Setup". Not designed yet; nothing is queued.
- **Why:** the app is a static page. Some free data has no permission for web pages (no CORS) and some services need a secret key. A relay sits between the app and the service: it adds the missing permission and keeps the key out of the page. Checked live on 2026-12-09: the FAA airport status service (`nasstatus.faa.gov`) and `aviationweather.gov` have no CORS; the National Weather Service API (`api.weather.gov`) has it and needs no relay.
- **What it would unlock:** (1) FAA airport delays (ground stops, ground delay programs, arrival and departure delays, closures) as a real input to the weather delay-risk card (#30); (2) flight tracking by route and date (Planner #4: gate, times, late plane), with the provider's key kept in the relay. Free plans of the flight-data services are small (limits per month) and change; not checked today.
- **Open questions:** which host (Cloudflare Worker was proposed: free at this size; Jon needs one free account and one deploy step); which flight-data provider; what limits and caching keep it free (a Worker can cache the FAA list for a minute for every user); a plain-English line on the card for delays ("FAA: ground stop at BNA until 4 PM"); and what the app does when the relay is down (the weather card still works without it).
- **Gate numbers (Jon asked 2026-12-09):** not confirmed that any free plan includes the gate, or allows HTTPS calls. Gates usually appear only a few hours before departure and change. Jon chose to leave the research until flight tracking is built.
- **Route service key (Jon, 2026-12-09):** for #32, an optional "Route service key" field in Setup, stored only on the phone (try/catch). No key: the free demo route server. Key entered: a keyed route service (for example OpenRouteService). Needs no relay for routes. Open: users must make a free account (friction); the key is visible in the phone's own storage, which is fine because it is the user's own key.
- **Not decided:** nothing will be built until Jon approves the design and says "Build it".

### #4 Step 4: real logic (needs data, API, or hardware)
- Flight tracker auto-fill (Aviationstack or AirLabs, provider not chosen). Notes from a discussion with Jon (parked for when this is built):
  - A confirmation number plus last name only works inside an airline's own booking system; flight-data services do not accept it (they take flight number plus date, or route plus date). Reaching the reservation from outside would mean scraping each airline's site, which is brittle, breaks their rules, and sends the confirmation number and name to a third party.
  - Two ways to avoid typing the flight number: (1) pasting the Concur or airline email text: built as Import Itinerary (Build 58); (2) a route lookup from airline + date + from-airport + to-airport (the airport table in `airports.js` helps), listing candidate flights to pick from, then filling the number, gate, and times (needs internet and an API key). Only (2) is open.
  - Recommendation: route lookup for gates and live times. The app is a static site, so an API key cannot be hidden; each user would enter their own key in Setup (or a small backend proxy is needed). Provider free-tier limits are unchecked.
- USPS/CASS address validation, reused for Hotel/Destination addresses. (The nearest-airports suggestion is built, Build 108.)
- Real airport delays (FAA ground stops and delay programs, `nasstatus.faa.gov`): the data is free but web pages cannot call it (no CORS), so it needs a small relay server: see Planner #5. Weather is queued as #30.
- Text Clipboard Parser for Flight, Rental, and Hotel steps is built (Build 91). Uber is built too (Build 92). Still open: the Destination parser button (queued as #21) and the generic fallback for booking layouts the parser does not recognise (Build 58 limit).
- WhatsApp Report: designed, queued as #37.
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today only `crosswindLastRequest` and `crosswindFavorites` use localStorage.
- Compass and cockpit telemetry are live from GPS (Builds 54, 57; haversine distance done). Still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Wire the Temperature unit where it is shown (weather). Speed and Distance units are wired (Builds 54, 57).
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN, and loyalty IDs before selling.
