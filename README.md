# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 121: Address for Home, Hotel and Returning Rental (Dashboard card and Ground RTT card) (completed)
- [x] `script.js`: new optional `retAddr` on the rental (Wizard "Return Address" field; saved-trip code; the parser and Import Itinerary fill it from `retLocation`, tidied with `niceCase()`; the clipboard parser and the re-import check compare it). `rentalReturnAddress()`: the Return Address, else the return airport as "SDF — Louisville, KY", else nothing. The Return Rental Dashboard card gets an ADDRESS line. `dashCompassTarget()` passes an `addr` (home, hotel, rental return) that `startDrive()` shows. `index.html`: `#driveDestAddr` under `#driveDest`. `styles.css`: `.ground-addr`. `APP_VERSION` 1.60→1.61, `script.js?v=64→65`, `styles.css?v=49→50`.
- Worked? Yes. Tests: 8 (Return Address filled from a booking; Dashboard card shows it; blank falls back to the airport; Ground card line for rental return; Home Ground line; the version label; portrait and landscape full-screen screenshots looked at). JS errors: 0 (page and console).
- **Not checked:** the Hotel on the Ground card (it needs a geocoded hotel; same code as Home); Copy Address for the rental return (not changed); the Objective step (not included).

### Build 122: Suggest Nearest Airport stays open on the first tap (completed)
- [x] `script.js`: the button's `mousedown` is cancelled so pressing it does not take focus from the Home Airport field (no blur, so the field's 150 ms close timer never starts). `APP_VERSION` 1.61→1.62, `script.js?v=65→66`.
- Worked? Yes. Tests: 4 (touch taps: the first tap with the field focused keeps 5 rows open; picking a row fills the field; the first tap with the field not focused opens it; typing still shows the normal suggestions). JS errors: 0 (page and console). Reproduced first (0 rows on the first tap).
- **Surprise:** my first try also cancelled `touchstart`, which broke the tap on touch (it cancels the click). Caught by the touch test; removed.
- **Not checked:** a real phone.

### Build 123: Screen stays awake on Ground RTT and Airborne RTT (completed)
- [x] `script.js`: Screen Wake Lock (`wakeOn()`, `wakeOff()`, `wakeTake()`, `wakeRelease()`): taken in `startDrive()` and `startAir()`, released in `stopDrive()` and `stopAir()`, taken again on `visibilitychange` when the app returns and a card is still open; in try/catch. `APP_VERSION` 1.62→1.63, `script.js?v=66→67`.
- Worked? Yes. Tests: 9 (nothing held before opening; Ground RTT open holds the lock; leaving the Dashboard releases it; reopening holds again; the app returning asks again after the phone drops it; a refusing phone raises no error; the version label; Airborne RTT holds on open and releases on leaving). JS errors: 0 (page and console). Used a mocked wake lock.
- **Not checked:** the phone really staying awake (a real phone; Battery Saver can override); the full GPS and dial suites (`startDrive()`/`startAir()` got one added line each, nothing else changed in them).

### Build 124: Objective step: Text Clipboard Parser (completed)
- [x] `booking-parser.js`: new `parsePlaces()` (name, address, contact, phone), exported next to `parse()`; it reads the notes block, the Maps listing, and Maps results run together on one line. `script.js`: the Objective step's parser button is on (kind `place`): `itinPlaceObj()`, a Place name / Address / Contact name / Contact phone preview, the pick list for several results, and Fill clears the saved map position and looks the address up again. `parser-tests/`: three redacted, invented samples with expected results; `run.js` compares `places`. Cache-bust `booking-parser.js?v=4→5`, `script.js?v=67→68`. `APP_VERSION` 1.63→1.64.
- Worked? Yes. Tests: 25 (9 in the app: button on, notes preview, Fill sets four fields, same text matches, 3 results give a pick list, pick shows its address, Fill changes the address, no address gives a message, version label; 16 parser tests). JS errors: 0 page errors; 2 console "failed to load" lines were the address lookup, which the test sandbox cannot reach.
- **Differs from the Queue wording:** `parsePlaces()` is a separate function, not a `places` list inside `parse()`, so bookings are unaffected.
- **Surprise (old wording, not changed):** the empty-text message reads "Paste the place booking text for this step."
- **Not checked:** the address lookup after Fill (needs the network); a real client's text beyond Jon's three layouts.

