# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 103: Distance to Home updates itself every 30 minutes (completed)
Jon: so he does not have to remember to tap it, Distance to Home should calculate itself every 30 minutes, with the time of the calculation stored. He chose to keep the reading on every Dashboard open.
- [x] `script.js` (Distance to Home block): the number, the time it was taken, and the home position it used are saved in `localStorage` (`crosswindHomeDist`) after every successful reading, whatever started it (open, step change, tap, or the new check). New `homeDistCheck()`: every minute while the Dashboard is on screen, and when the app comes back to the front (`visibilitychange`), it takes a reading when the saved number is 30 minutes old or more; a failed reading is retried at most every 5 minutes; with no number yet, it tries every 30 minutes. The existing readings stay (Dashboard open, step change, tap). While a reading is pending, the saved number stays on screen (before: `…`); `…` only shows when there is no saved number for the current home. A failed reading keeps the last good number instead of the reason (the reason still shows when there is none). If the home address is cleared or not located, or the saved number is for another home position, it is dropped. Units still follow Setup (the saved value is in metres).
- [x] Cache-bust bumped: `script.js?v=47→48`. Version: v1.42→v1.43.
- **Verification:** new Playwright test with a faked clock (`clock.runFor`) and a mocked GPS that counts calls. Open: one reading, 6.9 MI, and the saved number, time, and home position are in `localStorage`. After 29 minutes on the Dashboard: no new reading. After 31 minutes: one new reading, 13.8 MI, saved time moved forward 31 minutes. Ten more minutes: no extra reading. A tap reads. A failed reading keeps 13.8 MI. A step change reads. Off the Dashboard (Setup) for 70 minutes: no readings; back on the Dashboard it reads on open. With every reading failing and the number stale: 1 retry in 31 minutes, 2 in the next 10 (not one a minute), and the last good number still shows. Restart (reload) with a saved number: 14.9 MI shows at once while the new reading is pending, then 3.5 MI replaces it. A saved number for another home position is not shown (shows `…`), and the new reading is saved for the current home. Screenshot looked at. Regression: verify19 (46), gps (13), hd (18, the Distance to Home suite), air (30), air_ui (40), clip2 (27), off2 (30), `node parser-tests/run.js` (11), zero JS errors.
- **Not checked:** a real phone: the real GPS wake-up while the app sits open for 30 minutes, background throttling on Jon's phone (the check on coming back to the front covers it), and a real permission prompt.

### Build 104: Ground RTT speed no longer drops to 0 on a duplicate GPS fix (completed)
Jon, driving about 50 mph on the Ground RTT: about every 3 seconds the speed showed 0 and then jumped back to 50, while the GPS light stayed green. Reproduced first in a scratch Playwright test (mocked GPS, 50 mph east, one fix a second): clean fixes read 50 all the time; with every third callback handing back the same fix again, the card read `0 50 50 0 50 50 ...` (18 zeros in 53 readings); a stale network-style fix did not cause it. Cause: `gpsMotion()` cleared its whole memory and set "stopped" whenever a fix had the same timestamp as the last one.
- [x] `script.js`, `gpsMotion()`: a fix whose timestamp is the same as or older than the last accepted one is ignored: not added, memory not cleared, not counted as a failed sample; it returns the current speed and heading. The 8 s gap rule is unchanged. The Airborne RTT shares `gpsMotion()` (below 10 mph), so it gets the same fix. No other change to the speed rules.
- [x] Cache-bust bumped: `script.js?v=48→49`. Version: v1.43→v1.44.
- **Verification:** the same test, now with the fix: clean 50 mph: 0 zeros; every 3rd fix a duplicate: 0 zeros (was 18); every 2nd fix a duplicate: 0; the same fix three times in a row then a new one: 0; an older fix (earlier time and position) every 3rd: 0; a stale network fix every 3rd: 0; a real stop (speed 0 fixes after 50 mph) reads 0 at the first sample and stays 0. Regression: verify19 (46), gps (13), hd (18), air (30), air_ui (40), clip2 (27), off2 (30), `node parser-tests/run.js` (11), zero JS errors. I did not add the duplicate case to the `gps.js` suite (a scratch file); the new test is the scratch file `mph50.js`.
- **Not checked:** Jon's phone while driving. The cause is proven in the mock, but not confirmed against a log from a real drive. If the dips continue, a short drive log would show what the fixes look like.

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #4 | Setup: Suggest Nearest Airport button picks the Home Airport | v1.48 |

### #4 Setup: Suggest Nearest Airport (Home Airport)
Not yet authorized to build. Jon: use the home address to pick the nearest Home Airport. Today the "📍 Suggest Nearest Airport" button under Home Airport in Setup is disabled.
- [ ] The button turns on when a home address with saved coordinates exists (`homeLat`/`homeLon`). Without one it stays off, with the hint "Save a home address first".
- [ ] Tap: a short list of the 5 nearest airports from `airports.js`, nearest first: code, name, distance in the Distance unit from Setup. Reuses the `#airportSuggest` list and the straight-line distance code from the driving screens.
- [ ] Tap a row: it fills Home Airport and saves, as typing one does today. Nothing is filled without a tap.
- [ ] Works offline: no service, no key.
- **Limit:** only airports in the `airports.js` table can show up. *(Added by Claude. Change before authorizing if wanted.)*
- **Not included:** the USPS address check, the Hotel/Destination reuse.
- Files: `index.html`, `script.js`. Cache-bust `script.js?v=52→53`. Version v1.47→v1.48.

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
- Nearest-airports suggestion (a short list of nearby airports from the geocoded home address, using the coordinates already in `airports.js`) and USPS/CASS address validation, reused for Hotel/Destination addresses.
- Text Clipboard Parser for Flight, Rental, and Hotel steps is built (Build 91). Uber is built too (Build 92). Still open: the Destination parser button (Jon: leave disabled; no matching text format yet) and the generic fallback for booking layouts the parser does not recognise (Build 58 limit).
- WhatsApp Report (content and layout not designed; Markdown to clipboard).
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today only `crosswindLastRequest` and `crosswindFavorites` use localStorage.
- Compass and cockpit telemetry are live from GPS (Builds 54, 57; haversine distance done). Still open: smoothing at altitude and a real Android device check. The magnetometer is not used.
- State-aware dashboard engine.
- Wire the Temperature unit where it is shown (weather). Speed and Distance units are wired (Builds 54, 57).
- Capacitor scaffold, Android-only build, Play Store; secure storage for addresses, KTN, and loyalty IDs before selling.
