🏏 Cricket Tournament & Live Scoring

A fully client-side cricket tournament management and ball-by-ball live scoring web application. No backend, no database server, no frameworks, no build tools, no external/CDN resources. Just open index.html and play.

Version: v5 (commit b378d24)
Author / Owner: Md Sayem Sobhan Milad
Repository: https://github.com/MdSayemSobhanMilad/cricket-tournament-live-scoring

---

Table of Contents

1. Quick Start
2. Default Login
3. Features
4. Technology Stack
5. Project Structure
6. Data Storage Schema
7. Permission Matrix
8. Settings & Rules Configuration
9. Scoring Engine Details
10. Points Table & NRR
11. Statistics & Man of the Match
12. PDF Scorecard
13. Backup & Restore
14. Activity Log
15. Running Tests
16. Limitations
17. Future Enhancements
18. Browser Support
19. License

---

Quick Start

1. Clone or download the repository.
2. Open index.html in any modern browser.
   · Double-click the file (works from file://)
   · or serve it with any static host (python -m http.server, GitHub Pages, etc.)
3. Log in with the default admin account (below).
4. Create a tournament → add teams & players → generate fixtures → start scoring.

No installation, no npm install, no build step, no internet connection required.

---

Default Login

Username Password Role
admin admin123 Admin

⚠️ Change the admin password immediately after first login via My Account → Change password.

There is no public sign-up. Only admins can create user accounts (Admin → Users).

---

Features

Public (no login)

· Browse all public tournaments, fixtures, points tables, statistics, and scorecards.
· View live and completed matches.
· Download PDF scorecards for any match.

Tournament Management

· Create tournaments with configurable format (T20 / ODI / Test / Custom), overs, ball type, squad size, and visibility (public/private).
· Lifecycle: draft → ongoing → completed → archived.
· Auto-generate round-robin fixtures (circle method) or knockout brackets with TBD slots.
· Manually add, edit, and delete fixtures.
· Clone settings from an existing tournament when creating a new one.

Teams & Players

· Add teams within a tournament.
· Add players one-by-one with a role (Batter / Bowler / All-rounder / Wicket-keeper).
· Bulk add via comma/newline-separated textarea — trims, drops empties, skips duplicates (case-insensitive), respects squad size, and reports exactly what was added/skipped.
· Roles are descriptive labels only — a wicket-keeper may bowl.

Match Setup

· Record toss (winner + decision → derives batting-first team).
· Select playing XIs per team (enforces players-per-team).
· Reorderable batting line-up.
· Choose openers and opening bowler before starting innings 1.
· At innings break: set chasing side's order and openers before innings 2.
· Manual innings declaration / No Result (washout) marking.

Live Scoring

· Run buttons 0 / 1 / 2 / 3 / 4 / 6 (boundary values configurable).
· Extras: wide, no-ball, bye, leg-bye, overthrow (each toggleable).
· Wickets: bowled, caught, LBW, run-out, stumped, hit-wicket, retired hurt.
· Free hit after no-ball (when enabled) — only run-out and retired-hurt permitted on free hit; a wide keeps the free hit alive.
· Unlimited undo/redo while live, across innings boundaries, back to ball zero.
· Multi-scorer conflict detection (updatedBy/updatedAt) prevents silent overwrites.
· Immediate persistence — refresh or crash mid-match loses nothing.
· Cross-tab live updates via the browser storage event.
· Scroll position preserved across ball entry / undo / redo / refresh.
· Undo/redo lock once the match is completed.

Automatic Calculations

· Points table with P, W, L, T, NR, Pts, NRR — always derived from completed matches, never cached.
· NRR with all-out innings charged the full overs quota.
· Bonus point (when enabled): winner's run rate ≥ 1.25× loser's earns +1.
· Tiebreaker order configurable (NRR / head-to-head / wins).
· Batting & bowling statistics from completed matches only.
· Man of the Match computed automatically.

Reporting

· Download PDF scorecard (real PDF 1.4, generated in-browser, no libraries) for live and completed matches.
· Print view via browser print dialog.

Administration

· Create / edit / delete users.
· Reset passwords, change roles (admin / user), activate / deactivate accounts.
· Edit global settings (defaults for all tournaments).
· View the activity log.
· Export / import full JSON backup.
· Factory reset.

---

Technology Stack

Layer Technology
Markup HTML5
Styling CSS3 (custom properties, no framework)
Logic Vanilla JavaScript (ES5-style, UMD-friendly)
Storage localStorage (data) + sessionStorage (session)
PDF Hand-written PDF 1.4 generator (no libraries)
Dependencies None

Constraints enforced throughout:

· No frameworks, bundlers, transpilers, or CDN resources.
· No backend or network calls at runtime.
· Every ball event persisted immediately.
· All scoring/points/stats/settings/PDF logic is pure (DOM-free) and unit-testable under Node.
· Every write action is permission-gated.

---

Project Structure

```
cricket-tournament-live-scoring/
├── index.html                 # The entire application (single file)
├── README.md                  # This file
├── js/
│   ├── scoring.js             # Ball-by-ball engine (pure)
│   ├── points.js              # Points table + NRR (pure)
│   ├── settings.js            # Settings resolver (pure)
│   ├── stats.js               # Batting/bowling stats + MoM (pure)
│   ├── storage.js             # Schema, CRUD, undo/redo, export/import
│   ├── auth.js                # Session handling + password hashing
│   ├── permissions.js         # can(action, resource) helper
│   ├── scrollkeeper.js        # Scroll-preservation helper
│   ├── pdf.js                 # PDF generator (pure)
│   └── app.js                 # Router, views, event handlers
└── tests/
    ├── scoring.test.js
    ├── storage.test.js
    ├── stats.test.js
    ├── scroll.test.js
    └── pdf.test.js
```

In the single-file build delivered here, all modules are inlined in index.html inside <script>. The structure above reflects the modular source layout for maintainability.

---

Data Storage Schema

localStorage["cricket_db_v5"]

```jsonc
{
  "version": 5,
  "createdAt": "2026-12-07T10:00:00.000Z",
  "users": [
    {
      "id": "u_abc123",
      "username": "admin",
      "passwordHash": "h1a2b3c4d5e6f7g8h",
      "role": "admin",            // "admin" | "user"
      "active": true,
      "createdAt": "2026-12-07T10:00:00.000Z"
    }
  ],
  "globalSettings": { /* see Settings section */ },
  "tournaments": [
    {
      "id": "t_xyz789",
      "name": "Premier League 2026",
      "format": "T20",
      "overs": 20,
      "ballType": "white",
      "visibility": "public",      // "public" | "private"
      "status": "ongoing",         // draft | ongoing | completed | archived
      "ownerId": "u_abc123",
      "startDate": "2026-12-01",
      "endDate": "2026-12-20",
      "createdAt": "2026-12-01T09:00:00.000Z",
      "settings": { /* tournament-level overrides */ },
      "teams": [
        { "id": "tm_a", "name": "Tigers" }
      ],
      "players": [
        { "id": "p_1", "name": "Tamim Iqbal", "teamId": "tm_a", "role": "Batter" }
      ],
      "matches": [ /* see Match schema */ ],
      "assignments": [
        { "userId": "u_def456", "role": "scorer" }
      ]
    }
  ],
  "activityLog": [
    {
      "id": "log_1",
      "at": "2026-12-07T11:00:00.000Z",
      "userId": "u_abc123",
      "username": "admin",
      "action": "tournament.create",
      "detail": "Premier League 2026"
    }
  ]
}
```

Match object

```jsonc
{
  "id": "m_123",
  "teamAId": "tm_a",
  "teamBId": "tm_b",
  "venue": "National Stadium",
  "date": "2026-12-05",
  "status": "live",             // upcoming | live | completed
  "noResult": false,
  "scorers": ["u_def456"],
  "toss": { "winnerId": "tm_a", "decision": "bat" },
  "battingFirstId": "tm_a",
  "currentInnings": 0,
  "currentBowlerId": "p_3",
  "setup": {
    "playingXI": {
      "tm_a": ["p_1", "p_2", "..."],
      "tm_b": ["p_8", "p_9", "..."]
    },
    "battingOrder": {
      "tm_a": ["p_1", "p_2", "..."],
      "tm_b": ["p_8", "p_9", "..."]
    }
  },
  "events": [
    {
      "i": 0,                    // innings index
      "r": 1,                    // runs off bat
      "extra": null,             // null | wide | noball | bye | legbye | overthrow
      "extraRuns": 0,
      "wkt": null,               // null | { type, outId, fielderId }
      "p": "p_3",                // bowler id
      "t": "2026-12-05T14:30:00.000Z"
    }
  ],
  "redoStack": [],
  "settings": { /* match-level overrides — overs only */ },
  "createdAt": "2026-12-01T09:00:00.000Z",
  "updatedBy": "scorer1",
  "updatedAt": "2026-12-05T15:00:00.000Z"
}
```

sessionStorage["cricket_session"]

```jsonc
{
  "userId": "u_abc123",
  "username": "admin",
  "role": "admin",
  "at": 1733578800000
}
```

The session ends when the browser session ends or the user logs out.

---

Permission Matrix

Hierarchy: Admin > Owner > Co-organizer > Scorer > Viewer > Public

Action Public Viewer Scorer Co-organizer Owner Admin
Browse public tournaments ✅ ✅ ✅ ✅ ✅ ✅
View private tournament ❌ ✅ ✅ ✅ ✅ ✅
Download PDF scorecard ✅ ✅ ✅ ✅ ✅ ✅
Score a match (assigned) ❌ ❌ ✅ ✅ ✅ ✅
Undo / redo (live match) ❌ ❌ ✅ ✅ ✅ ✅
Create tournament ❌ ❌ ❌ ❌ ✅ ✅
Edit tournament content ❌ ❌ ❌ ✅ ✅ ✅
Create / edit matches ❌ ❌ ❌ ✅ ✅ ✅
Assign scorers ❌ ❌ ❌ ✅ ✅ ✅
Manage assignments ❌ ❌ ❌ ✅ ✅ ✅
Edit tournament settings ❌ ❌ ❌ ✅ ✅ ✅
Delete tournament ❌ ❌ ❌ ❌ ✅ ✅
Manage users ❌ ❌ ❌ ❌ ❌ ✅
Edit global settings ❌ ❌ ❌ ❌ ❌ ✅
View activity log ❌ ❌ ❌ ❌ ❌ ✅
Export / import JSON ❌ ❌ ❌ ❌ ❌ ✅
Factory reset ❌ ❌ ❌ ❌ ❌ ✅

All permission checks go through the central can(action, resource) helper, and write handlers re-check before mutating data.

---

Settings & Rules Configuration

Settings inherit in three levels — Global → Tournament → Match. The most specific level that defines a value wins.

Setting Default Notes
Squad size 11 Max players per team squad
Overs per innings 20 Blank = unlimited (Test-style)
Players per team (match) null (inherit squad) Match-level override allowed
Ball type white white / red / pink (cosmetic)
Wide penalty 1 run 0–5
No-ball penalty 1 run 0–5
Free hit after no-ball On Toggle
Boundary four value 4 1–10
Boundary six value 6 1–12
Max overs per bowler Auto = ceil(overs/5) auto / custom / off
Byes / leg-byes / overthrows All on Individually toggleable
Points: win / tie / no-result 2 / 1 / 1 Each 0–10
Bonus point Off Winner run rate ≥ 1.25× loser's earns +1
Tiebreaker order NRR, head-to-head, wins Reorderable

Editing permissions:

· Global defaults: Admin only (Admin → Settings)
· Tournament overrides: Owner / Co-organizer / Admin (Tournament → Settings)
· Match overrides (overs, players per team, ball type): on the match edit form

The Settings UI shows a source badge (global / tournament / match) for each effective value, plus a Reset to global action that deletes the override.

Changing a setting affects subsequently computed behaviour without corrupting already-recorded ball events — derived state is always recomputed by replaying ball events under the effective settings.

---

Scoring Engine Details

Ball event model

Every delivery is stored as an immutable event object:

```js
{
  i: 0,                 // innings index (0 or 1)
  r: 1,                 // runs off the bat
  extra: null,          // null | 'wide' | 'noball' | 'bye' | 'legbye' | 'overthrow'
  extraRuns: 0,         // additional runs / byes / leg-byes / overthrow runs
  wkt: null,            // null | { type, outId, fielderId }
  p: 'p_3',             // bowler id
  t: '...'              // ISO timestamp
}
```

Full match state is always derived by replaying events under the active settings.

Legal-ball counting

· Wides and no-balls are not legal balls.
· Byes / leg-byes are legal balls.
· An over completes at 6 legal balls.

Runs accounting

· Wide: penalty + additional runs run.
· No-ball: penalty + bat runs (+ byes / leg-byes as extra runs).
· Bye / leg-bye: extra runs only.
· Overthrow: bat runs + extra runs, both charged to the bowler.
· Penalty runs do not count as runs crossed for strike rotation.
· Strike swaps when runs completed off the ball are odd, and at over end.

Wickets

· Bowler credited for: bowled, caught, LBW, stumped, hit-wicket.
· Bowler not credited for: run-out, retired hurt.
· Incoming batter takes the out batter's end (run-out uses the recorded out-end, then crossed-runs swap applies).
· Retired-hurt batters may return as incoming batters later.

Free hit

· The delivery after a no-ball is a free hit.
· On a free-hit ball, only run-out and retired-hurt dismissals are permitted.
· A wide on a free hit keeps the free hit alive.

Maidens

· An over with zero runs charged to the bowler is a maiden.
· Byes / leg-byes do not break a maiden and are not charged to the bowler.
· Bat runs, overthrows, wides, and no-ball penalties are charged to the bowler.

Bowling restrictions

· A bowler cannot bowl consecutive overs.
· Max overs per bowler (auto = ceil(overs/5) / custom / off) blocks ineligible bowlers with the reason shown.
· No role-based restriction — a wicket-keeper may bowl.

Innings end conditions

· Overs exhausted.
· All out (wickets = playersPerTeam - 1, with retired-hurt handling).
· Target reached in innings 2.
· Manual declaration.

Multi-scorer safety

The score record stores updatedBy / updatedAt. If the stored record changed since the scorer loaded it, the next ball / undo / redo is refused with a reload warning instead of overwriting. "Last updated by/at" is shown on scoring and public scorecards.

Undo / Redo

· Undo: one tap per ball, unlimited, back to ball zero. Button shows the current ball count.
· Redo: one ball at a time, across innings boundaries, showing redo depth.
· Scoring a new ball or manually starting an innings clears the redo stack.
· Undo/redo lock once the match is completed for every role.
· Undoing to zero total balls returns the match to upcoming with toss / XI setup preserved.

---

Points Table & NRR

Columns: P, W, L, T, NR, Pts, NRR

NRR formula:

```
NRR = (runsFor / oversFaced) - (runsAgainst / oversBowled)
```

· An all-out innings is charged the full overs quota (and the bowling side is credited the same).
· No-result matches are excluded from NRR.

Bonus point (when enabled):
Winner earns +1 if its run rate ≥ 1.25× the loser's run rate.

Ordering:

1. Points descending
2. Configured tiebreaker order (NRR / head-to-head / wins)
3. Alphabetical by team name (final fallback)

The table is always derived, never cached — deleting or resetting a match immediately updates it.

---

Statistics & Man of the Match

Each tournament has a Stats tab, computed from completed matches only, with an empty state before the first completed match.

Most Runs

Player · Innings · Runs · HS (HS*) · Average · Strike Rate · 4s · 6s

· Average = runs / dismissals
· Strike rate = (runs / balls) × 100

Most Wickets

Player · Wickets · Runs · Overs · Maidens · Economy · Best (BBI)

· Economy = runs / (balls / 6)
· Best = best wickets/runs in a single innings

Man of the Match

Computed automatically per completed match using a weighted score:

```
MoM score = runs + (wickets × 22) + (catches × 8) + (stumpings × 6)
```

The highest-scoring player is shown on the match page and in the PDF.

---

PDF Scorecard

· Real PDF file (PDF 1.4), generated in-browser, downloaded directly — no print dialog.
· A4 page size, hand-written PDF, standard Helvetica fonts, no libraries.
· Contents:
  · Tournament and match header
  · Venue / date / result / Man of the Match
  · Per-innings batting tables (with dismissal descriptions)
  · Extras breakdown, total, fall of wickets
  · Bowling tables (O, M, R, W, Econ)
  · Playing XIs
  · Generated ... · Page X of Y footers with automatic pagination and repeated table headers
· Works for live matches (scorecard so far, with live status) and completed matches.
· Works for all viewers, including public visitors, fully offline.
· File name: scorecard-<teamA>-vs-<teamB>-<yyyy-mm-dd>.pdf (sanitized).
· WinAnsi-safe text encoding: unsupported characters (emoji, some symbols) are mapped or dropped without corrupting the file. The taka sign (৳) maps to Tk.
· A secondary Print button using the browser print dialog remains available.

---

Backup & Restore

Admin → Data

· Export JSON: Downloads the entire dataset as a formatted .json backup file (cricket-backup-YYYY-MM-DD.json).
· Import JSON: Select a previously exported backup to restore the full dataset. Validates the file structure before replacing data.

Use this for:

· Device migration
· Pre-upgrade backup
· Sharing a dataset with another browser profile

⚠️ Import replaces all existing data in the current browser. Export first if you want to keep it.

---

Activity Log

Accessible at Admin → Activity Log.

Records every significant write action:

· Tournament create / delete / status change
· Assignment changes
· Player bulk adds
· Match start, innings 2 start
· Every ball (ball: <matchId> #<n>)
· Every undo / redo
· User create / password reset
· Settings changes

Each entry stores at, userId, username, action, and detail. Capped at 600 most recent entries.

---

Running Tests

The pure engines (scoring, points, stats, settings, PDF, scroll) are DOM-free and unit-testable under Node.

```bash
node tests/scoring.test.js
node tests/storage.test.js
node tests/stats.test.js
node tests/scroll.test.js
node tests/pdf.test.js
```

55 automated tests cover:

· Legal-ball counting and over completion
· Runs accounting for all extras
· Strike rotation and over-end swap
· Wicket credit and free-hit restrictions
· Maiden detection
· Bowling restriction enforcement
· NRR calculation (including all-out innings)
· Bonus point and tiebreaker ordering
· Batting / bowling statistics aggregation
· Man of the Match scoring
· PDF structural validity

---

Limitations

These are known and by design for this version:

1. Single-browser dataset. One browser profile holds the authoritative dataset. Scorers and spectators who need live sync must use tabs of the same browser. Cross-device real-time sync is out of scope.
2. Demo-grade authentication. Passwords are hashed with a simple non-cryptographic function and stored in localStorage. This is not production security — anyone with local access to the browser can read the data. Do not use for anything sensitive.
3. No global player registry. Player identity is by name within a tournament. The same player in two tournaments is two separate records.
4. No server, no payments, no messaging, no ball-tracking, no video. All explicitly out of scope.
5. Cross-tab sync is same-browser only (via the storage event). Not same-device across browsers, and not across devices.
6. PDF text is WinAnsi-limited. Non-Latin scripts (Bengali, Arabic, CJK, etc.) are dropped or mapped. Taka sign maps to Tk.
7. Undo/redo locks on completion. Post-completion correction requires Reset score (admin) + re-score, by design.

---

Future Enhancements

· Server-backed multi-device sync (still no frameworks — e.g. a minimal Node + JSON-file API, or Supabase/Firebase free tier).
· Cryptographic password hashing (WebCrypto PBKDF2 / Argon2 via WASM).
· Embedding a Bengali/Unicode font subset in the PDF generator.
· Super over support for tied knockouts.
· DLS (Duckworth-Lewis-Stern) for rain-affected matches.
· Player career aggregates across tournaments.
· CSV / Excel export of points and stats.
· Progressive Web App (PWA) manifest + service worker for offline install.
· Push notifications for match start / result.
· Tournament-level chart visualisations (runs per over, wickets per phase).

---

Browser Support

Tested on the latest versions of:

Browser Desktop Mobile
Chrome ✅ ✅
Edge ✅ ✅
Firefox ✅ ✅
Safari ✅ ✅
Android browsers — ✅

Requirements: JavaScript and localStorage enabled.

Runs from file:// (double-click index.html) or any static host. No internet connection required at runtime.

Mobile-first responsive layout — the scoring pad is designed to be thumb-operated on a phone.

---

License

This project is provided as-is for educational and personal tournament use. See the repository for license details.

---

Built with plain HTML, CSS, and vanilla JavaScript — no backend, no frameworks, no build tools. 🏏
