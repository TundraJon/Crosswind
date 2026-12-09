# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 127: Auto-lookup, "Validated" badge, Lookup Address button off once Located (completed)
- [x] `script.js`: `addrReady()` (number, street and city needed; the unit is cut first), `scheduleLocate()` (3 seconds after typing stops, on all four addresses), `locatePlace()` waits until ready, rewrites the field with the one complete answer (unit kept), and turns the button off once Located; `geocodeAddress()` marks an answer `complete` (street number and street); street-only answers are "not found"; places got `put`/`prefix`/`shownField()` so a late timer never edits another step's field; `splitUnit()` also cuts Lot/Space/Spc; `nearRefresh()` sets the badge. Button renamed "📍 Lookup Address" (3 in `script.js`, Home in `index.html`); badge "CASS Validated" → "Validated" and its "coming soon" line removed. `APP_VERSION` 1.66→1.67, `script.js?v=70`→`71`.
- Worked? Yes. Tests: 60 (29 new, with stand-in answers: no lookup before number/street/city; unit, Suite and a bare state are not a city; 3-second wait and restart on typing; field rewritten with unit kept; badge, button on/off; street-only and several answers; Space Center Blvd; all four addresses; late timer leaves another step alone; plus the 31 older Build 126 checks re-run, where 6 differed only because their test addresses had no city or were test mistakes). JS errors: 0 (page and console). Screenshot saved, not looked at.
- **Not checked:** the live OpenStreetMap answers; a real phone keyboard's typing pauses.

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #28 | Fix: a hotel the map spells differently is "not found" (try the hotel name with the city and state) | v1.72 |

### #28 Fix: a hotel the map spells differently is "not found"
Not yet authorized to build. Bug from Jon: a valid hotel address (Google Maps finds it) shows "Address not found". Checked against the live map on 2026-12-09 (the session's network was opened for that one host): the map has no street with the typed name. It spells the street differently (for example typed "Sample Blvd", map "Sam Ple Drive", with no house numbers). Dropping the dot, spelling out Boulevard, or removing the zip changes nothing. The US Census lookup also finds nothing, and a web page cannot call it anyway. The map does know the hotel by its name: a search of the hotel name plus the town and state returns it, in the right town.
- [ ] **Fallback by name.** When the address search finds nothing, and the step has a name (Hotel Name or Place Name), the app tries once more with the name plus the city, state and zip taken from the address. Same single search function and the same one-a-second queue. The city and state stay in the search, so it cannot jump to another state (the Build 125 problem). One answer is handled like any other (Located, or "Located (street only)", with the field rewritten and the typed number kept). Several answers go to the Lookup Address list. Nothing found still says "Address not found — adjust it". Hotel and Objective only: Home and Return Address have no name. *(Claude's choice. Change before authorizing if wanted.)*
- [ ] **Alternative, only if chosen:** let the address field take map coordinates pasted from Google Maps (for example "28.50, -81.20"), with no lookup.
- Files: `script.js`. Cache-bust +1. `APP_VERSION` v1.72.
- **Test data:** invented. Jon's real hotel is not written in the repo.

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
- Text Clipboard Parser for Flight, Rental, and Hotel steps is built (Build 91). Uber is built too (Build 92). Still open: the Destination parser button (queued as #21) and the generic fallback for booking layouts the parser does not recognise (Build 58 limit).
- WhatsApp Report (content and layout not designed; Markdown to clipboard).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today only `crosswindLastRequest` and `crosswindFavorites` use localStorage.
- Compass and cockpit telemetry are live from GPS (Builds 54, 57; haversine distance done). Still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Wire the Temperature unit where it is shown (weather). Speed and Distance units are wired (Builds 54, 57).
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN, and loyalty IDs before selling.
