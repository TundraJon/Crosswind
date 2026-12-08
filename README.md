# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 108: Setup: Suggest Nearest Airport fills the Home Airport (completed)
- [x] `script.js`: `nearRefresh()` and the button handler beside the Home Airport suggest list; reuses `#airportSuggest`, `.suggest-item`, `distanceM()` and `currentUnits()`. `index.html`: button hint. Cache-bust `script.js?v=52→53`. Version v1.47→v1.48.
- Worked? Yes, 0 JS errors. No address: button off with the hint. Orlando coordinates: MCO 9 mi, SFB 18, DAB 48, MLB 54, LAL 54; a tap fills the field; editing the address turns the button off. Screenshot looked at.
- **Not checked:** the km unit, a real phone.
- **Surprise:** the old note "Needs online lookup — coming soon" under the button is still on screen. Not touched (not asked). Queue it if you want it gone.

### Build 109: Setup: old note under Suggest Nearest Airport removed (completed)
- [x] `index.html`: removed the one `fld-note` line under `#suggestAirportBtn`. The Verify Address note stays. No JS or CSS change, so no cache-bust. Version v1.48→v1.49.
- Worked? Yes, 0 JS errors. The button now has no sibling after it; the Verify Address note is still there.

### Build 110: Trip Wizard, Rental: Make/Model field (completed)
- [x] `script.js`: new optional text `make` on the rental stop, in the rental step (right of Confirmation #, in the empty grid cell), the default state, and the saved-trip normalizer (same pattern as `color` and `plate`). Cache-bust `script.js?v=53→54`. Version v1.49→v1.50.
- Worked? Yes, 0 JS errors. Field shows right of Confirmation #; the value stays after leaving the step and after a reload. Screenshot looked at.

### Build 111: Rental Class read from the pasted "Type" line (completed)
- [x] `booking-parser.js`: new `carClassOf()`, and `carBlock()` now gives each car a `cls`. `script.js`: `itinCarObj()` passes `cls` only when one was found (an unknown Type leaves Class as it was). Cache-bust `booking-parser.js?v=2→3`, `script.js?v=54→55`. Version v1.50→v1.51.
- [x] `parser-tests/`: `run.js` now compares the class too; new redacted sample `national-car-type-fullsize` (Jon's booking, name, numbers and address changed); three old expected cars now carry their real class (Full-Size, Full-Size, Intermediate/Midsize).
- Worked? Yes, 0 JS errors. Reproduced first: Jon's pasted booking gave Economy. Now the Rental step shows Full-Size. `node parser-tests/run.js`: 12 passed.
- **Not checked:** other rental companies' Type wording beyond Fullsize and Midsize; an .ics car (it has no Type line).

### Build 112: Import Itinerary: Text Clipboard Parser button (completed)
- [x] `index.html`: button `#itinClip` in the Import Itinerary dialog, above "Or paste text". `script.js`: its handler reads the clipboard (same try/catch as `startClipParser()`), fills `#itinPaste`, and calls `readItinerary()`. Cache-bust `script.js?v=55→56`. Version v1.51→v1.52.
- Worked? Yes, 0 JS errors. Empty clipboard: "Nothing could be read from the clipboard. Paste the text here." Jon's National booking on the clipboard: one tap shows the preview "Rental car — National"; Import trip; the Rental step shows Full-Size.
- **Not checked:** a real phone's clipboard permission prompt; the dialog's look (no screenshot looked at).

## Build Queue

| # | Item | Target version |
|---|---|---|
| #10 | Rental Text Clipboard Parser and Import Itinerary update check: also compare the Class | v1.53 |
| #11 | Rental step: Make/Model label says "(at pickup)" | v1.54 |
| #12 | Show the app version "(v1.55)" at the top right, on the icon row | v1.55 |

### #10 Rental: compare the Class (Text Clipboard Parser and Import Itinerary update check)
Not yet authorized to build. Jon: the Rental step showed Economy, the clipboard text said Full-Size, and the parser said "Everything in the text already matches this step." Cause (read, not changed): `CLIP_FIELDS.rental` in `script.js` lists only Company, Confirmation #, Pickup date and time, Return date and time, so the Class is never compared. Fix: add `['Class', 'cls']` to that list, so a different Class shows as a change ("Economy → Full-Size") like the other fields. Same gap in the re-import check: `itineraryDiff()` in `script.js` compares the rental with `['company', 'conf', 'pickup', 'ret', 'pickupTime', 'retTime']`; add `'cls'` there. Make/Model is not in the text, so it is not compared. Checked across Flight, Hotel and Uber: nothing else is missing. Cache-bust `script.js?v=56→57`. Version v1.52→v1.53.

### #11 Rental step: Make/Model label
Not yet authorized to build. Jon: the label should say "(at pickup)", not "(optional)", like Color and License Plate. `script.js`, the rental step: text of the `fld-opt` span on the Make/Model label only. Cache-bust `script.js?v=57→58`. Version v1.53→v1.54 (the numbers shift if built alone).

### #12 Show the app version at the top right, from one variable
Not yet authorized to build. Jon: option 1 (a small dim "(v1.55)" at the right edge of the header, level with the Crosswind icon), with the version kept in one variable that both the header and the offline status use.
- `script.js`: one line at the top, `const APP_VERSION = '1.55';`. The header span and the Setup offline status line (`offlineStatus`, around line 2906) both read it. The offline code stops fetching `index.html` just to find the number.
- `index.html`: one empty `<span id="appVer">` in the header; the `(vX.YY)` in the header comment is removed, so there is only one number.
- `styles.css`: the span is right-aligned, small, dim, no wrap.
- New build rule (I update `CLAUDE.md` in the same build): every build bumps `APP_VERSION` in `script.js` (and `script.js?v=N`) instead of the comment. Every build therefore touches `script.js`.
- Small change in meaning: the offline status shows the version of the running app, not of the cached `index.html`. They match in normal use. *(Added by Claude. Change before authorizing if wanted.)*
- Cache-bust `script.js` +1, `styles.css` +1. Version +0.01 (v1.55 if #10 and #11 are built first).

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
