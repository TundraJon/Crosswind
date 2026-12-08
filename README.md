# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 113: Rental: the Class is compared (Text Clipboard Parser and Import Itinerary update check) (completed)
- [x] `script.js`: `CLIP_FIELDS.rental` gets `['Class', 'cls']`; `itineraryDiff()` compares `'cls'` for the rental. Cache-bust `script.js?v=56→57`. Version v1.52→v1.53.
- Worked? Yes, 0 JS errors. Reproduced first (the bug Jon reported: Economy on the step, Full-Size on the clipboard). Now the parser says "This will change: Class, Economy → Full-Size"; Fill sets Full-Size; a second tap says everything matches.
- **Not checked:** the re-import change list for Class (one key added to the existing check; not run).

### Build 114: Rental: Make/Model label says "(at pickup)" (completed)
- [x] `script.js`: the label text of the Make/Model field only. Cache-bust `script.js?v=57→58`. Version v1.53→v1.54.
- Worked? Yes, 0 JS errors. The label reads "Make/Model (at pickup)".

### Build 115: App version shown at the top right, from one variable (completed)
- [x] `script.js`: `const APP_VERSION = '1.55'` at the top; it fills the header label and the Setup offline status (which no longer fetches `index.html` for the number). `index.html`: `<span id="appVer">` in the header; the `(vX.YY)` in the header comment removed. `styles.css`: `#appVer`. `CLAUDE.md`: the version rule now bumps `APP_VERSION`. Cache-bust `script.js?v=58→59`, `styles.css?v=46→47`. Version v1.54→v1.55.
- Worked? Yes, 0 JS errors. Header shows "(v1.55)" at the top right at phone and wide widths (screenshot looked at); the offline status reads "…, version v1.55".
- **Not checked:** the offline status after a real app update on a phone.

### Build 116: Hotel parser finds the Chain and Brand from the hotel name (completed)
- [x] `script.js`: `hotelChainAndBrand()` expands EXP and STE/STES for the lookup only, and when the name has no chain word it looks up the brand (whole words, longest first) and takes that brand's chain. `parser-tests/`: new sample `itinerary-summary-flights-car-hotel` (no personal data). `APP_VERSION` 1.55→1.56, `script.js?v=59→60`.
- Worked? Yes. Tests: 20 (7 hotel names through the Hotel step parser, 13 parser tests). JS errors: 0 (page errors counted; console errors not).
- Results: Holiday Inn Exp Stes → IHG / Holiday Inn Express; Hampton → Hilton / Hampton; Hilton Garden Inn; Courtyard → Marriott; Holiday Inn → IHG; "Joes Motel" → nothing, as it should.
- **Surprise (old behaviour, not changed):** "Tru by Hilton" gives the brand "Hilton", not "Tru", because the chain word is found first. 
- **Not checked:** Import Itinerary with the summary (same function); the version label after the bump.

### Build 117: Loyalty programs: paste them all, the app sorts them (completed)
- [x] `script.js`: `loyGuess()`, `loyParse()`, `loyState()`, `loyRender()`, the Add handler; button "📋 Text Clipboard Parser" on the Loyalty Programs card; `index.html`: the `#loyClipModal` window; `booking-parser.js`: exposes `RENTALS`. Sorting uses the airline names (`CARRIERS`), `RENTALS` and the hotel brand data. A TSA line goes to the KTN field. Cache-bust `booking-parser.js?v=3→4`, `script.js?v=60→61`. `APP_VERSION` 1.56→1.57.
- Worked? Yes. Tests: 31 (15 sorting, save, replace and skip checks; 3 all-in-one paste checks with the version label; 13 parser tests). JS errors: 0 (page and console errors counted).
- Found and fixed while testing: the Add count did not update when a row was unticked; the picker for an unknown name sat inside a label of a disabled box (now a plain row). Screenshot looked at.
- **Differs from the Queue wording:** a heading line is recognised only for the words Airlines, Car rentals (and Rentals), Hotels, Lodging, not any line without a number. A line with no tab splits at the last word that holds a digit.
- **Not checked:** a real phone's clipboard prompt; other airline or hotel names beyond Jon's lists.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #15 | Tappable chips and rows must not start text selection (the Google lookup bar) | v1.58 |

### #15 Stop taps from starting text selection
Not yet authorized to build. Jon: tapping the new Text Clipboard Parser button brings up the Google word lookup at the bottom of the screen. Cause (read, not changed): the buttons that look like chips are plain text (`<span class="chip">`) and `styles.css` never turns text selection off, so Android selects the word and shows its lookup bar. The same would happen on every chip (+ Add Program, + Create New Project, Import Itinerary) and other tappable text.
- [ ] `styles.css`: `user-select: none; -webkit-user-select: none; -webkit-touch-callout: none;` on `.chip` and on the other tappable non-button elements (the Wizard step nodes, project rows, suggestion rows, pick rows). Fields, text boxes and the text on the screens stay selectable, so Jon can still copy a confirmation number or an address. *(Added by Claude. Change before authorizing if wanted.)*
- Files: `styles.css`, `script.js` (`APP_VERSION` only). Cache-bust `styles.css` +1, `script.js` +1. Version +0.01 (v1.58).
- **Cannot be checked here:** the lookup bar itself (it needs a phone). I can check that the rule is applied to the elements, and that text in fields still selects.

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
- Text Clipboard Parser for Flight, Rental, and Hotel steps is built (Build 91). Uber is built too (Build 92). Still open: the Destination parser button (Jon: leave disabled; no matching text format yet) and the generic fallback for booking layouts the parser does not recognise (Build 58 limit).
- WhatsApp Report (content and layout not designed; Markdown to clipboard).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today only `crosswindLastRequest` and `crosswindFavorites` use localStorage.
- Compass and cockpit telemetry are live from GPS (Builds 54, 57; haversine distance done). Still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Wire the Temperature unit where it is shown (weather). Speed and Distance units are wired (Builds 54, 57).
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN, and loyalty IDs before selling.
