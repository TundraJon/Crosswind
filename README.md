# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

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

### Build 126: One address check and Suggest Address for ALL addresses (completed)
- [x] `script.js`: `geocodeAddress()` now asks for up to 5 answers and flags answers more than 1 km apart; `locatePlace()` shows the new "Several places match" note and saves no position then; `splitUnit()`/`withUnit()` cut and restore Suite/Apt/Unit/# text; `wireSuggestAddress()` reads the Address field and serves Home, Hotel, Objective and the rental Return Address (`retPlace()`, new `retLat`/`retLon` with the saved-trip code, retry loop and parser fill). `suggestPlaces()` and the EXP/STES spelling are removed. `index.html`: the disabled "Verify Address (USPS)" button is now "📍 Suggest Address". `APP_VERSION` 1.65→1.66, `script.js?v=69`→`70`. Reused the Build 125 button, list and note pattern.
- Worked? Yes. Tests: 36 (stand-in answers, not the live service: all four addresses for one, several, none; same building twice counts as one; unit cut from the search and kept after a pick; airport lean only without a zip; buttons on and off by the Address field; position saved with the trip; 5 unit formats incl. "Ste. Genevieve" and "FL"; version label). JS errors: 0 (page and console). Two first-run fails were test mistakes (an imported return address was already filled; wrong storage key), re-checked and passing. Screenshot saved, not looked at.
- **Not checked:** the live OpenStreetMap answers; Ground RTT still aims at the airport for a returning rental (the saved Return position is not used yet).

## Build Queue

| # | Item | Target version |
|---|---|---|
| #24 | Auto-lookup after 3 seconds, "Validated" badge, button off once Located (all addresses) | v1.67 |

### #24 Auto-lookup after 3 seconds, "Validated" badge, button off once Located
Not yet authorized to build. Jon: the Setup "CASS Validated" badge should switch on after a good lookup, or just say "Validated" once the address has a map position. An address should look itself up 3 seconds after typing stops. One complete match is marked "Located". Anything else keeps the lookup button on. A Located address turns the button off.
- [ ] **Badge.** Setup's "CASS Validated" becomes "Validated" (CASS is a USPS test; OpenStreetMap is not one, so the old name was not true). It shows green when the Home address has a map position, grey when it has none. The "Needs online lookup — coming soon" line under it goes away.
- [ ] **Auto-lookup.** 3 seconds after the last key in an Address field, `locatePlace()` runs (the same check that runs today when you leave the field). Applies to all four addresses (Home, Hotel, Objective, rental Return Address), since they share one function. Leaving the field still runs it at once. *(Claude's choice: all four, not only Home.)*
- [ ] **"Complete" match.** One answer (or answers within 1 km) that has a street number and a street name. A street-only answer is not complete: no position is saved, the note says "Address not found — adjust it" or "Several places match", and the button stays on. *(Claude's rule. Change before authorizing if wanted.)*
- [ ] **Start only when ready.** No lookup runs (3-second or on leaving the field) until the text has a number, a street and a city. *(Claude's rule: a street number first, then the street, then a city after a comma, or after a street word like St, Ave, Rd, Dr, Blvd, Ln, Ct, Way, Pl, Hwy.)* The unit part is cut out first (the same `splitUnit()` as the search), so Suite, Ste, Apt, Unit, Room, Rm, Bldg, Floor and # never count as a city (Lot, Space and Spc are added to that list, which also cuts them from the search), and "100 Sample Ln, unit 104" has no city yet, while "100 Sample Ln, unit 104, Orlando, FL" does. Until then the note stays "Not located yet". The Lookup Address button still works at any time, because tapping it is asking for a search.
- [ ] **Clean text on Located.** When an automatic lookup finds the one complete match, the Address field is rewritten with that result ("1497 Main St, Madisonville, KY 42431"). A unit you typed (Suite 200) is kept after the street. This only happens after typing has stopped, so it never changes text under your fingers.
- [ ] **Button.** "📍 Suggest Address" is renamed "📍 Lookup Address" on all four. It is on when the field has text and the address is not Located. It turns off when the address is Located (after an auto-lookup or a pick), and on again when the text is edited.
- Files: `script.js`, `index.html`, `styles.css` only if the badge colour needs it. Cache-bust +1 each edited. `APP_VERSION` +0.01 (v1.67).
- **Cannot be checked here:** the live OpenStreetMap answers (stand-in answers in the test).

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
