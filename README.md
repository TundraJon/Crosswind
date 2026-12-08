# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 105: Ground RTT zeroes the speed after 8 s with no new fix, and keeps the position moving between fixes (completed)
Queue 1 and Queue 2, built together (they touch the same code). Jon asked what the cutoff for stale fixes is: the Ground speed never zeroed itself when fixes stopped or only repeated an old fix. He also wanted the position to keep moving at the same speed and heading while fixes are missing, so a house beside the road slides past about as it really does.
- [x] `script.js`, `onDrivePos()`: a fix with a timestamp that is the same as or older than the last accepted one is dropped before anything is touched (so an older fix can no longer move `driveHold` backwards; the light still sees the callback). A new fix records when it arrived (`driveNewAt`) and ends any held estimate (`driveRecon`); after a gap, the first real fix takes over the position at once (it did not before: a car "not yet moving" kept showing the position from before the gap).
- [x] `script.js`, new `driveProject()` and `driveAhead()`: while moving (speed above 0.5 m/s and a heading), the position used for Distance and the destination arrow is the last real fix moved forward along the heading by speed x seconds since it arrived (straight line, at most 8 s).
- [x] `script.js`, new `driveTick()` (replaces the bare status timer): every second it updates the light, and after 8 s with no new fix it sets the speed to 0, clears the motion memory (the same state as a real stop), and holds the position where the estimate reached (no jump back); heading and arrow hold. Then it re-renders with the projected position, so Distance and the arrow also move smoothly between the normal one-second fixes. Driving steps only; the parked Layover card and the Airborne RTT are not touched. The light timing (3.5 s green, 9 s yellow) is unchanged.
- [x] Cache-bust bumped: `script.js?v=49→50`. Version: v1.44→v1.45.
- **Verification:** Playwright with a faked clock (`clock.runFor`) and a mocked 50 mph drive toward the Pick up rental destination (CVG): Distance falls 22 m a second while driving; with the GPS silent, it keeps falling 22 to 23 m a second for seconds 1 to 7, the speed stays 50 until second 7 and reads 0 at second 8, then Distance holds (1243 m, 1243, 1243: no jump back) and the heading and arrow hold; when fixes return, Distance moves to the real position (1176 m, exactly the held 1243 m minus the 67 m driven after the hold) and the speed is back at 50 within 4 s; with only duplicate fixes arriving: 50 until second 7, 0 at second 8, Distance holds; a stopped car (speed 0 fixes) holds speed 0 and Distance; a house beside the road (300 m to the left) with the GPS silent: the arrow swings 286, 284, 281, 278, 275, 272, 269, 266 degrees (a different value every second) while Distance bottoms out at 434 m as the car passes. The Build 104 duplicate and stop cases still pass (`mph50.js`). Screenshot looked at (yellow light, speed 50 at second 7, arrow to the side of the road). Regression: verify19 (46), gps (13), hd (18), air (30), air_ui (40), clip2 (27), off2 (30), `node parser-tests/run.js` (11), zero JS errors.
- **Bug found in verification:** none in the build (two test checks needed correcting: my guess of the destination's coordinates, and a swing threshold).
- **Not checked:** Jon's phone on a real drive. The estimate is a straight line, so a turn during a gap makes it wrong for up to 8 s (at 50 mph up to about 180 m); a real fix replaces it at once.

### Build 106: Wind-Shear Audio, a local music player (completed)
- [x] `index.html` (Media screen), `styles.css` (`.mp-*`), `script.js` (player block: `mpAdd()`, `mpReadId3()`, `mpNext()`, `mpPrev()`, `mpBuildOrder()`). Songs from the file picker or a folder; natural-order list; MP3 title, artist, album and picture from ID3v2.2/2.3/2.4 and ID3v1; Shuffle and Repeat saved in `localStorage`; music keeps playing on other screens. Cache-bust: `script.js?v=50→51`, `styles.css?v=45→46`. Version: v1.45→v1.46.
- Worked? Yes, 0 JS errors. Portrait and landscape screenshots looked at. Test songs made with ffmpeg (ID3v2.3 with picture, v2.4, ID3v1 only, no tag, .m4a, a broken file): all checks pass. My shuffle check failed once because the broken file is skipped; the check was wrong, not the app.
- **Not checked:** a real phone, screen-off playback, the folder picker on Android, ID3v2.2 and UTF-16 tags (no test file), real MP3s from Jon's collection.

### Build 107: Wind-Shear Audio: Next no longer scrolls the page to the song list (completed)
- [x] `script.js`: `mpMarkRow()` now scrolls only the list box (`#mpList`) instead of calling `scrollIntoView`. Cache-bust: `script.js?v=51→52`. Version: v1.46→v1.47.
- Worked? Yes, 0 JS errors. Page was scrollable; four Next presses and one Previous left the page at the top, and the highlight moved.
- **Not checked:** a long list (the list box following the playing song), a real phone.

### Build 108: Setup: Suggest Nearest Airport fills the Home Airport (completed)
- [x] `script.js`: `nearRefresh()` and the button handler beside the Home Airport suggest list; reuses `#airportSuggest`, `.suggest-item`, `distanceM()` and `currentUnits()`. `index.html`: button hint. Cache-bust `script.js?v=52→53`. Version v1.47→v1.48.
- Worked? Yes, 0 JS errors. No address: button off with the hint. Orlando coordinates: MCO 9 mi, SFB 18, DAB 48, MLB 54, LAL 54; a tap fills the field; editing the address turns the button off. Screenshot looked at.
- **Not checked:** the km unit, a real phone.
- **Surprise:** the old note "Needs online lookup — coming soon" under the button is still on screen. Not touched (not asked). Queue it if you want it gone.

### Build 109: Setup: old note under Suggest Nearest Airport removed (completed)
- [x] `index.html`: removed the one `fld-note` line under `#suggestAirportBtn`. The Verify Address note stays. No JS or CSS change, so no cache-bust. Version v1.48→v1.49.
- Worked? Yes, 0 JS errors. The button now has no sibling after it; the Verify Address note is still there.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #7 | Trip Wizard, Rental: Make/Model field right of Confirmation # | v1.50 |
| #8 | Text Clipboard Parser and Import: read the rental "Type" line into Class | v1.51 |
| #9 | Import Itinerary: "Text Clipboard Parser" button that reads the whole itinerary from the clipboard | v1.52 |

### #7 Trip Wizard, Rental: Make/Model field
Not yet authorized to build. Jon: add a place to type the Make/Model to the right of Confirmation #. `script.js` (the rental step, where an empty `<div></div>` sits right of `#wf-rental-conf` today): new optional text field "Make/Model (optional)", saved with the stop as a new `make` value like `color` and `plate`. The parser does not fill it (the itinerary has no model). Cache-bust `script.js?v=53→54`. Version v1.49→v1.50.

### #8 Rental Class from the pasted "Type" line
Not yet authorized to build. Jon pasted a National booking. The Type line said "Fullsize,2/4 Door,Auto,Hybrid Air Con", but the Wizard showed Economy. Cause (read, not changed): `carBlock()` in `booking-parser.js` never reads the "Type" label, and `itinCarObj()` in `script.js` never sets `cls`, so Class stays at its default, Economy.
- [ ] `booking-parser.js`: read the first word of Type into a car class (Fullsize→Full-Size, Economy, Compact, Intermediate/Midsize, Standard, Premium, Luxury, SUV, Minivan). `script.js`: `itinCarObj()` passes it as `cls`. A Type that is not recognised leaves Class as it is. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] New redacted sample and expected result in `parser-tests/` (name, confirmation, phones, discount and renter IDs removed; the folder is public). Then `node parser-tests/run.js`.
- Cache-bust `booking-parser.js?v=2→3`, `script.js?v=54→55`. Version v1.50→v1.51 (after #7; the numbers shift if built alone).

### #9 Import Itinerary: Text Clipboard Parser button
Not yet authorized to build. Jon: he already had the whole itinerary on the clipboard; the Import Itinerary dialog should have a button that imports it directly, like the single steps do.
- [ ] `index.html`: a "Text Clipboard Parser" button in the Import Itinerary dialog (`#itinStep1`), above "Or paste text". `script.js`: on tap it reads the clipboard (same `navigator.clipboard.readText` try/catch as `startClipParser()`), puts the text in `#itinPaste`, and runs the same Read as the "Read" button, so the next screen is the normal import preview. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] If the clipboard cannot be read or is empty: the message "Nothing could be read from the clipboard. Paste the text here." and the paste box stays. Nothing is imported until Jon taps "Import trip" on the preview, as today.
- Cache-bust `script.js` +1. Version +0.01 (v1.52 if #7 and #8 are built first).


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
