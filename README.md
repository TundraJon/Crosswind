# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 148 — v1.88 — WhatsApp Report: six speed buttons and "Save as:" (#46)
`script.js`: `waSlots` (six), the load of saved slots (up to six), `waDraw()` (Save row: "Save as:" and six number buttons). `styles.css`: `.wa-slots` wraps, `.wa-slot` one third wide (two rows of three). Version 1.87 → 1.88, `script.js?v=94`, `styles.css?v=60`.
Worked? Yes. Tests: 11 (t46: six buttons, old slots 1 and 3 kept, two rows, no sideways scroll, save to 6, load, empty tap, reload) + 28 (t38, 2 more expected misses that assume three buttons). JS errors: 0. Screenshot checked at 390 px: the six number buttons wrap to a second line.

### Build 149 — v1.89 — WhatsApp Report: "Save to:" button, tap a speed button (#47)
`script.js`: `waSaveOn()`, `waSaveUI()`, `waDraw()` (Save row), the click handler (a speed button saves when Save to: is on, else loads; the numbered save buttons are gone), the name `input` handler. `styles.css`: `.wa-arrow`. Version 1.88 → 1.89, `script.js?v=95`, `styles.css?v=61`.
The replace question reuses the phone's own `confirm()` pop-up (the same pattern as the offline refresh), so it can not hide behind the panel.
Worked? Yes. Tests: 16 (t47: button and arrow, save to empty without a question, load when off, Replace, Cancel keeps the name and highlight, no name = "Layout N", tap on/off, reload). JS errors: 0. Screenshot checked at 390 px. Not run again: the older t38 checks that assume numbered save buttons.

### Build 150 — v1.90 — Clear cache: a smooth loading bar (#48)
`sw.js`: `populate(onStep)` counts files as each is saved and the `refill` message sends `{ progress, total }`. `script.js`: `dl` state, `dlFrame()`, `dlStart()`, `dlEnd()`, the Clear cache handler, a `message` listener. `index.html`: `#dlBar`. `styles.css`: `.dl-bar`, `.dl-fill`, `.dl-pct`. Version 1.89 → 1.90, `script.js?v=96`, `styles.css?v=62`.
The bar eases to each real mark (files saved / 22), at most 80% of the bar per second, and creeps on between marks. It reaches 100% when the download ends, then hides. Without counts from an old `sw.js` it creeps to about 80% and finishes when the download ends.
Worked? Yes. Tests: 10 (t48: bar hidden, shown, 153 frames, biggest jump 1.4% (first run 6.6%, fixed with the speed cap), never backwards, 100% then hidden, note) + 3 (failure: error line, bar gone). JS errors: 0. Screenshot of the Offline card at 50% checked. Not checked: an old `sw.js` running (no counts), a real slow phone network.

### Build 151 — v1.91 — Remove the gate and the Layover Ground RTT (#49)
`script.js`: the Wizard flight form's "Auto-Filled via Flight Tracker API / Gate" box is gone; the Dashboard flight line reads `CONFIRMATION: <number>`; `GROUND_RTT_TYPES`, `dashRttReason()`, `dashCompassTarget()` lose their layover entries; `LAYOVER_SPEED_ON` and the walking mode that only the Layover step used are deleted (`driveWalk()`, `newWalk()`, `walkEstimate()`, `driveWalkState`, and the walking branches in `driveScale()`, `buildDriveTape()`, `driveTick()`, the speed read, `renderDrive()`, the tick and `onDrivePos()`). `styles.css`: `.autofill-box` removed. Version 1.90 → 1.91, `script.js?v=97`, `styles.css?v=63`.
Worked? Yes. Tests: 10 (t49: no Gate or Flight Tracker text on the 3 flight steps, confirmation field still there, Dashboard line, Layover step still shows its line with no Ground RTT and no "Coming soon", Ground RTT on the Hotel step still opens with a distance and a speed). JS errors: 0. Screenshot of the Ground RTT card checked. Not checked: Ground RTT moving on a real phone (the test used one fixed position).

### Build 152 — v1.92 — Dashboard opens on the step the schedule says (#50)
`script.js`: new `dashGuess()` (start and end times from Uber, flights, layovers, rental, hotel check-in 3 PM, Rental Return, Uber Home; last step started wins; after a landing the next step wins; before the trip the first step; after the trip the last), `dashManualAt` (15-minute hold on a tap), `dashReopen` set in `showScreen()`, the guess in `renderDash()`; `index.html`: line `#dashGuess` under the progress bar, `script.js?v=98`. Version 1.91 → 1.92.
Worked? Yes. Tests: 15 (t50: before, during flight 1, after landing, during flight 2, after landing 2, after trip, tap holds on reopen at +10 min, re-guess after 15 min, line shown and hidden, version). JS errors: 0. First run failed: hotel check-in time sat before the flight, so the hotel won; fixed by counting a flight's end as the earliest next start. Not checked: no-time trips, a real phone.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #52 | Remove the never-shown "Coming soon" parser button | v1.93 |
| #53 | Airborne RTT: check GPS every 15 seconds at cruise speed | v1.94 |

