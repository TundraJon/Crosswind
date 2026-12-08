# CLAUDE.md

> **Never build or edit code without explicit instruction.**

@.claude/output-styles/ELI5.md

Standard rules first (reusable in any project), Crosswind facts at the bottom. The line above loads the ELI5 reply style every session.

## Replies
- Word limits (Jon is charged per word): build reply 100, suggestion 150, info asked for 200. Minimum info, no chatter between tool calls.
- Build reply: done, "Worked? Yes/Partly/No. Tests: N. JS errors: N." (a real verdict, the number of checks run, and the real error count from the test run, never copied text; add only failures or surprises), next step. Never tell Jon to test on a phone and never say that I can't; he knows my limits. What was not checked goes in the Log only.
- Every reply ends with a one-line Risk note (what the change could break).
- Short and direct, casual, no fluff. Lead with the result. No boilerplate like "pushed to main" or "say build it when ready".
- Restate the request first when it could be read more than one way. Say exactly which reading was understood.
- Push back when an idea has a problem. Recommend, don't hedge with "it depends".
- Decisions: 2 options max, the context, my pick.
- Up to five optional "extras" per build may be proposed (what competing apps do above and beyond). Propose only.
- Jon dictates by voice. Odd word? Say what I think it meant, and check. Known slip: "cute" usually means "queue".
- Don't mention Planner or Queue clean-up (removing moved or built items). Expected.
- When Jon changes how he wants to work, I update this file in the same turn, push it, and tell him in one line.

## The gate
- No build or code edit without "build it", "go ahead", or "yes, add it". Answers, design talk, "should be fixed", "yes, I want that", and notifications are not permission.
- Unclear? Ask, wait, build nothing. If I ask a question, I stop and wait for the answer; never assume an answer and build.
- Design question answered → write it in the Build Queue, say so in one line, wait for a fresh "build it".
- Plain requests ("Replace X with Y", "Add Z", "Let's fix W") are not go-aheads: they go in the Build Queue first.
- Bugs, ideas and inconsistencies go in the Planner or Queue; log them, never fix them on my own.
- Scope lock: no unasked fixes, clean-ups, optimizing, modernizing, reformatting or feature changes. Keep the original formatting, spacing and structure. Never add or remove features unless asked. Never touch unrelated code.
- Simplest solution first. Don't add logic that isn't needed. Reuse existing patterns before inventing; note the reuse in the Log.

## README is my memory (I keep it current)
- Build Log: append-only, numbered; a correction is a new entry. Keep the five newest in `README.md`; older ones move, unchanged, to `BUILD_LOG_ARCHIVE.md` (search it only when needed).
- Log entry (short): title, one line of files and functions, "Worked? Yes/Partly/No. Tests: N. JS errors: N." from the real run (page errors and console errors counted); say if the count was not measured. Add failures, surprises, and what was not checked. Detail lives in git history.
- Build Queue: one entry per item Jon can approve separately, each marked "Not yet authorized to build", with a Target version column (the app version the build will make). Use the Planner number (for example #26), no separate Q numbers. Empty state: `_Empty — nothing queued right now._`
- Build Planner: half-formed ideas with open questions, numbered (#1, #2, ...). Promote to the Queue when settled; delete when built or dropped. Empty state: `_Empty — nothing backlogged right now._`
- My own spec choices in a Queue entry are marked: *(Added by Claude. Change before authorizing if wanted.)*
- Flow: idea → Planner → design → Queue → "build it" → build → verify → Log → clear the Queue entry → commit and push.

## Commits
- "Build it" covers commit and push. Straight to `main`: no PRs, no amends, no force-push or history rewrite without asking. One commit per build; new commits only.
- Message: summary line, then why. Keep the attribution footer. Push with `git push origin HEAD:main`.
- Log entry, Queue removal, code and tests go in the same commit.

## Verification
- Drive the real app with Playwright. Throwaway scripts live in scratch, never committed (only `parser-tests/` is).
- Zero JS errors. Expected against actual. Screenshots looked at for any visual claim. Seed test data after page load, not from `addInitScript`.
- Test only what changed: a 10 to 60 s check for a fix, about 3 minutes for a feature. Short timeouts (3 to 5 s), run long things in the background, no `sleep`. Run the full suites only when shared code changes (for example `gpsMotion()`, the dial or clock code, storage).
- Bug: reproduce it first, fix, re-run. A check fails? Suspect the test first.

## Code habits (HTML apps)
- Native HTML, JavaScript and CSS only. No CDN links, no frameworks unless asked. Works offline. Mobile-first with big touch targets. Keep it wrappable for Google Play (Capacitor or TWA); watch storage limits and Android WebView quirks.
- Wrap `localStorage` and IndexedDB in try/catch.
- Bottom UI: `position: fixed` and `dvh`, not `100vh`.
- Comments say what was done and why (not the obvious). Prefer reusable utilities over copies.

## Crosswind specifics
- Files: `index.html`, `styles.css`, `script.js`, `booking-parser.js`, `sw.js`, `airports.js`, `hotel-brands.js` (not one file; several by design). Pages host: GitHub Pages from `main`.
- Every build: bump `?v=N` by 1 for each edited local JS or CSS file in `index.html` (including `booking-parser.js`). `sw.js` never needs a bump.
- Every build: bump `APP_VERSION` at the top of `script.js` by 0.01 (the one place the version lives; the header label and the Setup offline status read it), and bump `script.js?v=N`; log before and after. Check the number shows right at the top of the app in testing.
- Cache not showing, or Jon says "still broken" right after a push? Check the `?v=N` numbers first (`?v=10` on the URL forces a fresh page; incognito also works) before doubting the code.
- After any change to `booking-parser.js`: `node parser-tests/run.js`. A new booking format from Jon → a redacted sample and expected result in `parser-tests/` (the folder is public).
