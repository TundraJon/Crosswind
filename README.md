# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 142: WhatsApp Report: modular blocks, stop picker and 3 speed buttons (completed)
- [x] `script.js`: the report is now 11 blocks (Start Date, Flight out, Hotel Name, Hotel Street, Hotel City/State, Hotel Dates, Objective, Timezone, Weather, End Date, Flight Home), each with a tick box and ▲ ▼ buttons, plus "Reset order" (`waFresh()`, `waClean()`, `waBuild()` rebuilt; new `waStopLines()`, `waStreet()`, `waCurStop()`, `waDraw()`). Output follows the order; the stop blocks of each ticked stop are written together at the first stop block's place, a blank line between stops. With 2 or more stops a "Stops to report on" row; only the stop the Dashboard is on is ticked when the panel opens; Flight out lists only the ticked stops' flights. Timezone shows one clock per hour of difference (🕐 to 🕕, 🕛 same time as home; "ahead of home" for zones east of home). Three speed buttons: tap loads a saved layout (blocks, order and icon, not the stops), "Save this layout to 1/2/3" with a name of up to 12 characters; everything kept on the phone (`crosswindWaReport`, version 2; the Build 141 ticks carry over). Start and End Date start unticked (my choice, to keep the report light). Flight Home shows only when the trip ends at home. `index.html` (no markup change in the panel shell; version numbers), `styles.css`. `APP_VERSION` 1.81→1.82, `script.js?v=87`→`88`, `styles.css?v=56`→`57`.
- Worked? Yes. Tests: 28 (3 empty speed buttons; 11 blocks in order; default ticks; no Stops row with one stop; every line; moving a block changes the output; Reset order; end buttons disabled; Start/End Date; clocks 🕑 / 🕛 for a Pacific and a Central home; two stops: only the current stop ticked, both in trip order with a blank line, only stop 1; Save to 1 with a name, a default name for slot 2; tap a slot restores order and ticks and leaves the stops alone; empty slot message; everything after a reload; icon; Copy; the old Build 141 ticks carry over) plus the Build 135 (25) and Build 137 (16) suites, the 16 parser tests. JS errors: 0. Screenshot looked at. The Build 141 test file no longer applies (panel changed).
- **Not checked:** the speed buttons and ▲ ▼ on a real phone (touch size looked fine in the screenshot); a trip with three or more stops; the real WhatsApp. **Test-clock note:** when the test machine's clock is past midnight UTC, the Local Weather suites report "This day has passed" because the test trip's day is the Eastern calendar day; with an Eastern clock all pass.

### Build 143 — v1.83 — WhatsApp Report: Weather finds a place, and the preview says what is missing (#39)
`script.js`: `waWeatherLine()` (now always current weather: hotel, else Objective, else phone via `dwHere()`), `waStopLines()`, `waBuild()`, `waPreview()`; `index.html`: `#waNotes`. Version 1.82 → 1.83, `script.js?v=89`, `styles.css?v=58`.
Worked? Yes. Tests: 41 (t39 8, t39b 5, t38 28). JS errors: 0. Not checked: Objective as the weather source (needs a Validated Objective); the "outside the US" and "offline" notes.

### Build 144 — v1.84 — WhatsApp Report: bold and italic, and the airline name (#40)
`script.js`: `waWrap/waB/waI`, `waBuild()` flight line, `waStopLines()` (hotel and Objective name), `waZoneLine()`, `waPreview()` (renders bold and italic), copy uses the raw text, `waDraw()` + `waSave()` (new "WhatsApp formatting" tick, default on, remembered). Version 1.83 → 1.84, `script.js?v=90`. No CSS change.
Worked? Yes. Tests: 14 new (t40) + 28 old (t38). JS errors: 0. The two old t38 checks that failed expected the old flight line and plain copy; the new behavior is correct. Names have `*`, `_`, `~` and backtick removed, formatting on or off. Not checked: pasting into WhatsApp itself.

### Build 145 — v1.85 — Drive Weather starts now (#42)
`script.js`: `dwRun()` (the drive start is now; each point keeps now + drive time to it; the "No time saved" note is gone; the phone position is used whenever it is on the route). Version 1.84 → 1.85, `script.js?v=91`.
Worked? Yes. Tests: 22 (t32) + 16 (t33): the drive rows start at the current time and run +1 h, +2 h, end. JS errors: 0. Known old-test misses: t32 expected the scheduled landing time as start (now by design), and its home-hidden and version checks were already out of date. The night-time clock fails the same 4 Local Weather checks before and after.