### #52 Remove the never-shown "Coming soon" parser button
Not yet authorized to build. Jon (2026-12-12): delete it. `parserButtonHTML()` in `script.js` (line about 1093) returns a disabled "Text Clipboard Parser / Coming soon" button for any step that is not Flight, Rental, Hotel, Uber or Destination. Every step type already has a working parser, so nothing shows it. The build removes that one fallback line and nothing else; the working button stays as is. *(Added by Claude: it can only be reached by a step with no parser, and none exists today. Change before authorizing if wanted.)*

### #53 Airborne RTT: check GPS every 15 seconds at cruise speed
Not yet authorized to build. Jon (2026-12-12): at cruise (over 400 mph) a GPS update every 15 seconds is plenty ("I'm not flying the plane"). Today the Airborne RTT screen asks the GPS every 3 seconds (`pingAir()`, `airTimer`, about line 2084 and 2105 in `script.js`).
- [ ] **Slower checks at cruise:** once the speed has stayed above 400 mph for a few readings, the check moves to every 15 seconds. (Jon, 2026-12-12: below that the plane is still climbing or turning.) A small plane or turboprop that never passes 400 mph stays on 3 seconds. That is fine, only less battery saved.
- [ ] **Back to 3 seconds below 300 mph** (Jon, 2026-12-12): once the speed drops below 300 mph, the check goes back to every 3 seconds, so descent and landing stay sharp. Between 300 and 400 mph it keeps whatever it was doing (the gap stops it flipping back and forth). Takeoff and climb start on 3 seconds and stay there until the speed passes 400 mph. *(The "few readings" count is Claude's. Change before authorizing if wanted.)*
- [ ] **Why:** less battery on a long flight, and fewer jumpy readings, so the compass needle moves calmer.
- [ ] The screen text still redraws every 1 second. Ground RTT (driving) is not touched.
- [ ] Tested with simulated GPS speeds (not a real flight). A real-flight check is Jon's.
- [ ] If this works, the "compass smoothing at altitude" line in Planner #4 gets updated to say only the real Android check is left.

## Build Planner

Resolved, built, dropped, or superseded items are not kept here. Their history lives in the Build Log (and `BUILD_LOG_ARCHIVE.md`). Items are numbered (#1, #2, ...); the Queue uses the same numbers.

### #2 Inventory: what Setup and the Trip Wizard really do today (re-checked 2026-12-11, after Build 150)
Audit only; nothing here is decided. Checked against the code and the Build Log, not re-tested on a phone.

**Real (works)**
- **Setup:** saves for real; home address lookup (Lookup Address, Nominatim) with latitude and longitude; Suggest Nearest Airport; Home Airport; speed, distance and temperature units (used by the driving screens, the weather cards and the report); backup export and import; Offline status with Clear cache and a loading bar.
- **Trip Wizard:** saved trips with real dates, computed status and progress, create / edit / delete, Past trips, Starts / Ends at home switches, restore checklist; forms for every step type with confirmation numbers and gentle validation; Add Another Flight / Stop; rearrange flights; Import Itinerary from .ics, PDF or pasted text; Text Clipboard Parser on Flight, Rental, Hotel, Uber and Destination; layover calculation with warnings.
- **Dashboard weather:** airport weather rating (METAR/TAF), Local Weather (hotel, Objective, near home), Drive Weather with ESTIMATE ONLY label and weather icons.
- **WhatsApp Report:** tick blocks you can move, stop picker, six speed buttons, bold and italic, connecting flights, Next stop, time zone line, weather with a °C or °F tick.
- **Offline mode:** the app works without a connection once saved.

**Not real yet:** nothing is left in this list. The gate box, the Dashboard gate line and the Layover Ground RTT button were removed in Build 151 (Jon, 2026-12-11: no gate in the app, and never going to do Layover Ground RTT). The rest moved to Planner #4. (Checked 2026-12-11: a code search for "coming soon", "disabled", "not available", placeholder and demo text, then a scan of every Wizard and Dashboard step in the running app, including a trip with a layover.)

**Greyed out only until it has what it needs (real, not placeholders):** Lookup Address and Suggest Nearest Airport (need a home address), Validated (already done), Copy Address and Ground RTT on Home, Uber Home, Hotel and Objective (need an address), Clear cache (needs the offline copy and a connection), Import buttons (need something to import).
**"Not available yet" messages (real states, not placeholders):** the airport weather line, the forecast beyond about 6 days, offline without a saved forecast, no location permission.
**What I could not check from here:** anything that needs a phone: GPS, compass, the torch, installing the app, and how it looks on your phone's real screen.

### #4 Step 4: the other real-logic items
Jon (2026-12-11): the gate lookup is dropped for good, and the gate was removed from the app (Build 151). Reason: a wrong gate could send him the wrong way through an airport, cause a missed flight, and lead to legal trouble. The airline's own app and the airport screens stay the source for gates. Relay, route map and FAA delays are dropped too. A confirmation number plus last name only works inside an airline's booking system, so there is no lookup from it; pasting an email into Import Itinerary is built (Build 58).

USPS address validation is dropped too (Jon, 2026-12-11): it needs a key, allows about 60 lookups an hour, gives no position, and live tests showed the hotel-name fallback (Build 132) already finds hotels whose street the map spells differently.

Reordering stops is dropped (Jon, 2026-12-11): too much can go wrong (typed dates stay with their stop, guessed airports follow the order). To change the order, make a new trip with the right dates.

Profile details (name, demographics) are dropped (Jon, 2026-12-11): nothing in the app uses them. Saved Addresses is dropped too (only home and the home airport are saved).

**Still open**
- SQLite persistence (profile, loyalty, Touchless, units, step defaults, projects, per-project wizard data). Today the app stores data in localStorage.
- Compass and cockpit telemetry are live from GPS; still open: smoothing at altitude and a real Android device check. The magnetometer is not used.

### #51 Dashboard: GPS hints and kind messages about your situation
Parked in the Planner (Jon's choice, 2026-12-12: so it is not built by accident; build #50 on a real trip first). Move back to the Queue when Jon wants it. Jon (2026-12-12): the GPS should be used for speed and for location, to catch things the schedule can not know: a delayed flight, traffic, a stop on the way. The app speaks kindly about it. Builds on #50.
- [ ] **When it runs:** only while the Dashboard is open, with the location permission the app already uses on the Home steps. A few readings over about a minute decide anything; one noisy reading never does. Nothing is sent anywhere, and nothing runs in the background.
- [ ] **Speed bands** (about): still or walking under 5 mph; a car 20 to 80 mph; in the air 150 mph or more. *(The numbers are Claude's. Change before authorizing if wanted.)*
- [ ] **Location rules,** using the places the trip already knows (home, airports, hotel, Objective): far from every one of them at air speed, or about 100 miles or more from the arrival airport and not on the road between the airport and the hotel, means still in the air. On the road between the airport and the hotel at car speed means driving there. At the hotel or the airport means arrived. *(The distances are Claude's. Change before authorizing if wanted.)*
- [ ] **It suggests, it never jumps.** When the GPS disagrees with the schedule, a small tap-to-accept chip appears ("Looks like you are in the air. Go to Flight?"). The words are "looks like", never "you are".
- [ ] **Kind messages** (plain, short, no jokes about problems):
  - Delayed flight (the schedule says landed, the GPS says in the air): "Looks like the flight is running late. Sorry about that. You are about N miles from [airport]." with the estimated arrival if it can be worked out.
  - Slow speeds on the drive (under about 15 mph for several readings, on the road to the hotel or airport): "Looks like traffic is slow. Arrival may be later than planned."
  - Stopped on the way (not moving for several minutes, away from the airport, hotel and home, on the route): "Looks like you made a stop. Take your time."
  - Arrived early or on time: "Looks like you are at [place]."
  *(All the wording is Claude's draft. Change before authorizing if wanted.)*
- [ ] **Takeoff and landing by speed, not altitude** (Jon, 2026-12-12: altitude does not work well on his phone; planes touch down at or below 140 mph). Speed rising past 150 mph: "Sounds like takeoff!" Speed dropping below 140 mph after being in the air: "Looks like you have landed. Welcome to [city]." The two different numbers stop it from flipping back and forth near one speed. Altitude is not used anywhere. *(The two messages are Claude's draft. Change before authorizing if wanted.)*
- [ ] **Six extra messages, no more** (Jon, 2026-12-12: limit them to about 5 or 6; he named the hotel, home and walking speeds near the airport). Takeoff and landing (above) count as two of the six. The other four: at the hotel before check-in ("Early bird. Check-in opens at 3."), home after the last step (Jon likes the couch or bed missing you; the line is picked from a few, for example "Welcome home. Your couch missed you." and "Welcome home. Your bed missed you.", a different one each trip), a long walk at the airport (walking speed near an airport for 10 minutes or more: "Long walk to the gate. Consider it cardio."), and crossing into a new time zone ("You just crossed into Central Time. Set your watch back an hour."). *(Jon named the first three; the time zone one is Claude's pick for the sixth. Change before authorizing if wanted.)*
- [ ] **Dropped for now:** "waiting at the airport" and "going away from the hotel (scenic route)". The second one is the riskiest, since a detour on purpose would make it wrong. They can come back later if Jon wants them.
- [ ] The plain situation messages stay as they were: still in the air or delayed, slow traffic, a stop on the way, and arrived at a place. They are not part of the six extras.
- [ ] **Light touch, used sparingly** (Jon, 2026-12-12: "just once in a while. No need to be a smarty pants about it"). A light-hearted line shows at most once per step, and each light-hearted line shows only once per trip. Delays and traffic come first as plain sympathy, with at most a mild joke after it. Nothing teases about driving fast. Facts always come before jokes, and a plain message (arrived, delayed, stopped) never carries a joke by itself. *(The "once per step, once per trip" limits are Claude's. Change before authorizing if wanted.)*
- [ ] **Limits, said plainly:** speed readings are poor indoors; a plane needs a window seat or location left on; a taxiing plane or a taxi can look like a car. That is why it only suggests.
- [ ] Tested with simulated GPS positions and speeds (not a real flight). A real-phone check is Jon's.
