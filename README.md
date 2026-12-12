# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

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

### Build 153 — v1.93 — Remove the "Coming soon" parser button (#52)
`script.js`: the disabled "Text Clipboard Parser / Coming soon" fallback line in `parserButtonHTML()` is gone. Done in the same commit as Build 154.
Worked? Yes. Tests: 3 (t53: no "Coming soon" on the wizard steps or in `script.js`, working parser buttons still show). JS errors: 0.

### Build 154 — v1.94 — Airborne RTT checks GPS every 15 seconds at cruise (#53)
`script.js`: `airEveryMs`, `airCruiseN`, `setAirEvery()`, the speed check in `onAirPos()` (above 400 mph for 3 readings → 15 s; below 300 mph → 3 s; between keeps the gap; start of the screen resets to 3 s), `airStatusNow()` limits follow the gap (3 s: 3.5 s and 9 s as before; 15 s: 15.5 s and 50 s, so the screen does not show NO GPS between checks, a side effect Claude added). `index.html`: `script.js?v=99`. Version 1.92 → 1.94 (two builds in one commit).
Worked? Yes. Tests: 8 (t53 with simulated GPS and a fake clock: 3 s checks while slow, 15 s at 450 mph, status stays GPS LOCK, 15 s kept at 350 mph, back to 3 s at 250 mph, 350 mph on the climb stays 3 s, version). JS errors: 0. Not checked: a real flight, the full Airborne cruise-time estimate with slow fixes.

## Build Queue

| # | Item | Target version |
|---|---|---|
| #54 | WhatsApp report: a "Whole trip" tick, one message for every stop | v1.95 |

### #54 WhatsApp report: a "Whole trip" tick, one message for every stop
Not yet authorized to build. Jon (2026-12-12): today one report is built for each stop; he wants one message for the whole trip, like this sample (made-up names):
```
📅 Trip start: Sun, Jan 4
*Delta* 🛫 6:00 AM _Cincinnati, OH_ → _San Diego, CA_ 9:10 AM 🛬
🏨 *Sample Inn San Diego*
🗺️ San Diego, CA
🗓️ Jan 4 - Jan 11
🏥 *First Clinic*
🕐 *Pacific Time*, - 3 hr

*United* 🛫 2:00 PM _San Diego, CA_ → _Milwaukee, WI_ 8:30 PM 🛬
🏨 *Sample Inn Milwaukee*
🗺️ Waukesha, WI
🗓️ Jan 11 - Jan 18
🏥 *Second Clinic*
🕛 *Central Time*, - 1 hr

*Delta* 🛫 ... _Phoenix, AZ_ → _Cincinnati, OH_ ... 🛬
📅 Trip end: Sun, Jan 25
```
- [ ] **Where:** a "Whole trip" tick inside the current WhatsApp report (Jon: option A). It reuses the speed buttons, Save to, the bold and italic ticks and the °C tick. *(Where in the modal is Claude's pick. Change before authorizing if wanted.)*
- [ ] **What it has,** in trip order: "Trip start" date line; for each stop its flights (layovers shown the same way as today), hotel name, hotel city and state, hotel dates, Objective, and the time zone line; the flight home at the end; "Trip end" date line. A stop with no Objective skips that line. *(The order of lines follows the sample.)*
- [ ] **Left out** (Jon, 2026-12-12): weather lines, and the hotel street (the 📍 line never shows in this report).
- [ ] The per-stop tick boxes and block order of the normal report do not apply while "Whole trip" is on. Switch it off and the normal report is back as it was. *(Claude's choice. Change before authorizing if wanted.)*
- [ ] Tested with a three-stop made-up trip and the one-stop trip, checking the text against the sample. A real WhatsApp send is Jon's.

## Build Planner

Resolved, built, dropped, or superseded items are not kept here. Their history lives in the Build Log (and `BUILD_LOG_ARCHIVE.md`). Items are numbered (#1, #2, ...); the Queue uses the same numbers.

### #4 Step 4: the other real-logic items
Jon (2026-12-11): the gate lookup is dropped for good, and the gate was removed from the app (Build 151). Reason: a wrong gate could send him the wrong way through an airport, cause a missed flight, and lead to legal trouble. The airline's own app and the airport screens stay the source for gates. Relay, route map and FAA delays are dropped too. A confirmation number plus last name only works inside an airline's booking system, so there is no lookup from it; pasting an email into Import Itinerary is built (Build 58).

USPS address validation is dropped too (Jon, 2026-12-11): it needs a key, allows about 60 lookups an hour, gives no position, and live tests showed the hotel-name fallback (Build 132) already finds hotels whose street the map spells differently.

Reordering stops is dropped (Jon, 2026-12-11): too much can go wrong (typed dates stay with their stop, guessed airports follow the order). To change the order, make a new trip with the right dates.

SQLite persistence is dropped (Jon, 2026-12-12): not needed; the app keeps using localStorage.

Profile details (name, demographics) are dropped (Jon, 2026-12-11): nothing in the app uses them. Saved Addresses is dropped too (only home and the home airport are saved).

**Still open**
- Compass and cockpit telemetry are live from GPS; still open: a real Android device check (GPS now checked every 15 s at cruise, Build 154). The magnetometer is not used.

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
