# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 128: Fix: a street-only map answer now locates (completed)
- [x] `script.js`: `locatePlace()` accepts one street-only answer (no house number in the map): position saved, note "📍 Located (street only)", field rewritten with the typed number in front and the typed unit kept (`cleanAddr()`, also used by the Lookup Address list pick); several far-apart answers still say "Several places match". Fixes the Build 127 "complete match" rule that rejected them. `APP_VERSION` 1.67→1.68, `script.js?v=71`→`72`.
- Worked? Yes. Tests: 39 (10 new with an invented address and stand-in answers: street-only locates, number and unit kept, unit cut from the search, position and badge and button, two far answers, list pick of a street-only answer, nothing found; plus the 29 Build 127 checks re-run, one expectation changed to the new rule). JS errors: 0 (page and console).
- **Not checked:** the live map's answer for Jon's real address (this machine cannot reach OpenStreetMap; his real address is not in the repo).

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #29 | Airport Weather card: latest METAR and TAF for the trip's airports | v1.73 |

### #29 Airport Weather card: latest METAR and TAF for the trip's airports
Not yet authorized to build. From Planner #3 ("Aviation weather / delay risk"). Jon chose option 1: METAR (the latest reported weather) and TAF (the forecast) for the airports on a trip.
- **Source (checked live on 2026-12-09):** the US National Weather Service API, `api.weather.gov`. It is free, needs no key, and allows web pages to call it (CORS). The METAR comes from `/stations/K<code>/observations/latest` (it includes the raw METAR text). The TAF comes from `/products/types/TAF/locations/<code>` (a list; the newest product's `productText`). The better-known `aviationweather.gov` was tried first: it does NOT allow web pages, so it cannot be used without a server.
- [ ] **Card.** A new "Airport Weather" card on the Dashboard. One row per airport of the active trip (each flight's From and To, no repeats). Tap a row to open it. *(Claude's choice: the Dashboard, built from the trip's airports.)*
- [ ] **Each airport shows:** a coloured flight-category tag from the METAR (VFR green, MVFR blue, IFR red, LIFR purple; worked out in the app from visibility and the lowest broken or overcast layer), wind, visibility, ceiling, temperature in Setup's Temperature unit (this finally uses that setting) and pressure; the raw METAR text; the raw TAF text in a small fixed-width box. **Age:** "Observed 12 min ago" and "TAF issued 3 h ago"; a METAR older than 90 minutes is shown in amber as "old". *(Claude's choices.)*
- [ ] **Fetching.** One fetch when the card is opened and on a "Refresh" button, never in the background (no polling). Answers are kept for 5 minutes so reopening does not fetch again. The last answer is saved on the phone (in a try/catch) so it still shows offline, with its age and "offline copy". No answer: "No report for this airport." *(Claude's choices.)*
- [ ] **Limits.** The lower 48 only at first: the station is "K" plus the 3-letter code. Alaska and Hawaii stations start with P, so they show "No report". Not a flight-safety tool: the card says "For information only. Not for flight planning."
- [ ] **Plain-English heads-ups (Jon chose option 1).** Under each airport, short tags from fixed rules on the METAR and TAF text. They are hints, not delay predictions. Each says "now" (METAR) or "forecast" (TAF). *(The rules are Claude's. Change before authorizing if wanted.)* Thunderstorms (TS in the text); Freezing rain or ice (FZRA, FZDZ, FZFG); Snow (SN, BLSN); Fog or low visibility (FG, or visibility under 3 miles); Low clouds (ceiling under 1,000 ft); Strong wind (wind 20 knots or more, or gusts 25 or more); Wind shear (WS). Nothing found: "No weather flags." The card says "Hints from the text, not a delay forecast."
- [ ] **Forecast at your own flight time (Jon chose option 1).** For an airport that is a flight's From or To, the TAF is cut to the part that covers that flight: from 1 hour before to 1 hour after the flight's departure time (From airport) or arrival time (To airport), using the trip's saved flight times. That part is shown first and is what the heads-up tags use for "forecast"; the full TAF text stays below it. A tag shows the hours it applies to (for example "forecast, 4 to 6 PM"). No flight time saved, or the time is outside the TAF's 24 to 30 hours: the whole TAF is used and the card says so. A METAR is for now, so "now" tags only show for a flight leaving or landing within the next few hours. *(Claude's choices: the 1-hour window and "next few hours" = 3. Change before authorizing if wanted.)*
- **Real delays (Jon's option 2): not possible in this app today.** The FAA's airport status service (`nasstatus.faa.gov`) does list ground stops, ground delay programs, arrival and departure delays and closures, free and with no key, and the data is readable (checked live on 2026-12-09). But it does NOT allow web pages to call it (no CORS), the same as `aviationweather.gov`. Using it needs a small server in between (for example a free Cloudflare Worker that relays it). The app has no server today, so that would be a bigger separate decision. Kept in Planner #4 as an idea.
- [ ] Not included: the Airplane Mode link (the other half of Planner #3), radar, winds aloft, or delay risk scores.
- Files: `script.js`, `index.html`, `styles.css`. Cache-bust +1 each edited. `APP_VERSION` v1.73. `sw.js` needs no change (live data is never cached by it; the app's own saved copy is used).
- **Can be checked here:** the live service, while its host stays open for this session (the test browser enforces the same web-page rules as a phone).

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

### #4 Step 4: real logic (needs data, API, or hardware)
- Flight tracker auto-fill (Aviationstack or AirLabs, provider not chosen). Notes from a discussion with Jon (parked for when this is built):
  - A confirmation number plus last name only works inside an airline's own booking system; flight-data services do not accept it (they take flight number plus date, or route plus date). Reaching the reservation from outside would mean scraping each airline's site, which is brittle, breaks their rules, and sends the confirmation number and name to a third party.
  - Two ways to avoid typing the flight number: (1) pasting the Concur or airline email text: built as Import Itinerary (Build 58); (2) a route lookup from airline + date + from-airport + to-airport (the airport table in `airports.js` helps), listing candidate flights to pick from, then filling the number, gate, and times (needs internet and an API key). Only (2) is open.
  - Recommendation: route lookup for gates and live times. The app is a static site, so an API key cannot be hidden; each user would enter their own key in Setup (or a small backend proxy is needed). Provider free-tier limits are unchecked.
- USPS/CASS address validation, reused for Hotel/Destination addresses. (The nearest-airports suggestion is built, Build 108.)
- Real airport delays (FAA ground stops and delay programs, `nasstatus.faa.gov`): the data is free but web pages cannot call it (no CORS), so it needs a small relay server. Not decided. Weather hints are queued as #29.
- Text Clipboard Parser for Flight, Rental, and Hotel steps is built (Build 91). Uber is built too (Build 92). Still open: the Destination parser button (queued as #21) and the generic fallback for booking layouts the parser does not recognise (Build 58 limit).
- WhatsApp Report (content and layout not designed; Markdown to clipboard).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today only `crosswindLastRequest` and `crosswindFavorites` use localStorage.
- Compass and cockpit telemetry are live from GPS (Builds 54, 57; haversine distance done). Still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Wire the Temperature unit where it is shown (weather). Speed and Distance units are wired (Builds 54, 57).
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN, and loyalty IDs before selling.
