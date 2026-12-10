# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 138: Home steps: Local Weather at home when within 0.3 mi (completed)
- [x] `script.js`: in `dwRun()` the within-0.3-mi case (483 m) now hides the drive card and shows the Local Weather card at the Home position with a "You are home." line (`lwDraw()` takes the Home steps; new `lwDate()`: Uber Home its day, first Home step the trip start, last Home step the trip end); farther away the drive card comes back and Local Weather hides. The 30-minute timer keeps running while at home so the card switches back after you leave. The Local Weather Refresh button on a Home step also reads the position again (found in testing: the drive card's Refresh is hidden while Local Weather shows, so there was no way to switch back by hand). `APP_VERSION` 1.77→1.78, `script.js?v=83`→`84`.
- Worked? Yes. Tests: 16 in the Build 137 suite, updated (3 new: at home shows Local Weather with the line, Now, 6 hours and Driving; drive card hidden; first Home step; moving away brings the drive card back), plus re-runs of Build 135 (25) and Build 134 (earlier, code unchanged). Build 136's suite: 20 of 22 (its 2 "hidden on Home / Uber Home" checks are out of date since Build 137). JS errors: 0 from the app.
- **Not checked:** the switch with a real moving phone; the Local Weather date on a Home step with a saved later date.

### Build 139: Home steps: faster distance-to-home checks (completed)
- [x] `script.js`: new `dwCheck()` / `dwCheckSoon()`: while the Uber Home or a Home step is open and the screen is on, one light position reading every 60 seconds when more than 1 mile from home, every 10 seconds inside 1 mile. It only works out the straight-line distance and decides which card shows; the route and forecasts still refresh every 30 minutes (no fetch at each check). Switch to "You are home" (Local Weather) under 0.3 mi (483 m), back to the drive only past 0.4 mi (644 m); crossing the line runs one full recalculation using the reading the check just made. The drive card shows "· 1.4 mi from home" (Setup's distance unit), updated at each check. No checks on other steps, in the background, or when location is off. `APP_VERSION` 1.78→1.79, `script.js?v=84`→`85`.
- Worked? Yes. Tests: 12 new, using a fast-forwarded clock (distance shown; no change after 30 s far; updated after a minute; checks do not fetch the route; 10-second checks inside 1 mile; switch to home under 0.3 mi; stays at 0.38 mi; back to the drive past 0.4 mi with one route call; no checks on other steps) plus re-runs of Build 137 (16) and 135 (25) and 136 (20 of 22, its 2 old Home checks are out of date by design). JS errors: 0 from the app. Found and fixed in testing: the crossing check asked for the position twice in a row and the second reading failed, so the card showed the "turn on location" message; the check now hands its reading to the recalculation.
- **Not checked:** a real moving phone (the reading speed and accuracy); battery use over a long trip.

### Build 140: Home steps: position check once a minute everywhere (completed)
- [x] `script.js`: the position check on the Uber Home and Home steps now runs every 60 seconds at any distance; the 10-second step inside 1 mile and its `DW_MILE_M` constant are removed. Unchanged: the 0.3 mi switch to "You are home", the 0.4 mi switch back, the distance on the drive card (now once a minute), the 30-minute route and forecast refresh. `APP_VERSION` 1.79→1.80, `script.js?v=85`→`86`.
- Worked? Yes. Tests: 12 (the Build 139 suite, changed to the minute timing: no change after 11 s inside 1 mile, updated at the next minute, switches at the minute checks, one route call on the way back; 1 failed check was the test's own stale version number, 1.79, not the app). JS errors: 0.
- **Not checked:** a real moving phone.

### Build 141: WhatsApp Report: a tick-box trip report to copy (completed)
- [x] `script.js`: new WhatsApp Report section: `waBuild()` builds the text from the ticks (`waZoneLine()`, `waWeatherLine()`, `waCityState()`, `zoneOffAt()`, `nwsZone()`); panel with a tick box per line (Flights; Hotel name, address, City/State, dates; Objective with a changeable icon, default 🏥; Time zone; Weather), a live preview and a Copy button; ticks and icon kept on the phone (`crosswindWaReport`). Layout as chosen by Jon: `🛫 10:15 AM City, ST → City, ST 12:40 PM 🛬` (no date), hotel pieces on their own lines, `🕞 Central Time, 1 hr behind home` (hotel's zone from its saved position via the weather service, else the arrival airport's, against the Home Airport), `☁ 18°C, rain likely 1–4 PM` (hotel's forecast, Setup's temperature unit, left out with no forecast). Lines with nothing to show are left out; confirmation numbers and seats are never included. Several stops are listed in trip order, return flights last. `nwsFetch()` now also keeps the time zone with the forecast address. `index.html` (panel; the disabled button and its "coming soon" note replaced), `styles.css`. `APP_VERSION` 1.80→1.81, `script.js?v=86`→`87`, `styles.css?v=55`→`56`.
- Worked? Yes. Tests: 20 (button enabled; the exact lines; each tick removes only its line; icon change and blank icon; empty state and Copy with nothing; ticks and icon remembered after a reload; Copy puts exactly the preview on the clipboard; Setup temperature unit; hotel not validated: zone from the airport, no weather) plus re-runs of the Build 135 (25), 136 (20 of 22; its 2 old "hidden on Home" checks are out of date since Build 137) and Build 137 (16) suites and the 16 parser tests. JS errors: 0. Screenshot looked at.
- **Not checked:** a trip with two or more stops; a half-hour time zone; pasting into the real WhatsApp (emoji look); an Android WebView clipboard permission.

### Build 142: WhatsApp Report: modular blocks, stop picker and 3 speed buttons (completed)
- [x] `script.js`: the report is now 11 blocks (Start Date, Flight out, Hotel Name, Hotel Street, Hotel City/State, Hotel Dates, Objective, Timezone, Weather, End Date, Flight Home), each with a tick box and ▲ ▼ buttons, plus "Reset order" (`waFresh()`, `waClean()`, `waBuild()` rebuilt; new `waStopLines()`, `waStreet()`, `waCurStop()`, `waDraw()`). Output follows the order; the stop blocks of each ticked stop are written together at the first stop block's place, a blank line between stops. With 2 or more stops a "Stops to report on" row; only the stop the Dashboard is on is ticked when the panel opens; Flight out lists only the ticked stops' flights. Timezone shows one clock per hour of difference (🕐 to 🕕, 🕛 same time as home; "ahead of home" for zones east of home). Three speed buttons: tap loads a saved layout (blocks, order and icon, not the stops), "Save this layout to 1/2/3" with a name of up to 12 characters; everything kept on the phone (`crosswindWaReport`, version 2; the Build 141 ticks carry over). Start and End Date start unticked (my choice, to keep the report light). Flight Home shows only when the trip ends at home. `index.html` (no markup change in the panel shell; version numbers), `styles.css`. `APP_VERSION` 1.81→1.82, `script.js?v=87`→`88`, `styles.css?v=56`→`57`.
- Worked? Yes. Tests: 28 (3 empty speed buttons; 11 blocks in order; default ticks; no Stops row with one stop; every line; moving a block changes the output; Reset order; end buttons disabled; Start/End Date; clocks 🕑 / 🕛 for a Pacific and a Central home; two stops: only the current stop ticked, both in trip order with a blank line, only stop 1; Save to 1 with a name, a default name for slot 2; tap a slot restores order and ticks and leaves the stops alone; empty slot message; everything after a reload; icon; Copy; the old Build 141 ticks carry over) plus the Build 135 (25) and Build 137 (16) suites, the 16 parser tests. JS errors: 0. Screenshot looked at. The Build 141 test file no longer applies (panel changed).
- **Not checked:** the speed buttons and ▲ ▼ on a real phone (touch size looked fine in the screenshot); a trip with three or more stops; the real WhatsApp. **Test-clock note:** when the test machine's clock is past midnight UTC, the Local Weather suites report "This day has passed" because the test trip's day is the Eastern calendar day; with an Eastern clock all pass.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #39 | WhatsApp Report: the Weather block finds a place, and the preview says what is missing | v1.83 |
| #40 | WhatsApp Report: bold and italic formatting, and the airline name on flights | v1.84 |

### #39 WhatsApp Report: the Weather block finds a place, and the preview says what is missing
Not yet authorized to build. Jon (2026-12-10): selecting Weather does nothing in the report. Cause: the Weather block (Build 141/142) uses only the hotel's saved map position, so with no green "Validated" hotel the line is silently left out. Jon chose option 1.
- [ ] **Where the weather comes from, in order:** (1) the stop's **Hotel**, if its address is Validated; (2) else the stop's **Objective**, if Validated; (3) else **where the phone is now** (one position reading when the preview is built; the same location permission as the Home steps). The first one that works is used. No position at all (none Validated, location off or denied): no line.
- [ ] **The preview says what is missing.** Under the preview (not part of the copied text) a small grey note lists every ticked block that wrote no line, with the reason when known, for example "Not in the report: Weather (no Validated hotel or Objective, location is off)". When a fallback is used the note says where the weather is from: "Weather is from the Objective." / "Weather is from your phone's location." *(Claude's choice for the wording and for putting it in the preview only.)*
- [ ] **The Weather block is always the current weather (Jon, 2026-12-10: "it makes sense to show current weather, not days in the future/past").** The stop's dates no longer matter: it shows now and the next 6 hours at the chosen place, on day 1, day 3 or a trip 30 days away. (Today, Builds 141/142: a check-in day in the past already shows now; a check-in day in the future looks for that day's forecast, which is why a stop 30 days out showed nothing, the service forecasts only about 6 days.) This removes the 8 AM to 8 PM day rule from the report; the Local Weather card on the Hotel and Objective steps (#31) is not changed.
- [ ] **The copied line does not change:** `☁ 18°C, rain likely 1–4 PM`, Setup's temperature unit. The phone-location fallback now applies on any day.
- [ ] **Other blocks:** the same missing-line note covers every ticked block (for example "Hotel Name (no hotel name entered)").
- Files: `script.js` (`waWeatherLine()`, `waStopLines()`, `waBuild()`, `waPreview()`), `index.html`, `styles.css`. Cache-bust +1 each edited. `APP_VERSION` v1.83.

### #40 WhatsApp Report: bold and italic formatting, and the airline name on flights
Not yet authorized to build. Jon (2026-12-10): the report has no special formatting; he suggested bold for the airline, hotel and objective names and italic for the flight's cities. He wants the airline name added to the flights, but not the flight number ("I can't imagine she would want the flight number"). Best built after #39.
- [ ] **WhatsApp formatting** (applies only once the text is pasted into WhatsApp): `*bold*` for the **airline name**, the **hotel name**, the **objective name** (the name only, not its address) and the **time zone name** ("Central Time"); `_italic_` for the flight's **From and To city and state**. Street, dates, times and weather stay plain. *(The time zone bold is Claude's addition. Change before authorizing if wanted.)*
- [ ] **The airline on the flight line:** `*Southwest* 🛫 10:15 AM _Cincinnati, OH_ → _Orlando, FL_ 12:40 PM 🛬`, from the flight's Airline field, the name only, no flight number. A flight with no airline saved shows no name (the line starts at 🛫).
- [ ] **A "WhatsApp formatting" tick box** (default on, remembered, one setting for the whole report, not stored in the three speed buttons). Off: the same lines with no stars or underscores (for pasting somewhere that would show them). The airline name stays.
- [ ] **The preview shows the formatting** as it will look in WhatsApp (bold and italic text, no stars); the copied text carries the stars and underscores.
- [ ] **Safety:** the characters `*`, `_`, `~` and the backtick are removed from names when formatting is on, so a hotel called "Joe's_Inn" cannot break the bold. An empty name writes no stars.
- Files: `script.js` (`waBuild()`, `waStopLines()`, `waPreview()`, the tick), `index.html`, `styles.css`. Cache-bust +1 each edited. `APP_VERSION` v1.84.

## Build Planner

Resolved, built, dropped, or superseded items are not kept here. Their history lives in the Build Log (and `BUILD_LOG_ARCHIVE.md`). Items are numbered (#1, #2, ...); the Queue uses the same numbers.

### #1 Layover speed: parked (Jon: too big for a fun feature)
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
