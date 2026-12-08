# Crosswind
Ultimate Work Travel Companion

Live: https://tundrajon.github.io/Crosswind/

Working rules for the AI live in `CLAUDE.md`. The three sections below are the project's running memory.

Stack: three static files (`index.html` markup, `styles.css`, `script.js`; no build tool), show/hide `<div class="screen">` navigation, Android-only, Capacitor wrap later. Dark "cockpit" theme (Chakra Petch + Michroma).

## Build Log

The five newest builds. Older entries: `BUILD_LOG_ARCHIVE.md` (search it only when needed).

### Build 112: Import Itinerary: Text Clipboard Parser button (completed)
- [x] `index.html`: button `#itinClip` in the Import Itinerary dialog, above "Or paste text". `script.js`: its handler reads the clipboard (same try/catch as `startClipParser()`), fills `#itinPaste`, and calls `readItinerary()`. Cache-bust `script.js?v=55→56`. Version v1.51→v1.52.
- Worked? Yes, 0 JS errors. Empty clipboard: "Nothing could be read from the clipboard. Paste the text here." Jon's National booking on the clipboard: one tap shows the preview "Rental car — National"; Import trip; the Rental step shows Full-Size.
- **Not checked:** a real phone's clipboard permission prompt; the dialog's look (no screenshot looked at).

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

## Build Queue

| # | Item | Target version |
|---|---|---|
| #14 | Loyalty programs: paste them all in one shot, the app sorts them (airline, rental, hotel, TSA) | v1.57 |

### #14 Loyalty programs: paste them all, the app sorts them
Not yet authorized to build. Jon: a faster way to load loyalty programs; he can paste all of them in one shot (airline, rental and hotel lists, and a TSA line) and the app works out where each goes. A program today is `{ type, name, id }`. His examples are lists, one program per line: a name, a tab, a number (airlines: Alaska Airlines, American Airlines, Delta, Frontier, Jet Blue, Southwest, Spirit, United; rentals: AAA, Avis, Enterprise, National; hotels: Best Western, Hilton, Hyatt, Marriott, Radisson, Wyndham; plus "TSA Known Traveller").
- [ ] `index.html`, `script.js`: one "Text Clipboard Parser" button on the Setup Loyalty Programs card, next to "+ Add Program". It reads the clipboard (same try/catch as the other parsers), or shows a paste box if it cannot. *(Added by Claude. Change before authorizing if wanted.)*
- [ ] Each line becomes a name and a number: split at the tab; with no tab, at the last space, colon, or dash. A name with no number is added with no number. Extra spaces and blank lines are dropped.
- [ ] Sorting, by name, against lists the app already has: the airline names (`CrosswindBooking.CARRIERS`, which needs to be exposed more fully, plus the longer names such as Alaska Airlines), the rental companies (`RENTALS` in `booking-parser.js`, exposed the same way), and the hotel chains and brands (`hotel-brands.js`). A name with "TSA", "Known Traveler", "Known Traveller" or "PreCheck" goes to the KTN field (`ktnInput`), not to the programs. A heading line in the paste (a line with no number, like "Airlines", "Car rentals", "Hotels") sets the kind for the lines under it, and wins over a guess.
- [ ] A name that cannot be sorted (for example AAA, or a spelling the lists do not know) shows an Airline / Rental / Hotel picker; its box is not ticked until Jon picks one.
- [ ] The preview, before anything is saved: grouped by where each row goes (Airline programs, Rental programs, Hotel programs, KTN field). Each row has a tick box and a state: **New** (ticked), **Number changes** old → new for a name that already exists (shows both values; ticked, and the tick lets Jon skip the replacement), **Already there** with the same number (not ticked). Names are compared ignoring case and spaces, so "Jet Blue" finds an existing "JetBlue". Nothing is replaced unless its box is ticked. Button: "Add N". Names are saved as typed in the list.
- [ ] Saves with `saveProfile()` and refreshes the lists. Works offline.
- Test with made-up numbers only (the real numbers are never put in the repo). Jon's four lists are the test cases, pasted separately and all in one; plus the TSA line, a heading-led paste, a name that is not recognised, and a changed number.
- Files: `index.html`, `script.js`, `booking-parser.js` (expose the lists), maybe `styles.css`. Cache-bust +1 on each file edited. `parser-tests/run.js` after any `booking-parser.js` change. Version +0.01 (v1.57).
- **Not included:** tidying names to a master list; importing from a file; a button per kind (the one button covers all).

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
