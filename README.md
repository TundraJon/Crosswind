# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 129: Privacy fix: real street removed from a code comment (completed)
- [x] `script.js`: one comment used a real street as its example; now an invented one (`100 Sample Ln`). No behaviour change. `APP_VERSION` 1.68→1.69, `script.js?v=72`→`73`. The old text is still in git history (Build 127 commit).
- Worked? Yes. Tests: 1 (syntax check; version label by the same code path). JS errors: not measured (a comment changed).

### Build 130: Located address: the button becomes a green "Validated" button (completed)
- [x] `script.js`: `setLookupBtn()`/`lookupBtnHTML()` set the button on all four addresses: "📍 Lookup Address", or once Located a green, untappable "📍 Validated" (exact) / "🛣️ Validated" (street only); a saved yes/no `street` value (Home profile `addrStreet`, Hotel and Objective `street`, rental `retStreet`; old positions count as exact); the separate Setup badge and its code removed. `styles.css`: `.suggest-btn.validated`. `index.html`: badge removed. `APP_VERSION` 1.69→1.70, `script.js?v=73`→`74`, `styles.css?v=50`→`51`.
- Worked? Yes. Tests: 53 (14 new: all four addresses exact and street-only, green text and outline, kept after a reload, edit goes back to Lookup Address; plus the 29 and 10 earlier address checks re-run with badge checks changed to button checks). JS errors: 0 (page and console). Screenshot of the Home card looked at: green outlined "📍 Validated".
- **Not checked:** the 🛣️ icon's look on the phone's emoji font; the live map.

