# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 119: Loyalty paste preview: red for a changed number, yellow for already there (completed)
- [x] `script.js` (`loyRender()`): a class on the description line by state. `styles.css`: `.restore-row small.bad` (red); "Already there" reuses the existing `small.warn` (amber). Plain "New" is unchanged. `APP_VERSION` 1.58→1.59, `script.js?v=62→63`, `styles.css?v=48→49`.
- Worked? Yes. Tests: 4 (the colors read from the page: already there amber, changed number red, New grey; the KTN row New). JS errors: 0 (page and console). Screenshot looked at.
- **Not checked:** a changed KTN row in red (same code path as the changed hotel row).

### Build 120: Dashboard, Rental: Make/Model field (completed)
- [x] `script.js`: a full-width Make/Model box above Plate # and Color on the Dashboard Rental card (`dash-make`), sharing `r.make` with the Wizard (same pattern as Color). `APP_VERSION` 1.59→1.60, `script.js?v=63→64`.
- Worked? Yes. Tests: 4 (box shows; a Dashboard entry shows in the Wizard; a Wizard entry shows on the Dashboard; the version label). JS errors: 0 (page and console). Screenshot looked at.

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #21 | Objective step: Text Clipboard Parser (clinic details, Maps listing, Maps result list) | v1.64 |

### #21 Objective step: Text Clipboard Parser
Not yet authorized to build. Jon: add the clipboard parser to the Objective step (the button is switched off today). He sent three real layouts of a clinic: (1) a "demographics" note (heading, place name, address, phone, "Name, office manager - point of contact", staff count, parking note); (2) a Google Maps listing (name, rating and category line, address, hours, phone); (3) three Maps search results, each one run together on one line with no spaces between the name, the address, the hours and the phone ("…Kentucky1497 Nashville St, RussellvilleOpen · Closes 6:30 PM · (270) 726-9568"), the second with a rating in the middle.
- [ ] `booking-parser.js`: a new kind of result, `places` (name, address, contact, phone), like `rides` and `cars`. `script.js`: the Objective step's parser button turns on and uses the same flow as the other steps (read the clipboard, preview what changes, Fill; several found: "Several were found. Pick the one for this step.").
- [ ] Fields filled: Place Name, Address, Contact Name, Contact Phone. The preview compares all four. Fill clears the saved map position of the address, as typing a new address does, so the position is looked up again.
- [ ] How each part is found: the address is the part that starts with a street number and a street word (St, Ave, Blvd, Dr, Rd, Hwy…) and runs to the zip, or to the city when there is no zip; the phone is a 10-digit number in any of the usual shapes; the name is the closest line above the address that is not a rating, category or hours line (so the "Clinic demographics" heading is skipped), or, in the run-together results, the text before the street number ("Kentucky" and "1497" are split where letters meet the number); "Open", "Closed", "Opens" and "Closes" hours are cut off the address. A line like "Name, office manager - point of contact" gives the contact name. *(These rules are Claude's. Change before authorizing if wanted.)*
- [ ] Each run-together result in layout 3 is one candidate, so three results show a pick list of "name, address".
- [ ] `parser-tests/`: redacted samples of all three layouts (invented clinic, street, city, phone and contact; the folder is public, so no real client place), with expected results; `node parser-tests/run.js` after. The Planner note "Destination parser button (leave disabled)" is updated.
- **Not used:** staff count, parking notes, hours, rating (the Objective step has nowhere to keep them).
- **Risk to know:** an address with no state (layout 3 gives "Russellville") may look up the wrong city; Jon can add the state by hand.
- Files: `booking-parser.js`, `script.js` (and `index.html` if the disabled button text is there). Cache-bust +1 on each file edited. `APP_VERSION` +0.01 (v1.64).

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
