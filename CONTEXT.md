# Claude Session Context — Production Stakeholder Board
> Paste as first message in a new chat (or store as Project Document) to resume immediately.

---

## Who I Am
- **Name:** Grandmaster (Spencer Thompson)
- **Role:** Data Product Owner
- **GitHub org:** `birria-corp`
- **Goal:** Build and maintain lightweight single-file HTML apps hosted on GitHub Pages
- **Claude goes by:** Fez

---

## Product

### Production Stakeholder Board
- **Repo:** `https://github.com/birria-corp/Production-Stakeholder-Board`
- **Live URL:** `https://birria-corp.github.io/Production-Stakeholder-Board`
- **Current version:** v5.1
- **Files:** `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `icon-32.png`, `version.json`, `README.md`, `CONTEXT.md`
- **Stack:** Single-file HTML, React 18 via Babel standalone, localStorage, PWA

**Key features:**
- Two-zone priority stack: Completed This Cycle (collapsible) + Active Priority
- Completed items sorted oldest→newest, no strikethrough, green left border
- Active items drag-to-reorder; click row body opens drawer; due date badge (📅) inline
- Bucket columns: In Progress / Up Next / On Horizon; click card anywhere to open drawer
- Card In Backlog: blue dot right of priority badge; checkbox in drawer
- Card drawer: title, bucket, priority, owner, due date, tag chips, current status summary, Jira cards list, append-only change log (there is no progress slider)
- Jira progress: each ask holds `jira` cards (type spike or feature, parentKey, stage, blocked, cancelled). TO-DO tag until a Spike is linked. Item percent = average stage fill of all counted cards (To Do 0, In Progress 20, Ready for QA 40, Ready for PO 60, Ready for Prod 80, Done 100). Cancelled excluded. Cards flagged `subtask: true` (set by /board-update) are hidden in the Jira Cards list and excluded from percents. Only spikes = striped "Scoping" bar. Card total text: "N cards (X spikes, Y features)". Blocked keeps pre-block stage, red marker. Drawer rows show per-card bars, spikes with features indented.
- Update from folder: 📁 Update modal. File System Access API (Chrome/Edge), folder handle in IndexedDB `psb-sync`. Writes `board-latest.json`, reads `update-*.json`, preview then Apply, idempotent by `updateId`, merge by item id and card key. Fallback: Apply update file (file picker). Planned folder: `Issues\_psb-sync`.
- Since last meeting: Marvin writes `sinceSummary` per ask and `boardSummary` in the update file; stored in `meta`; cleared by Complete Meeting, which also saves `meetingSnapshot`.
- Copy for Slack: groups active stack by bucket (🟠🟡🔵🟣), bracket priority labels [High], due date if set, progress percent and card total (or TO-DO), header: 📋 Priority Stack - as of M/D/YY
- Meeting panel: attendee list, date, notes, Complete Meeting copies summary + clears completed
- Cloud sync: Google sign-in via Firebase Auth (signInWithPopup); Firestore sync for sb_v3 + sb_meeting; conflict prompt on login
- Topbar: 📋 Copy for Slack | ☁ Sign in (signed out) / email + ☁ Sync + Sign out (signed in) | ⚙ Settings
- Settings modal: font scaling (A-/A+), version/update check, Export, Import
- SW: network-first for index.html/version.json, cache-first for assets, GET-only filter

---

## Key Technical Decisions

### localStorage Keys
- `sb_v3` — `{items, meta}` (synced to Firestore); `meta` = lastMeetingAt, meetingSnapshot, appliedUpdateIds, sinceSummary, sinceAt, boardSummary
- `sb_meeting` — meeting panel state (synced to Firestore)
- `sb_fontsize` — font preference (local only, never synced)

### Firebase Auth
- Project: `zeptrack-f8720` (display name: birria-corp-apps)
- Firebase Hosting deployed on this project — required for `/__/firebase/init.json` auth handler
- Auth method: `signInWithPopup` — desktop Chrome only, no COOP issues
- Module: `type="module"` ESM imports with explicit `window.*` assignments
- No `setPersistence` — LOCAL (IndexedDB) works fine on desktop Chrome
- No redirect fallback
- Firestore paths: `users/{uid}/data/sb_v3`, `users/{uid}/data/sb_meeting`
- `window._signIn`, `window._signOut`, `window._syncNow` exposed to window
- `window._authUser` + `authChanged` CustomEvent bridges module → React state
- `window._showToast` + `window._reloadAppState` exposed in React useEffect
- `_reloadAppState` reloads both items AND meeting state from localStorage

### Version Bumping (3 files every release)
- `APP_VERSION` in `index.html`
- `CACHE_VERSION` in `sw.js`
- `version.json`

### SW Behavior
- Cache name: `psb-v{CACHE_VERSION}`
- Network-first: `index.html`, `version.json`
- Cache-first: all other assets
- GET-only: `if (e.request.method !== 'GET') return;`
- Auto-purge old cache on activation

### GitHub Deploy
- Upload via GitHub web editor
- After deploy: unregister SW (Application → Service Workers → Unregister) + hard refresh (Ctrl+Shift+R)

### Known Pitfalls
- Unicode minus (`−`) or HTML entities (`&#x2212;`) in JSX button text cause silent Babel compilation failure — use plain ASCII `A-`
- Firebase Auth requires Firebase Hosting to be deployed on the project — `/__/firebase/init.json` must resolve
- `signInWithRedirect` fails on GitHub Pages due to COOP + IndexedDB — always use `signInWithPopup` on desktop
- `type="module"` scope: all functions used by HTML onclick must be explicitly assigned to `window` inside the module
- A raw `>` or `}` in JSX text fails to compile; write `{' -> '}` or use words
- Stale `PSB-README.md` and `PSB-CONTEXT.md` are duplicates and safe to delete