### Build 146 — v1.86 — Weather icons that match the condition, moon phase on clear nights (#41)
`script.js`: `moonIcon()`, `wxIconFor()`, `nwsKind()`, `nwsIcon()`, `nwsIconFor()`, `wxMetarIcon()`; used in `nwsSlotTxt()` (Local Weather and Drive Weather), `waWeatherLine()` (report: storms, snow, then rain in the next 6 hours win over the first hour) and the Airport Weather row head (from the METAR). Version 1.85 → 1.86, `script.js?v=92`. Icons: ☀️ clear, 🌤️ mostly clear or sunny, ⛅ partly, ☁️ cloudy, 🌧️ rain, ⛈️ storms, 🌨️ snow, 🌫️ fog, 💨 windy; clear night 🌑–🌘; a partly cloudy night shows ☁️ (Claude's choice).
Worked? Yes. Tests: 7 (t41, rain and cloud icons on the report and Drive Weather, copy) + clear-night run (🌑 on Dec 10) + 20 (t30) + 8 (t41 extra). JS errors: 0. Not checked: a daytime sun icon in a live run (the test clock was at night); the "windy" and fog icons; the moon phase against a real calendar.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #43 | WhatsApp Report: one update (icon box, connecting flights, time zone wording, Flight Home fix, Next stop, temperature scale) | v1.87 |

### #43 WhatsApp Report: one update (icon box, connecting flights, time zone wording, Flight Home fix, Next stop, temperature scale)
Not yet authorized to build. Jon (2026-12-10): put the objective icon on the same row as the Objective tick, and drop only the note "paste any emoji, or clear it for none" (the "Icon" label stays).
- [ ] The icon box (`#waIcon`) moves into the Objective block's own row, between the label and the ▲ ▼ buttons, and keeps its "Icon" label. Only the note text "paste any emoji, or clear it for none" is removed. The box gets narrower: 2 em of text space (two times the font size) plus its own padding, instead of the 64 px it is now (Jon, 2026-12-10). Enough for one emoji (1.25 em) and it takes less room on a small phone. Same saved value, same output. *(Added by Claude. Change before authorizing if wanted.)*
Jon (2026-12-10): #43 and #44 are one update, both for the WhatsApp Report; built as one build (v1.87).
**Part 2: connecting flights.** Jon: when he changes planes, the report should not need one line per flight. Option 2 chosen, with a tick box to switch between the two versions.
- [ ] **A "Combine connecting flights" tick box** in the report panel (next to the WhatsApp formatting tick). Default on. Remembered, one setting for the whole report, not stored in the three speed buttons. Off: one line per flight, exactly as today. *(Default on is Claude's pick. Change before authorizing if wanted.)*
- [ ] **On: two lines per trip leg** (Jon chose, 2026-12-10):
  `*Delta* 🛫 6:00 AM _Cincinnati, OH_ 🧳🧳 _Orlando, FL_ 6:50 PM 🛬`
  `🧳 Layovers: (Atlanta, GA)+(Denver, CO)`
  Line 1: first departure time, first city, one 🧳 for each layover in place of the arrow, last city, last arrival time. Line 2: each layover city and state in brackets, joined with a plus sign and no spaces (Jon, 2026-12-10). No \"(2 stops)\" text: the bags and line 2 say it. One change of plane = one 🧳 and `🧳 Layovers: (Atlanta, GA)`. A single flight with no change looks exactly as now: arrow, one line, no 🧳. Applies to Flight out and Flight Home. The layover city is italic only on line 1's ends as now; line 2 is plain. *(Plain line 2 is Claude's choice. Change before authorizing if wanted.)*
- [ ] **Airlines:** each airline once, in order, comma separated (`*Delta, United*`), inside one bold span; a flight with no airline saved adds no name. The formatting tick still controls the stars and underscores. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] **Flights only join when they connect:** a flight joins the one before it only if it leaves from the city the last one arrived in. Otherwise it stays on its own line. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] Layover times are not shown on the combined line (the tick box off shows every time).
**Part 3: time zone wording.** Jon (2026-12-10): change the Timezone line from `🕐 Central Time, 1 hr behind home` to `🕐 Central Time, - 1 hr`.
- [ ] Behind home: `🕐 Central Time, - 1 hr`. Ahead of home: `🕑 Eastern Time, + 2 hr`. *(Plus sign for ahead is Added by Claude. Change before authorizing if wanted.)*
- [ ] Same time as home: `🕛 Central Time, same time` (the \"as home\" dropped). *(Added by Claude. Change before authorizing if wanted.)*
- [ ] The clock emoji, the bold zone name and the half-hour zones (e.g. `- 9.5 hr`) work as now.

**Part 4: Flight Home only with the last stop (was #44).** Jon: with several stops, a report for one stop also ended with the flight home, which is wrong for that week.
- [ ] **Flight Home shows only when the last stop is ticked** in the stop picker (and the trip ends at home, as now). One-stop trips are unchanged, since the first stop is also the last.
- [ ] A ticked Flight Home block that is hidden for this reason is listed in the grey note under the preview: "Flight Home (the last stop is not ticked)".
- [ ] End Date is not changed. *(Left alone on purpose: Jon did not ask. It shows on every report today.)*

**Part 5: Next stop tick box (was #45).** Jon: a tick box to include the Next line.
- [ ] **A new block, "Next stop,"** in the Blocks list with the other tick boxes, so it can be moved up and down and saved in the three speed buttons. Default off. Sits just before End Date in the default order. *(Default off and default place are Claude's picks. Change before authorizing if wanted.)*
- [ ] **The line:** `➡️ Next: Phoenix, AZ, Jan 18`. The next stop's hotel city and state, then the day it starts (its hotel check-in day, same style as Hotel Dates). If there is no hotel city, the next stop's Objective name is used. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] **Only on stops that have a stop after them.** The line follows the last ticked stop. The last stop writes no line, and the grey note says why: "Next stop (this is the last stop)". Several stops ticked: one line, after the last ticked stop, only if that stop is not the final one. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] Old saved layouts get the new block added at its place, unticked.

**Part 6: temperature scale on the Weather row.** Jon (2026-12-10): a tick box on the same row as Weather to choose Fahrenheit or Celsius for the report.
- [ ] **A "°C" tick box on the Weather block's own row** (same place as the Objective icon box). Ticked = Celsius, unticked = Fahrenheit. It changes the report only, not the Setup temperature unit or the weather cards. *(One box with a °C label is Claude's reading of "a tick box to choose". Change before authorizing if wanted.)*
- [ ] Remembered, one setting for the whole report, not stored in the three speed buttons. Until it is first changed it follows the Setup temperature unit. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] The line changes only in the number and unit: `🌧️ 18°C, rain likely 1–4 PM` or `🌧️ 64°F, rain likely 1–4 PM`.

Jon (2026-12-10): #43, #44 and #45 are one update, built as one build (v1.87).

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
