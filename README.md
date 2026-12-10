# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 145 — v1.85 — Drive Weather starts now (#42)
`script.js`: `dwRun()` (the drive start is now; each point keeps now + drive time to it; the "No time saved" note is gone; the phone position is used whenever it is on the route). Version 1.84 → 1.85, `script.js?v=91`.
Worked? Yes. Tests: 22 (t32) + 16 (t33): the drive rows start at the current time and run +1 h, +2 h, end. JS errors: 0. Known old-test misses: t32 expected the scheduled landing time as start (now by design), and its home-hidden and version checks were already out of date. The night-time clock fails the same 4 Local Weather checks before and after.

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #48 | Clear cache: a smooth loading bar while the offline copy downloads again | v1.90 |

### #48 Clear cache: a smooth loading bar while the offline copy downloads again
Not yet authorized to build. Jon (2026-12-10; "cash" taken to mean the offline cache behind the Clear cache button in Setup): show a loading bar while the files download again. The number of files is known, so the bar can follow it. It should move across smoothly, not jump one step at a time.
- [ ] **A loading bar under the "Downloading the offline copy again…" line** on the Setup Offline card, with a percent. It fills as files finish: `sw.js` tells the page after each file is saved ("3 of 9"), and the page fills the bar from that count. The file count comes from the same list the download already builds (the page, scripts, styles, fonts and PDF libraries).
- [ ] **Smooth movement:** the bar slides to each new mark over about a third of a second (no jumps), and between marks it keeps creeping slowly toward the next mark, so it never sits still while a file downloads. It never runs past the real count and reaches 100% only when the download is done. Then the existing "✓ Offline copy downloaded again" line shows and the bar disappears. On failure the bar disappears and the existing error line shows.
- [ ] **`sw.js` changes** (the first time since Build 128). The phone fetches the new `sw.js` on its own and the new one starts on its own, but on the first Clear cache after this update the old `sw.js` may still run. It sends no counts, so the bar then creeps on its own and finishes when the download ends. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] The bar uses the app's own cyan look and fits a 390 px phone. *(Added by Claude. Change before authorizing if wanted.)*

## Build Planner

Resolved, built, dropped, or superseded items are not kept here. Their history lives in the Build Log (and `BUILD_LOG_ARCHIVE.md`). Items are numbered (#1, #2, ...); the Queue uses the same numbers.

### #1 Layover speed: parked (Jon: too complex, forget it)
What the real data showed (Builds 98 to 100, Jon's phone, indoors): the phone's own speed is 0.00 on every fix, even while moving; the heading is almost always missing; accuracy is 4 to 48 m; fixes can arrive as duplicates and the first ones jump 40 m or more (a fake 16 mph spike). Standing still, the position drifts smoothly (17 m south and 34 m east in 25 s while the GPS settled, then 3 to 5 m), which looks like slow walking. Replays of the logs: no cutoff separates standing from walking (a 0.3 m/s cutoff shows movement 61% of the time walking and 70% standing; 0.9 m/s: 16% and 51%), and a Kalman filter did no better (walking 10 to 31%, standing 23 to 81%). So GPS alone cannot do it indoors. A trip on a tram or people mover moves the position without steps, so a step counter alone would miss it.
- Idea if ever picked up: the phone's motion sensor (steps, about 2 a second, speed = steps per second x 0.75 m) for walking, plus a long GPS window (15 to 20 s) for trams and movers, 0 otherwise. Needs a recorder with a motion-sensor column and three real logs (standing, walking, tram) before any design. Also worth doing on its own: ignore a fix that jumps far from the previous one.
- Today's state (Build 101): the Ground RTT button is disabled on the Layover step ("Coming soon"). The Layover card code is kept behind the switch `LAYOVER_SPEED_ON` in `script.js`; the info line and the Mark recorder were removed (their history is in Builds 98 to 100).

### #2 Inventory: what Setup and the Trip Wizard really do today (updated after Build 60)
Audit only; nothing here is decided. "Real" = works; "Cosmetic" = looks finished but does nothing real; "Missing" = not built or not designed yet. Setup saves for real (Build 15), trips save (Build 16), and the Wizard's dates and fields are real (Build 18). Builds 35 to 60 added more (see the Build Log: rearrange flights, Import Itinerary, layover calculation, driving and airborne screens). Earlier: remove a flight or stop (Build 21), hotel brand picker and every major chain in the Chain list (Builds 22 and 26), phone formatting (Build 23), a Home step at both ends (Build 29), and steady page height in the Wizard (Builds 30 to 34).

**Setup, what is still missing**
- Real address verification (USPS / CASS) and the nearest-airports suggestion: Step 4, behind the disabled buttons. The airport table (Build 17) and the home address lat/long (Build 54) now exist, so what is left is the suggestion list and the address check.
- Profile details (name, demographics): skipped on purpose, nothing uses them yet. Saved Addresses is dropped (Jon: only home and the home airport are saved, and Setup already holds both; every hotel and destination is different).
- Temperature unit is saved but nothing shows a temperature yet (weather). Speed and Distance units are used on the driving screen (Builds 54, 57).

**Trip Wizard (after Build 60)**
- Real: saved trips with real dates, computed status and progress, active project, create / edit / delete, Past trips, Starts / Ends at home switches, per-trip itinerary that saves, restore checklist; Import Itinerary from .ics, PDF, or pasted text (Build 58); layover calculation with short and bad-order warnings (Builds 59, 60); rearrange flights (Build 42); forms for every step type with real step dates, confirmation numbers, and gentle validation; Add Another Flight / Stop; "Select…" dropdowns fed by Setup; smart times on Uber fields.
- Disabled and labelled "coming soon" (waiting on Step 4 services): Suggest Address, WhatsApp Report, the flight "Auto-Filled via Flight Tracker API" box (Gate only), and the Text Clipboard Parser on the Destination step (it works on Flight, Rental, Hotel, and Uber since Builds 91 and 92).
- Missing: reordering stops (flights can be moved, Build 42).

### #3 Other screens not yet designed
- Aviation weather / delay risk (METAR/TAF), never discussed.
- Airplane Mode / wireless settings deep-link, never revisited after flashlight was cut.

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
