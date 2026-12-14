# Production Stakeholder Board

Stakeholder priority tracker with cloud sync via Firebase Auth + Firestore.

**Live:** https://birria-corp.github.io/Production-Stakeholder-Board

## Features

- **Priority Stack** — drag-to-reorder active items; click row body to open drawer; due date badge and blue backlog dot shown inline
- **Bucket Columns** — In Progress / Up Next / On Horizon; click card to open drawer
- **Card Drawer** — title, bucket, priority, owner, due date, tags, current status summary, Jira cards, append-only change log
- **Jira progress** — link Jira cards to an ask (paste a key or URL). Each ask shows a TO-DO tag until a Spike card is linked, then an overall progress bar and "N cards (X spikes, Y features)". The bar is the average of every counted card's stage (To Do 0%, In Progress 20%, Ready for QA 40%, Ready for PO 60%, Ready for Prod 80%, Done 100%). Cancelled cards are excluded. The drawer lists each card with its own bar, and spikes show their feature cards indented below. An ask with only spikes shows a striped "Scoping" bar.
- **Update from folder** — 📁 Update writes `board-latest.json` into a OneDrive folder and reads `update-*.json` files from it (Chrome/Edge). Each update shows a preview and is merged only when you click Apply. Updates carry Jira card stages and plain-language "since last meeting" text. Files can also be applied one by one with "Apply update file".
- **Card In Backlog** — blue dot indicator on stack rows and bucket cards; checkbox in drawer
- **Copy for Slack** — one-click copy grouped by bucket with date header, priority labels, due dates, progress percent and card total (or TO-DO)
- **Meeting Panel** — attendees, date, notes; Complete Meeting copies summary, clears completed from stack, and saves a progress snapshot (clears the since-last-meeting text)
- **Completed / Archive** — completed items auto-archive after 30 days when the app loads (there is no archive viewer yet)
- **Cloud sync** — Google sign-in via Firebase Auth; Firestore sync for sb_v3 and sb_meeting
- **Topbar** — 📋 Copy for Slack; ☁ Sign in / email + ☁ Sync + Sign out; ⚙ Settings
- **Settings modal** — font scaling (A-/A+), version check, export, import
- **PWA** — manifest.json + sw.js; network-first for page loads and version.json; GET-only filter

## File Structure

| File | Purpose |
|------|---------|
| `index.html` | Full app — React 18 via Babel standalone, all CSS + JS inline |
| `sw.js` | Service worker — cache busting, GET-only filter |
| `manifest.json` | PWA manifest |
| `version.json` | Remote version string for update check |
| `icon-192.png` | PWA icon |
| `icon-512.png` | PWA icon (large) |
| `icon-32.png` | Favicon |
| `README.md` | This file |
| `CONTEXT.md` | Session context for resuming work in Claude |
| `PSB-README.md`, `PSB-CONTEXT.md` | Older duplicates of the two files above (stale at v3.9). Safe to delete. |

## Update Workflow

1. Edit files via GitHub web editor
2. Bump version in all 3 locations: `APP_VERSION` in `index.html`, `CACHE_VERSION` in `sw.js`, `version.json`
3. Unregister SW in browser (Application → Service Workers → Unregister)
4. Hard refresh (Ctrl+Shift+R)

## Firebase Setup

- Project: `zeptrack-f8720` (display: birria-corp-apps)
- Auth: Google sign-in via signInWithPopup — desktop Chrome only
- Firestore paths: `users/{uid}/data/sb_v3`, `users/{uid}/data/sb_meeting`
- `sb_v3` holds `{items, meta}`; `meta` carries applied update ids, since-last-meeting text and the meeting snapshot
- `sb_fontsize` stays local only
- The sync folder handle is stored in this browser's IndexedDB (`psb-sync`) and is never synced

## Update from folder

1. Click 📁 Update, then Choose folder (for example `Issues\_psb-sync`). Chrome asks once per session to allow access.
2. The app writes `board-latest.json` there and keeps it fresh while access is allowed.
3. An update file named `update-YYYY-MM-DD.json` dropped in the same folder shows up with a preview. Click Apply to merge it. Applying the same update twice does nothing.
4. Update files match asks by item `id` and Jira cards by `key`, and only change the fields they list.

## Version History

| Version | Changes |
|---------|---------|
| v5.1 | Lane badge left of each ask title on the JSEAL tab only: blue badge with a crossed-swords emoji for Sword, red badge with a shield emoji for Shield. Replaces the grey Shield text tag. |
| v5.0 | Admin-only "JSEAL Current Work" tab (signed in as an `ADMIN_UIDS` account). Same priority stack, buckets, drawer and Update flow. Stakeholder asks are read live from the Stakeholder store, so both tabs show identical data; JSEAL-only asks live in `sb_jseal`. Sword/Shield lane filter. Jira cards show a status pill and Dev Owner (Jira assignee). Jira links, Dev Owner and epic links are hidden from signed-out and non-admin viewers, and Dev Owner is left out of Export for them. New files in the sync folder: `jseal-latest.json` (out) and `jseal-update-*.json` (in, can carry `newItems`). Versions 4.3 and 4.4 are not listed here. |
| v4.2 | Update from folder: saved folder path box with Copy path button (paste into the folder dialog's address bar); note that the dialog hides files |
| v4.1 | Jira cards per ask with TO-DO tag, overall and per-card progress bars, card totals; Update from folder (snapshot out, update files in); since-last-meeting text; Copy for Slack shows progress; meeting state lifted so cloud sync reloads it; service worker serves page loads network-first; stray script tag removed; docs corrected |
| v4.0 | Extend font size steps — add 135%, 146%, 158% |
| v3.10 | Fix Settings modal overlay CSS class mismatch (font buttons now work) |
| v3.9 | Fix _reloadAppState to reload meeting state after cloud sync |
| v3.8 | Fix font size buttons (Unicode minus broke Babel compilation) |
| v3.7 | Move auth to topbar; settings modal for Export/Import/Font/Update |
| v3.6 | Switch to zeptrack Firebase project; ESM module; popup auth |
| v3.5 | setPersistence SESSION attempt (superseded by v3.6) |
| v3.0-3.4 | Firebase auth iteration (redirect, compat SDK, banner timing) |
| v2.9 | Move Firebase scripts to head |
| v2.4-2.8 | Firebase Auth + Firestore iterations |
| v2.3 | Remove strikethrough on completed stack rows |
| v2.2 | Card In Backlog blue dot indicator |
| v2.1 | New app icon, favicon |
| v2.0 | Due date badge on stack rows; click-to-open; due date in Slack copy |
| v1.9 | Copy for Slack: date header |
| v1.8 | Copy for Slack: bracket priority labels |
| v1.7 | Copy for Slack button |
| v1.6 | Font scaling fix |
| v1.0 | Initial release |