### Build 131: The unit goes between commas in a cleaned-up address (completed)
- [x] `script.js`: `withUnit()` now puts the unit after the street between commas, first letter capitalized ("100 Sample Lane, Unit 4, Orlando, FL 32801"); no comma after the street → the unit goes at the end after a comma. One function, so the automatic lookup and the list pick on all four addresses both change. `APP_VERSION` 1.70→1.71, `script.js?v=74`→`75`.
- Worked? Yes. Tests: 60 (7 new: lowercase suite, Ste, #12, two unit parts, no unit, list pick with Apt, kept after reload; plus the 53 earlier address checks re-run with the new format; one first-run fail was an old version number in a test). JS errors: 0 (page and console).
- **Not checked:** the live map.

### Build 132: Fix: a hotel the map spells differently now falls back to the name (completed)
- [x] `script.js`: `geocodeAddress()` takes the place's name; when the address search finds nothing it searches once more, in the same queue, with the name (Exp → Express, Stes → Suites, in the search only) plus the city, state and zip from the address (`nameQuery()`, `cityPart()`). Hotel and Objective pass their name, on the automatic check and on the Lookup Address button; Home and Return Address have none. One answer is Located (usually "street only", number and unit kept), several go to the list. `APP_VERSION` 1.71→1.72, `script.js?v=75`→`76`.
- Worked? Yes. Tests: 76 (16 new, stand-in answers with invented names: second search runs only when the first finds nothing, spelled-out name, unit kept, no-comma address, no name = one search, name finds nothing, two far answers and the list pick, Objective, Home unchanged; plus the 60 earlier address checks re-run). JS errors: 0 (page and console). Two first-run fails were test timing (a background search from the imported trip, and a field-leave search).
- Checked live on 2026-12-09 (map access opened for this session): the map finds a hotel by "name + town + state" and by the spelled-out "Express Suites"; "Exp Stes" alone finds nothing, which is why the spelling-out is in. The map's typo tolerance is none ("Sampleton" does not find "Sample Ton"); Photon and the US Census lookup were tried and do not fix it. 
- **Not checked:** the app's own requests against the live map (the test runs use stand-in answers).

### Build 133: Airport Weather card on the Dashboard (completed)
- [x] `script.js`: new Airport Weather section (`wxFetch`, `wxScan`, `wxTaf`, `wxTags`, `wxDraw`, `wxLoad`, `wxUpdate`): one row per airport of the active trip with the METAR tag (VFR / MVFR / IFR / LIFR), observation age ("old" after 90 min), plain-English heads-up tags ("now" for a flight within 3 hours, "forecast, 4 to 6 PM" for the hour either side of each flight, else the whole TAF), and tap-open details (wind, visibility, ceiling, temperature in Setup's unit, pressure, raw METAR and TAF). Data from `api.weather.gov` (checked live: web pages are allowed). One fetch per airport per 5 minutes while the Dashboard is open, Refresh button, last answer kept on the phone (`crosswindWx`). Some stations (checked live: KCVG) send numbers but no METAR text: the same words are built from the numbers and labelled. When one flight at an airport has a covered time, the "whole forecast" stand-in tags are dropped. `index.html` (card), `styles.css` (card rules). `APP_VERSION` 1.72→1.73, `script.js?v=75`→`79` (4 pre-push edits), `styles.css?v=51`→`52`.
- Worked? Yes. Tests: 31 (22 with stand-in answers: both airports, tags, colours, age and "old", windows around the flight, details, Setup temperature unit, 5-minute cache, Refresh, failed fetch and offline copy, reload with no network, no arrival time, built-from-numbers; 2 against the live service, which found real weather for MCO and CVG; plus 7 earlier address checks and a Dashboard step check). JS errors: 0 in the live run and the other suites; 4 "Failed to load resource" console lines in the stand-in run, from its deliberately blocked network (the app showed the saved copy as planned). Screenshot looked at.
- **Not checked:** Alaska and Hawaii airports (shown as "No report" by design); a TAF with unusual groups; how the card reads on a real phone.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #30 | Airport Weather card in plain English, with a weather delay-risk rating | v1.74 |
| #31 | Local weather on the Rental, Hotel and Objective steps (driving in rain) | v1.75 |

### #30 Airport Weather card in plain English, with a weather delay-risk rating
Not yet authorized to build. Jon (after Build 133): the card is not helpful as it is; make it English, with an interpretation rating for delay. This replaces the tags and codes as what the card leads with. The data source and fetching stay as built.
- [ ] **A rating per flight, in words and colour.** "Weather delay risk: Low (green), Moderate (amber), High (red), Very high (purple)". One per airport and flight there (a departure from it, an arrival at it), for the step shown, for the hour either side of the flight time, using the forecast (TAF) and, for a flight within 3 hours, the weather now (METAR). *(Claude's scale and rules below. Change before authorizing if wanted.)*
- [ ] **A sentence a person can read.** For example: "BNA, landing about 7:50 PM: thunderstorms and low clouds are forecast. Expect holding or a late landing. Allow extra time." / "CVG, leaving 6:40 PM: clear skies and light wind. Weather should not delay this flight." Built from fixed sentence templates, one part per condition, with advice for a departure ("delays or cancellations possible") or an arrival ("holding, diversion or a late arrival possible"). No codes in the sentence.
- [ ] **Only on the steps where the airport matters (Jon, 2026-12-09: no airport weather at the Rental, Hotel or Objective steps).** The card shows on these steps only, each for its own airport: **Flight and Return Flight:** the flight's From and To. **Layover:** the layover airport. **Uber (to the airport) and Rental Return, because they lead straight to a flight (Jon's addition):** the airport the next flight leaves from, shown for that departure only (the rating, sentence and heads-up use that flight's departure time). For the Uber step that is the first flight of the trip; for a Rental Return it is the first flight after that stop (the next stop's first flight, or the first return flight). If there is no next flight, the card is hidden. On every other step (Home, Rental, Hotel, Objective, Uber Home) it is hidden. *(Today, Build 133, it shows on every step.)*
- [ ] **One line at the top of the card:** "Weather delay risk for this flight: Moderate", the worst of the departure and the arrival shown, with the airport that causes it. A flight already past: "This flight is past."
- [ ] **Points rule (Claude's):** thunderstorms 3; freezing rain, ice or pellets 3; snow 2; low-clouds-or-fog category IFR 2, LIFR 3; strong wind 1 (30 knots or more, or gusts 35 or more: 2); wind shear 1. A condition that appears only in a TEMPO or PROB part ("possible") counts one point less, but at least 1. Total 0 to 1 Low, 2 to 3 Moderate, 4 to 5 High, 6 or more Very high.
- [ ] **No flight time saved:** the rating uses the next 12 hours of the forecast, and the sentence says "no flight time saved, next 12 hours". *(Claude's choice: the whole 30-hour forecast would overstate the risk.)*
- [ ] **Raw details stay, hidden:** the old tags, the numbers (wind, visibility, ceiling, temperature, pressure) and the raw METAR and TAF move under a "Details" tap on each airport, for anyone who wants them. The colour tag (VFR / IFR) moves there too.
- [ ] **Honesty line on the card:** "A rule-of-thumb rating from the weather only. It cannot see airline, crew or air-traffic-control delays. Check your airline app. Not for flight planning." The rating is never shown as a prediction of minutes.
- Files: `script.js` (`wxRate()`, `wxSentence()`, the card drawing), `styles.css`. Cache-bust +1 each edited. `APP_VERSION` v1.74. Tests use stand-in weather text for each rule and one live check.

### #31 Local weather on the Rental, Hotel and Objective steps (driving in rain)
Not yet authorized to build. Jon (2026-12-09): the airport weather is no use at the Rental, Hotel and Objective steps, but basic weather there would show whether he will be driving in rain. A separate card from #30, shown on those steps only.
- **Source (checked live on 2026-12-09):** the National Weather Service API, which takes a map position: `api.weather.gov/points/<lat>,<lon>` returns the forecast address, then its `forecast/hourly` gives, hour by hour for about 6 days: temperature, short forecast ("Patchy Fog", "Rain Showers"), chance of rain in percent and wind. Free, no key, web pages allowed. The position is the one already saved for the Hotel and Objective addresses (the green "Validated" button). The forecast address for a position is kept (it never changes), so the second call is made once per place.
- [ ] **A "Local Weather" card** (cyan, same look as the other Dashboard cards) on the Rental, Hotel and Objective steps. Rental: the pickup airport's area (its map position is in the airport table; this is where the drive starts). Hotel and Objective: that place's saved position. If the address is not Validated: "Validate the address to see the weather here." *(Claude's choice for Rental. Change before authorizing if wanted.)*
- [ ] **When it looks.** The step's date: if it is today, from now for the next 6 hours; if a later day (within the 6 days the service covers), 8 AM to 8 PM that day; beyond that "Forecast is not available that far ahead yet." *(Claude's choice.)*
- [ ] **What it says, in plain English:** a line like "Now 67 °F, patchy fog, light wind." and a **Driving** line: "No driving concerns" / "Rain likely 2 to 5 PM (60%): wet roads, allow extra time" / "Snow or ice possible: drive carefully" / "Fog: low visibility" / "Strong wind (25 mph or more)" / "Below freezing: icy spots possible". Rain counts when the chance is 50% or more or the forecast says rain, showers or thunderstorms. Temperature uses Setup's Temperature unit; wind uses Setup's Speed unit. Nothing is shown as a prediction of road conditions: "From the forecast, not road reports."
- [ ] **Fetching and offline:** one fetch when the step is shown (the forecast is kept 30 minutes per place), a Refresh button, no background polling; the last answer is kept on the phone and shown offline with its age.
- Files: `script.js`, `index.html`, `styles.css`. Cache-bust +1 each edited. `APP_VERSION` v1.75. The test uses stand-in forecasts plus one live check.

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

### #5 A small free relay (Cloudflare Worker) for services web pages cannot call
Jon chose this (option 1) over "no server, each user enters a key in Setup". Not designed yet; nothing is queued.
- **Why:** the app is a static page. Some free data has no permission for web pages (no CORS) and some services need a secret key. A relay sits between the app and the service: it adds the missing permission and keeps the key out of the page. Checked live on 2026-12-09: the FAA airport status service (`nasstatus.faa.gov`) and `aviationweather.gov` have no CORS; the National Weather Service API (`api.weather.gov`) has it and needs no relay.
- **What it would unlock:** (1) FAA airport delays (ground stops, ground delay programs, arrival and departure delays, closures) as a real input to the weather delay-risk card (#30); (2) flight tracking by route and date (Planner #4: gate, times, late plane), with the provider's key kept in the relay. Free plans of the flight-data services are small (limits per month) and change; not checked today.
- **Open questions:** which host (Cloudflare Worker was proposed: free at this size; Jon needs one free account and one deploy step); which flight-data provider; what limits and caching keep it free (a Worker can cache the FAA list for a minute for every user); a plain-English line on the card for delays ("FAA: ground stop at BNA until 4 PM"); and what the app does when the relay is down (the weather card still works without it).
- **Gate numbers (Jon asked 2026-12-09):** not confirmed that any free plan includes the gate, or allows HTTPS calls. Gates usually appear only a few hours before departure and change. Jon chose to leave the research until flight tracking is built.
- **Not decided:** nothing will be built until Jon approves the design and says "Build it".

### #4 Step 4: real logic (needs data, API, or hardware)
- Flight tracker auto-fill (Aviationstack or AirLabs, provider not chosen). Notes from a discussion with Jon (parked for when this is built):
  - A confirmation number plus last name only works inside an airline's own booking system; flight-data services do not accept it (they take flight number plus date, or route plus date). Reaching the reservation from outside would mean scraping each airline's site, which is brittle, breaks their rules, and sends the confirmation number and name to a third party.
  - Two ways to avoid typing the flight number: (1) pasting the Concur or airline email text: built as Import Itinerary (Build 58); (2) a route lookup from airline + date + from-airport + to-airport (the airport table in `airports.js` helps), listing candidate flights to pick from, then filling the number, gate, and times (needs internet and an API key). Only (2) is open.
  - Recommendation: route lookup for gates and live times. The app is a static site, so an API key cannot be hidden; each user would enter their own key in Setup (or a small backend proxy is needed). Provider free-tier limits are unchecked.
- USPS/CASS address validation, reused for Hotel/Destination addresses. (The nearest-airports suggestion is built, Build 108.)
- Real airport delays (FAA ground stops and delay programs, `nasstatus.faa.gov`): the data is free but web pages cannot call it (no CORS), so it needs a small relay server: see Planner #5. Weather is queued as #30.
- Text Clipboard Parser for Flight, Rental, and Hotel steps is built (Build 91). Uber is built too (Build 92). Still open: the Destination parser button (queued as #21) and the generic fallback for booking layouts the parser does not recognise (Build 58 limit).
- WhatsApp Report (content and layout not designed; Markdown to clipboard).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today only `crosswindLastRequest` and `crosswindFavorites` use localStorage.
- Compass and cockpit telemetry are live from GPS (Builds 54, 57; haversine distance done). Still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Wire the Temperature unit where it is shown (weather). Speed and Distance units are wired (Builds 54, 57).
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN, and loyalty IDs before selling.
