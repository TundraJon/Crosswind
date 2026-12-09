# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 135: Local Weather card on the Hotel and Objective steps (completed)
- [x] `script.js`: new Local Weather section: `nwsFetch()`, `nwsGet()` (National Weather Service `/points` once per place, then `forecastHourly`, kept 30 minutes in `crosswindNws`, last copy kept for offline), `nwsDriving()` (Good / Caution / Poor from rain 50%+, thunderstorms, snow or ice, fog, wind 25 mph+, below freezing), `lwDraw()`, `lwLoad()`, `lwUpdate()`. Shown on Hotel and Objective only, from the saved position; "Validate the address to see the weather here." when none. Step date: today = now and the next 6 hours; a later day = 8 AM to 8 PM that day; past or beyond the forecast = a plain message. The step date is the Hotel check-in date for both steps. Temperature and wind follow Setup's units. `index.html` (card), `styles.css` (`.lw-line`). `APP_VERSION` 1.74→1.75, `script.js?v=80`→`81`, `styles.css?v=53`→`54`. The hourly code is shared with #32.
- Worked? Yes. Tests: 25 with stand-in answers (message when not validated and no calls; Hotel Located then 2 calls; place name; Now line; 6-hour range; Caution with rain hours and chance; Good; Poor snow; below freezing; Celsius; later day 8 AM to 8 PM; 9 days out; Refresh makes one call; no call on reopen; hidden on Flight, Home, Rental, Uber, Rental Return; failed fetch shows the offline copy) plus 1 live check of the real service (156 hours for a Kentucky position). JS errors: 0 from the app (1 console line from the test's own blocked network). Screenshot looked at.
- **Not checked:** the card with a real Validated Objective; a place outside the United States (shown as "No forecast"); how it reads on a real phone.

### Build 136: Drive Weather card on the Rental and Rental Return steps (completed)
- [x] `script.js`: new Drive Weather section: `dwRoute()` (OSRM road route and time, kept 30 minutes in `crosswindRoute`; straight line x 1.25 at 50 mph when it fails), `dwOffsets()` (under 1 hour: start and end; else start, each hour, end; 6 at most), `dwAt()` (point along the route), `dwPlan()` (Rental: Airport to Hotel, else Objective; start = Pickup Time, else landing + 45 min; Rental Return: Hotel/Objective to Airport, counted back from the Return Time, else 2 hours before the next flight; no time = from now), `dwRun()`, `dwUpdate()`. Drive time = route time x 1.1. One forecast per point from the Build 135 code (`nwsGet`, `nwsSlotAt`, `nwsDriving`). "ESTIMATE ONLY" label beside the drive time; Driving Good / Caution / Poor; refresh every 30 minutes while the step is open and the drive is under way or starts within 12 hours; Refresh button; when a GPS fix under 10 minutes old exists (from Ground RTT) and it is near the route, the drive is counted from there. `wxLegTimes()` pulled out of `wxAirports()` to share the flight times (same behaviour). `index.html` (card), `styles.css` (`.dw-time`). `APP_VERSION` 1.75→1.76, `script.js?v=81`→`82`, `styles.css?v=54`→`55`.
- Worked? Yes. Tests: 22 on this build with stand-in route and forecasts (message when the hotel is not validated and no calls; 4 points for a 2 h 30 min drive with the exact times; place names; Caution with rain; no calls on reopen; Refresh; the 30-minute timer, using a fast-forwarded clock; a 22-minute drive gets 2 points; route down gives the straight-line estimate with a note; Rental Return card; Airport Weather hidden on Rental and shown on Rental Return; hidden on the other steps; GPS start) plus a re-run of the Build 134 (20) and Build 135 (25) suites after the shared-code change, all passing. Live check earlier today of the route server (real answer, web pages allowed). JS errors: 0 from the app (1 console line from the test's own blocked route server). Screenshot looked at.
- **Not checked:** a live end-to-end run (route plus forecasts together); how the GPS start behaves on a real phone while driving; a drive over 5 hours (spacing rule); a Return Address that differs from the airport (the drive always ends at the airport, as queued).

### Build 137: Drive Weather on the Uber Home and Home steps, from where you are now (completed)
- [x] `script.js`: `dwPlan()` has a "drive home" case for the Uber Home and both Home steps (needs a located Home, else "Validate your home address in Setup to see the weather on this drive."); new `dwHere()` reads the phone's position (fresh when Refresh or the 30-minute timer asks); `dwRun()` starts the drive there, now, to the saved Home position, with "Turn on location to see the weather on the way home." when location is off and "You are home." under about 0.3 mi (483 m); `dwUpdate()` shows the card on those types. Everything else (route, hourly points, ESTIMATE ONLY, Driving rating, 30-minute refresh) is the Build 136 code. No Local Weather card on the Home steps. `APP_VERSION` 1.76→1.77, `script.js?v=82`→`83`.
- Worked? Yes. Tests: 13 new (message when Home is not validated, no calls; "You are here to Home" with the right rows and now as the start; 22-minute ride gets 2 points; first and last Home steps; hidden on Uber and Flight; Airport Weather hidden; "You are home."; the 30-minute refresh reads a new position; location denied message), plus a re-run of the Build 134 (20) and 135 (25) suites, and the Build 136 suite (20 of 22: its 2 "hidden on Home / Uber Home" checks are out of date by design). JS errors: 0 from the app. Found and fixed in testing: Refresh could reuse a 30-second-old position, so Refresh now asks for a fresh one.
- **Not checked:** the real phone's permission prompt and GPS accuracy; the card when the phone is far from the route.

### Build 138: Home steps: Local Weather at home when within 0.3 mi (completed)
- [x] `script.js`: in `dwRun()` the within-0.3-mi case (483 m) now hides the drive card and shows the Local Weather card at the Home position with a "You are home." line (`lwDraw()` takes the Home steps; new `lwDate()`: Uber Home its day, first Home step the trip start, last Home step the trip end); farther away the drive card comes back and Local Weather hides. The 30-minute timer keeps running while at home so the card switches back after you leave. The Local Weather Refresh button on a Home step also reads the position again (found in testing: the drive card's Refresh is hidden while Local Weather shows, so there was no way to switch back by hand). `APP_VERSION` 1.77→1.78, `script.js?v=83`→`84`.
- Worked? Yes. Tests: 16 in the Build 137 suite, updated (3 new: at home shows Local Weather with the line, Now, 6 hours and Driving; drive card hidden; first Home step; moving away brings the drive card back), plus re-runs of Build 135 (25) and Build 134 (earlier, code unchanged). Build 136's suite: 20 of 22 (its 2 "hidden on Home / Uber Home" checks are out of date since Build 137). JS errors: 0 from the app.
- **Not checked:** the switch with a real moving phone; the Local Weather date on a Home step with a saved later date.

### Build 139: Home steps: faster distance-to-home checks (completed)
- [x] `script.js`: new `dwCheck()` / `dwCheckSoon()`: while the Uber Home or a Home step is open and the screen is on, one light position reading every 60 seconds when more than 1 mile from home, every 10 seconds inside 1 mile. It only works out the straight-line distance and decides which card shows; the route and forecasts still refresh every 30 minutes (no fetch at each check). Switch to "You are home" (Local Weather) under 0.3 mi (483 m), back to the drive only past 0.4 mi (644 m); crossing the line runs one full recalculation using the reading the check just made. The drive card shows "· 1.4 mi from home" (Setup's distance unit), updated at each check. No checks on other steps, in the background, or when location is off. `APP_VERSION` 1.78→1.79, `script.js?v=84`→`85`.
- Worked? Yes. Tests: 12 new, using a fast-forwarded clock (distance shown; no change after 30 s far; updated after a minute; checks do not fetch the route; 10-second checks inside 1 mile; switch to home under 0.3 mi; stays at 0.38 mi; back to the drive past 0.4 mi with one route call; no checks on other steps) plus re-runs of Build 137 (16) and 135 (25) and 136 (20 of 22, its 2 old Home checks are out of date by design). JS errors: 0 from the app. Found and fixed in testing: the crossing check asked for the position twice in a row and the second reading failed, so the card showed the "turn on location" message; the check now hands its reading to the recalculation.
- **Not checked:** a real moving phone (the reading speed and accuracy); battery use over a long trip.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #36 | Home steps: position check once a minute everywhere (drop the 10-second check) | v1.80 |
| #37 | WhatsApp Report: tick-box trip report to copy for Jon's wife | v1.81 |

### #36 Home steps: position check once a minute everywhere (drop the 10-second check)
Not yet authorized to build. Jon (2026-12-09): keep the check at once per minute; it is only the weather at his house and it only changes how the weather is shown, not the weather itself. This replaces the 10-second check inside 1 mile from #35 (Build 139).
- [ ] **One check every 60 seconds** while a Home step or Uber Home is open and the screen is on, at any distance. The 10-second step inside 1 mile is removed.
- [ ] **Unchanged:** the 0.3 mi switch to "You are home" and the 0.4 mi switch back; the distance on the drive card (now updated once a minute); the 30-minute route and forecast refresh; no checks on other steps or in the background.
- Files: `script.js` (`dwCheck()` and `dwCheckSoon()` calls, the `DW_MILE_M` use). `APP_VERSION` v1.80. Cache-bust +1 each edited.

### #37 WhatsApp Report: tick-box trip report to copy for Jon's wife
Not yet authorized to build. Jon (2026-12-09): the report is for his wife, who always wants to know where he is, for how long, and what time zone. Replaces the disabled "WhatsApp Report" button (Trip Wizard footer, "coming soon"). **One section** (the hotel is split into pieces, so no second "Where I am" section), and **every line has a tick box**; what is ticked is what is copied.
- [ ] **The button opens a panel** with the tick boxes, a live preview of the exact text, and a **[ Copy ]** button (text to the clipboard, ready to paste into WhatsApp). The ticks are remembered on the phone for next time. WhatsApp bolds with `*stars*`, so headings use stars, not Markdown `#`.
- [ ] **Tick boxes** (the whole trip, every stop):
  - **Flights**: `🛫 10:15 AM Cincinnati, OH → Orlando, FL 12:40 PM 🛬`, one line per flight, each time in that airport's own local time. No date in front (the hotel dates show the days).
  - **Hotel**, with a tick box for each piece: **name** (`🏨 Hotel Name`), **address** (`📍 address`), **City, State** (`🗺️ City, State`), **dates** (`🗓️ Nov 29 - Dec 4`).
  - **Objective**: `🏥 Objective Name, address`. **The icon is changeable (Jon):** a small field next to the Objective tick box holds the icon (default 🏥); he can paste another emoji into it (his objective is a clinic or hospital 95% of the time). Remembered with the ticks. A blank field leaves the icon out. *(Claude's choice for where the field sits.)*
  - **Time zone**: `🕞 Central Time, 1 hr behind home` (the hotel's time zone, from the hotel's saved position; "same time as home", "2 hr ahead" as needed; no Validated hotel: the arrival airport's zone).
  - **Weather**: `☁ 18°C, rain likely 1–4 PM` (the hotel's local weather from the Local Weather code, #31; Setup's temperature unit; left out when no forecast is saved).
- [ ] **A trip with several stops** lists each stop's hotel, objective, time zone and weather in trip order, with the flights between them. *(Claude's choice.)*
- [ ] **Missing information:** a line with nothing to show is left out (no empty "Hotel:"). Confirmation numbers and seats are never in the report.
- **Extras proposed (not in this build unless Jon asks):** (1) a **Send in WhatsApp** button that opens WhatsApp with the text ready (`wa.me` link), so no pasting; (2) a saved "Send to" label per trip.
- Files: `script.js`, `index.html`, `styles.css`; the disabled button and its "coming soon" note are replaced. Cache-bust +1 each edited. `APP_VERSION` v1.81 (if #36 is built first; else v1.80).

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