### Build 125: Suggest Address on the Hotel and Objective steps (completed)
- [x] `script.js`: `suggestPlaces()` (one OpenStreetMap search per tap, sharing the address lookup's one-a-second queue, leaning toward the trip's landing airport or the home airport), `placeAddressLine()`, `wireSuggestAddress()`; the two buttons are on when the name is filled; a pick fills the Address and saves the map position with no second lookup. The old "Needs online lookup" notes under those buttons are gone. `APP_VERSION` 1.64→1.65, `script.js?v=68→69`.
- Worked? Yes. Tests: 13 (a stand-in answer, not the live service: button on and off, 2 suggestions, EXP and STES spelled out in the query with a viewbox, pick fills the address and shows Located, no second lookup, no result, failure, empty name, Objective pick, version label). JS errors: 0 page errors; 1 console line is the deliberate 500 in the failure test. Screenshot looked at.
- **Not checked:** the live OpenStreetMap search (this machine cannot reach it): whether it knows the hotel, and the real address format it returns.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #23 | One address check and Suggest Address for ALL addresses (Home, Hotel, Objective, Rental Return) | v1.66 |

### #23 One address check and Suggest Address for ALL addresses
Not yet authorized to build. Jon: Suggest Address (Build 125) searches by name and found hotels in other states. He wants every address handled the same way, through the same function call: use only the Address field, check it automatically like Home does, flag "not found" or "several found", and when the button is pressed give a list or ask for a fix.
- [ ] **One check for every address.** `locatePlace()` in `script.js` stays the one function that checks an address, and `geocodeAddress()` asks for up to 5 answers and tells it whether they are far apart. Home, Hotel, Objective and the rental Return Address all go through it with no special cases (Home loses today's "first match wins").
- [ ] **One Suggest Address for every address.** `wireSuggestAddress()` (Build 125) is changed to read the Address field, not the name, and is wired to all four: the Hotel and Objective steps (the buttons are there), the Rental step's Return Address (new button), and Setup's Home Address, where the disabled "🏠 Verify Address (USPS)" button is replaced by the same "📍 Suggest Address" button (the USPS wording was never true: the lookup is OpenStreetMap). *(Added by Claude. Change before authorizing if wanted.)*
- [ ] The button is on when its Address field has text. Tap: one search of the address text (up to 5 answers). **One or several:** a list of the full, clean addresses; a pick replaces the Address and saves its map position. **None:** "Not found. Fix the address (add the city, state and zip) and try again." and the field's note shows "Address not found — adjust it". The search leans toward the trip's landing airport (the home airport for Home) only when the address has no zip. *(Claude's choice.)*
- [ ] **Automatic check**, when an Address field is left, after the parser fills it, and after a pick (as `locatePlace()` runs today): not found shows "Address not found — adjust it"; **several places match** shows a new note, "Several places match — tap Suggest Address to choose", and no map position is saved until one is chosen; one match is located as now. "Several" means answers more than 1 km apart, so the same building listed twice does not count. *(The 1 km rule is Claude's.)*
- [ ] **Units and suites.** Before searching, the unit part (Suite, Ste, Apt, Unit, #, Bldg, Floor, Rm) is cut from the text. The building is the match. The unit text stays in the Address field after a pick. A building with many units gives one answer, not a list. *(Claude's choice; Jon asked, option 1.)*
- [ ] The old name search and its "EXP/STES" spelling-out are removed.
- Rental Return Address: gets the same note and the saved position (two new values on the rental, with the saved-trip code). Ground RTT keeps aiming at the airport for a returning rental. *(Claude's choice, to keep today's navigation as it is.)*
- Files: `script.js`, `index.html` (the Home button). Cache-bust +1 on each file edited. `APP_VERSION` +0.01 (v1.66).
- **Cannot be checked here:** the live OpenStreetMap answers (a stand-in answer is used in the test).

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
