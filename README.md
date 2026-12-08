# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 117: Loyalty programs: paste them all, the app sorts them (completed)
- [x] `script.js`: `loyGuess()`, `loyParse()`, `loyState()`, `loyRender()`, the Add handler; button "📋 Text Clipboard Parser" on the Loyalty Programs card; `index.html`: the `#loyClipModal` window; `booking-parser.js`: exposes `RENTALS`. Sorting uses the airline names (`CARRIERS`), `RENTALS` and the hotel brand data. A TSA line goes to the KTN field. Cache-bust `booking-parser.js?v=3→4`, `script.js?v=60→61`. `APP_VERSION` 1.56→1.57.
- Worked? Yes. Tests: 31 (15 sorting, save, replace and skip checks; 3 all-in-one paste checks with the version label; 13 parser tests). JS errors: 0 (page and console errors counted).
- Found and fixed while testing: the Add count did not update when a row was unticked; the picker for an unknown name sat inside a label of a disabled box (now a plain row). Screenshot looked at.
- **Differs from the Queue wording:** a heading line is recognised only for the words Airlines, Car rentals (and Rentals), Hotels, Lodging, not any line without a number. A line with no tab splits at the last word that holds a digit.
- **Not checked:** a real phone's clipboard prompt; other airline or hotel names beyond Jon's lists.

### Build 118: Tappable text no longer starts text selection (completed)
- [x] `styles.css`: one rule (`user-select: none`, `-webkit-touch-callout: none`) on the tappable non-button elements: chips, Wizard nodes, project, suggestion, pick, calendar-day, airline and legend rows, and a few small tap targets. `APP_VERSION` 1.57→1.58, `script.js?v=61→62`, `styles.css?v=47→48`.
- Worked? Partly. Tests: 5. JS errors: 0 (page and console). The rule is applied: chips and Wizard nodes read `none`; the address field and card text still read `auto`, so they can still be selected and copied.
- **Not checked:** the Google lookup bar itself (it needs a phone), so the fix is not proven; other tappable text I did not list could still trigger it.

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #19 | Suggest Nearest Airport: the list must stay open on the first tap | v1.62 |

### #19 Suggest Nearest Airport closes on the first tap
Not yet authorized to build. Jon: the first tap on "Suggest Nearest Airport" always closes the list at once; a second tap opens it. Reproduced here: with the Home Airport field focused, the first tap shows 0 rows; the second shows 5.
- Cause: tapping the button takes focus from the Home Airport field. That "blur" starts a 150 ms timer (in `attachSuggest()`, so the suggestion list closes after you leave the field). The list is shown by the tap, then the timer closes it. On the second tap the field is no longer focused, so no timer runs.
- [ ] `script.js`: the button keeps the field's focus from being taken on press (`mousedown` and `touchstart` `preventDefault`, the same trick the suggestion rows already use), so no blur and no timer. *(Added by Claude. Change before authorizing if wanted.)*
- Files: `script.js`. Cache-bust +1. `APP_VERSION` v1.61→v1.62.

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