---

## Version History

| Version | Changes |
|---------|---------|
| v5.1 | Lane badge (`LaneBadge`) left of the title on JSEAL tab stack rows and bucket cards: blue sword, red shield. JSEAL tab only; `showLane` prop on PriorityStack and BucketCols. |
| v5.0 | Admin-only JSEAL Current Work tab. `ADMIN_UIDS` (Truthsayer pattern) gates the UI; Firestore `users/{uid}/{document=**}` rule already covers `sb_jseal`, no rules change. Tab reads stakeholder asks live from `sb_v3` (own order in `jRank`), JSEAL-only asks in `sb_jseal` (localStorage + Firestore `users/{uid}/data/sb_jseal`). Card field `assignee` (Dev Owner) plus stage pill. Non-admin: no Jira links, no Dev Owner, no JSEAL tab. Sync folder adds `jseal-latest.json` and `jseal-update-*.json` (`applyJsealUpdate`, `newItems` creates asks, Shield cards stay off the Stakeholder board). Items carry `lane` sword or shield. Not built: meeting panel and Copy for Slack on the JSEAL tab. Versions 4.3 and 4.4 not listed here. |
| v4.2 | Update from folder: saved folder path box + Copy path button (path stays in localStorage `sb_syncpath`, never in code) |
| v4.1 | Jira cards, TO-DO tag, overall and per-card progress bars, card totals; Update from folder; since-last-meeting text; Slack copy shows progress; meeting state lifted (cloud sync reload fix); SW network-first for page loads; stray script tag removed; docs corrected |
| v4.0 | Extend font size steps — add 135%, 146%, 158% |
| v3.10 | Fix Settings modal overlay CSS class mismatch (font buttons now work) |
| v3.9 | Fix _reloadAppState to reload meeting state after cloud sync |
| v3.8 | Fix font size buttons (Unicode minus broke Babel compilation) |
| v3.7 | Move auth to topbar; settings modal for Export/Import/Font/Update |
| v3.6 | Switch to zeptrack Firebase project; ESM module; popup auth |
| v2.3 | Remove strikethrough on completed stack rows |
| v2.2 | Card In Backlog blue dot indicator |
| v2.1 | New app icon, favicon |
| v2.0 | Due date badge on stack rows; click-to-open; due date in Slack copy |
| v1.9 | Copy for Slack: date header |
| v1.8 | Copy for Slack: bracket priority labels |
| v1.7 | Copy for Slack button |
| v1.0 | Initial release |
