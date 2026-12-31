# 03 — Features (Built)

> **For developers and AI Agents-Claude and Codex etc.** This file helps developers understand the code. The code is always the source of truth: if this file and the code disagree, trust the code. This file may be out of date.
>
> **Created:** 2026-11-01 · **Last updated:** 2026-12-31, 18:57 IST

Every feature in the Android app today, what it does for the user, and the evidence behind it. Nothing here is planned-only; planned work lives in the [checklist](../03-planning/02-checklist.md).

**Evidence levels**
- ✅ **Verified**: seen working on the emulator (Pixel 8 image, Android 16), with the test described.
- 🧪 **Tested**: covered by automated tests, not yet seen on a device.
- 🔨 **Built**: in the app, not yet verified. Treat as unproven until checked.

---

## Privacy and blocking

- **Ad and tracker blocking** ✅
  - *What:* Brave's open-source engine (adblock-rust, unmodified) checks every request a page makes against EasyList (ads) and EasyPrivacy (trackers), about 134,000 rules, and blocks matches before they download.
  - *Benefit:* fewer ads, fewer companies following you between sites, and fewer files downloaded.
  - *Evidence:* adblock-tester.com score **100/100**. A test page with exactly 5 ad/tracker requests showed **5 blocked**, and its 3 normal files still loaded. Across 10 heavy sites (BBC, CNN, Reddit, YouTube, NYT and others), **4,360 requests blocked in ~2 minutes**. Average check on an M4 Mac: **1.8 µs per request**.

- **Per-site switches: Ads, Trackers, Pop-ups** 🔨
  - *What:* shield → one main switch, plus **Advanced** with separate switches for each, remembered per site.
  - *Benefit:* if a site breaks, turn off only what's needed, only on that site.
  - *Evidence:* built on two separate engines (EasyList and EasyPrivacy). The switches' effect hasn't been checked on a device. The split is close but not exact, because the two lists overlap slightly.

- **Pop-up and redirect guard** ✅
  - *What:* windows a page opens by itself are stopped; a link or button you tap that opens a new window opens as a new tab (one per tap), like Chrome. A sign-in window that closes itself brings back the page that opened it. Pages can't send the whole tab to another site unless you tapped.
  - *Benefit:* no surprise pop-unders or redirect chains, which are common on adult sites, while "open in new tab" links, "Sign in with Google" and share buttons still work.
  - *Evidence (2026-11-05, `scripts/qa-run.sh`):* tapped `target=_blank` link and tapped `window.open` each opened 1 page; no-tap pop-up 0 requests; one tap asking for 3 windows opened 1; self-closing window returned to its opener. ayushpatil.com's links open (they were all blocked before).

- **Links to other apps** ✅
  - *What:* phone, email, SMS, map and "open in app" links: after a tap, Corn asks ("Call this number?", "Open in <app>?"): Open, Open web version (when the link has one), Cancel. Never without a tap; `intent://` links are made safe like Chrome and DuckDuckGo do.
  - *Evidence:* tel/mailto/sms/geo opened Phone, Gmail, Messages and Maps after Open; a no-tap `tel:` did nothing; an app that isn't installed fell back to the web version.

- **Long-press menus** ✅: every link gets the same menu (Open, Open in new tab, Open in new tab group, Save link to Vault, Copy link, Share link). A real picture (a web image at least 48 px) adds Save image, Open image in new tab and Share image link; a tiny or embedded icon inside a link (search results) gets the plain link menu. Titles come from the link's labels, then its heading, so YouTube shows the video title instead of its duration and Google shows the result's heading. Verified on Google and by `scripts/qa-run.sh` (`search-result-link-menu`, `image-long-press-menu`, `link-title-not-duration`).

- **Element hiding** 🔨
  - *What:* leftover empty ad boxes are hidden using EasyList's hiding rules.
  - *Benefit:* cleaner pages with no blank ad slots.
  - *Evidence:* built; not separately measured.

- **Cookie-banner closing** 🔨
  - *What:* DuckDuckGo's open-source autoconsent (v17.2.0, unmodified) recognises "We use cookies" boxes and clicks **Reject** for you. Settings → Privacy, **off by default**.
  - *Benefit:* no consent boxes covering pages, and no accidental "Accept all".
  - *Evidence:* the same library DuckDuckGo ships in its browsers. Not yet seen closing a banner in Corn. Known problem (why it's off by default): on Reddit, with it on, the login box closed within ~7 s and "Continue with Google" was missing; with it off, the login box stayed open and the Google button showed (one run each, on the emulator).

- **Link cleaning** ✅
  - *What:* removes tracking tags such as `utm_source`, `fbclid`, `gclid`, `msclkid` (about 30 known names) from links before opening them, keeping the real parameters.
  - *Benefit:* the site can't see which ad, post or email you came from.
  - *Evidence:* a link with `?id=42` plus 4 tracking tags reached the server as **`/?id=42`**. 7 unit tests. Brave, Firefox (Strict mode) and Safari (iOS 17+) do the same.

- **HTTPS upgrade** 🧪
  - *What:* `http://` addresses are opened as `https://`. If a site has no secure version, Corn falls back to http for that site for the rest of the session. Home/local addresses are left alone.
  - *Benefit:* your connection to the site is encrypted whenever the site supports it, so others on the network (public Wi-Fi) can't read or change the page.
  - *Evidence:* unit tests for upgrading and for skipping local addresses. Not yet seen on a device.

- **Third-party cookies blocked** ✅ (Android setting)
  - *What:* WebView's `setAcceptThirdPartyCookies(false)` for every tab.
  - *Benefit:* embedded trackers can't set their own cookies on sites you visit.
  - *Evidence:* set in code for every tab; this is a standard Android WebView switch.

- **Insecure content blocked on secure pages** ✅ (Android setting)
  - *What:* `MIXED_CONTENT_NEVER_ALLOW`.
  - *Benefit:* a secure page can't load insecure parts that others could tamper with.

- **Filter lists stay fresh** ✅
  - *What:* lists are downloaded again every 4 days on Wi-Fi, checked (at least 10,000 lines), built in the background and swapped in. If anything fails, the last good lists stay.
  - *Benefit:* new ad and tracker domains keep getting blocked; volunteers update these lists daily.
  - *Evidence:* on a fresh install, fresh lists were swapped in **8 seconds** after launch (log).

- **Offline starter list** ✅
  - *What:* that day's lists are compiled into the app at build time.
  - *Benefit:* blocking works from the first second, even with no internet.
  - *Evidence:* log on a fresh install: "using the built-in starter ads list" before any download.

- **Chrome-style browser identity** 🔨
  - *What:* sends Chrome's reduced user agent instead of WebView's, the same approach DuckDuckGo's Android browser uses.
  - *Benefit:* fewer "browser not supported" blocks (including Google sign-in), and less detail about your phone model.
  - *Evidence:* built; Google sign-in not yet tested.

## Flush and sessions

- **Flush Button** ✅
  - *What:* one tap closes every tab and group and deletes history, cookies and IndexedDB (except Keep List sites'), all other site storage, cache, form data and the saved session, then Corn restarts itself in about 0.3 s so nothing stays in memory. The Vault, settings and Keep List stay. Drain animation, vibration, a one-liner, optional sound, optional "Ask before flushing". The button's glyph is a water swirl going down a drain (seen in the toolbar on the emulator).
  - *Confirmation* (2026-11-13): "Ask before flushing" is on by default. The "Flush everything?" sheet has a "Don't ask again" box; it counts only when you tap Flush (Cancel never changes the setting), after which Flush is one tap and the setting shows off in Settings. Verified on the emulator: sheet shown; tick + Cancel asked again; tick + Flush, then no sheet.
  - *Benefit:* a clean slate instantly, with nothing left behind.
  - *Evidence:* on the emulator, two test sites each set a cookie, local storage and IndexedDB. After Flush: the Keep List site still had its cookie; the other site's cookie was gone; local storage and IndexedDB were gone for both; history went from 13 visits to 0. Log: cookies deleted from WebView's cookie database (no fallback needed), process restarted.

- **Kept Session (default)** 🔨
  - *What:* your tabs and groups are saved when you leave Corn and restored next time, until you flush.
  - *Evidence:* built; restore after closing the app not yet checked.

- **Auto-Flush** ✅
  - *What:* optional: flush when you leave Corn, 5 or 30 minutes after leaving, or after 10/30/60 minutes of inactivity. A playing video counts as activity.
  - *Evidence* (emulator, 2026-11-15): Settings → "Flush when I leave Corn", 2 tabs open (Wikipedia, OpenStreetMap), Home: Corn's process ended within seconds; reopening showed 1 new tab and History said "Nothing here". Done twice. The Vault (10 links, 3 passwords) and Favourites stayed. The 5/30-minute and inactivity timers weren't timed (same code path, longer waits).

- **Keep List** ✅
  - *What:* sites that stay logged in after a Flush. Their cookies are left untouched in WebView's cookie database (DuckDuckGo's method), so expiry and security flags stay as the site set them, and their IndexedDB (site databases) is kept. Add or remove the site you're on with one tap: shield → **Stay logged in after Flush**; or in Settings → Keep List. Details: [11-keep-list](../02-technical/11-keep-list.md).
  - *Evidence:* after Flush, a Keep List test site still had its cookie and its IndexedDB (readable after the restart); a non-Keep List site had neither. The shield switch added the site to the stored list and removed it on a second tap. Known limit: their local storage is deleted (Android can't delete one site's local storage), so a site that keeps its login only there may log you out.

- **History** ✅
  - *What:* pages you visit, on this phone only, cleared by every Flush. Menu → History: search, grouped by day, tap to open, × to delete one visit, long-press to delete a whole site from history, trash icon to clear all. "Keep history" switch in Settings (on by default); when off, nothing is written. A "Delete browsing data" link at the top of History covers cookies, cache and tabs. Every history deletion says it's history only ("Cookies stay").
  - *Evidence:* visits recorded with page titles (e.g. "corn test search at DuckDuckGo"). One search = one entry (pages that change their own address while loading are merged within 5 s; before the fix one DuckDuckGo search made 6 entries). Flush emptied it. Deletion leaves no trace in the database files: SQLite `secure_delete` plus emptying the write-ahead log (a unit test searches the files for the deleted page; without the fix the title was still readable in the `-wal` file). Size: about 160 bytes per visit (1,000 visits ≈ 160 KB, measured). The screen itself hasn't been reviewed by the founder yet.

- **Delete browsing data** 🔨
  - *What:* Settings → History and data: tick History, Cookies and site data (Keep List cookies stay), Cached files, Open tabs; everything in each ticked category goes. No time ranges, because the cache and site storage can only be deleted all at once.
  - *Evidence:* uses the same deletion as Flush (verified above); this screen not yet tested on a device.

## Tabs

- **Tab Groups with the Tab Group Strip** ✅
  - *What:* open a link in a new tab group (or a new tab in the current group); the strip shows each tab's real favicon for one-tap switching; `^` opens the group with previews, rename, colour, "Save group to Vault".
  - *Evidence (emulator, 2026-11-14, screenshots in the video project's `02-rabbit-hole` captures):* long-press → "Open in new tab group" kept the page and showed the strip; on a grouped page the menu reads "Open in new tab in group"; 5 tabs, 5 icons. Strip switch: a tab kept in memory showed at once (drawn at 0.5 s); one never loaded was blank at ~1 s and loaded by 3 s. `^` → sheet with previews; the name field renamed it to "Biology"; tapping the dot changed the colour. "Save group to Vault" → toast "Saved 5 links to "Biology"", a Biology Collection with 5 links.

- **Main buttons stay visible** ✅: on the Tabs screen, a slim "Done with all of these?" bar with the Flush button (bottom right, as in the toolbar) is pinned at the bottom; the group sheet, Save to Vault and the split-screen picker keep their buttons pinned while their content scrolls. Verified with 13 tabs: the Flush bar, "Save group to Vault"/"New tab in group" and the picker's "New tab" stayed in place while the lists scrolled. Not pinned on purpose: Settings, History, Passwords, Vault (actions already in fixed headers) and short sheets.

- **Tab previews** ✅
  - *What:* screenshots of tabs in the Tabs screen and group view, kept in memory only (~0.25 MB each), never on disk. Taken when you leave a tab, open the Tabs screen or a tab is unloaded, but not while a page is still loading (a half-drawn page captured as a blank white card). A tab with no picture yet (opened in the background, or restored after Corn restarts) shows a site card instead: its icon or coloured letter, name and title; a new tab shows Corny. Closing a tab or a Flush drops its picture right away (`TabEntry.forget`).
  - *Evidence:* seen in the Tabs screen; a background-opened tab showed the iana.org site card (2026-11-13).

- **Toasts sit next to what you tapped** ✅: just above the bottom bar (measured, so the Tab Group strip and a bottom address bar count), above an open sheet, or 16 dp above the bottom edge on screens without a bar. Seen in all three cases on the emulator.

- **Background tabs** 🔨
  - *What:* Settings → Advanced → Background tabs. **Automatic by phone memory** (default: 1 recent tab kept in memory on 4 GB, 2 on 6 GB, 3 on 8 GB, 5 on 12 GB+, all unloaded when Android warns memory is low), **Keep recent tabs** (0/1/2/3/5) or **Keep all** (asks first: battery, heat, Android may close Corn, one crash reloads every tab). Kept tabs reopen instantly; their videos stay paused and can't restart. Unloaded tabs run nothing and reload with their scroll position.
  - *Benefit:* lower memory and battery use. 10 tabs: **~644 MB** with 2 kept vs **~1.05 GB** all loaded (measured earlier).
  - *Evidence:* tab counts checked through WebView's DevTools list: with 4 tabs open on the 4 GB emulator, 2 were in memory (the open tab + 1 recent), as designed. The tab-count picker is always visible (dimmed until "Keep recent tabs" is chosen; picking a count chooses it) and its menu is readable (it was light-on-light before). Scroll restore and video hold not yet tested on a device.

- **Menu: New tab group / New tab in this group** ✅: outside a group, "New tab group" puts the current tab in a new group with a new tab beside it; inside a group, the menu shows "New tab in this group". Verified on the emulator (group strip went from the page alone to page + new tab, then 3 tabs).

- **Tabs opened in the background load at once** ✅: "Open in new tab" and "…in new tab group" start loading straight away (like Chrome), taking a memory slot as the most recent tab. Verified: the server got the page in the same second it was opened in the background, before any tap; opening it caused no new request and showed the time it loaded in the background.

- **Saved picture while an unloaded tab reloads** ✅: no blank screen. Verified with a test site that takes 4 s to answer: 0.8 s after opening the unloaded tab, the screen showed its saved picture ("served 18:34:12"); the live page ("served 18:35:10") replaced it when it arrived.

- **Pages pause when Corn is in the background** ✅: `pauseTimers()` (Android's global pause) while Corn is off screen, `resumeTimers()` on return. Measured with a page that pings every second: 20 pings in 20 s on screen, 0 in 20 s in the background, 9 in 10 s after returning.

- **Back to the home page** ✅
  - *What:* on a tab's first page opened from Corn's home page, Back shows a curved ↩ and returns to the home page; Forward reopens the page.
  - *Evidence:* seen on the emulator: ↩ shown on the first page, tapping it returned to the home page, Forward reopened the page.

- **Page crash recovery** 🔨
  - *What:* if a page's process dies, the tab shows "This page stopped · Reload" instead of the app breaking.
  - *Evidence:* built after a real crash on a 2 GB emulator; not triggered since.

## Vault

- **Vault with Collections and tags** ✅
  - *What:* save the current page from the address bar (or a link from its long-press menu), optionally into a Collection, with optional tags. **All** shows every saved link; each link is stored once. Browse Collections, search titles, addresses and tags. Tiles in a row share one height.
  - *Upgrade:* links that were in the old "Unsorted" Collection moved to no Collection and show in All (verified: the emulator's database upgraded to version 2 and "Unsorted" was removed; unit-tested with tags kept).
  - *Evidence:* save flow fixed earlier (a typed new Collection is used when you tap Save). Seen on the emulator 2026-11-14: the address-bar Vault icon opens "Save to Vault" (title, Collection chips, tags, Save); a saved group appeared as its own Collection. Letter icons use the site's main name (en.wikipedia.org → W, m.youtube.com → Y; `ui/SiteLetter.kt`), fixed 2026-11-14.

- **Open or copy a saved link** ✅
  - *What:* tap a Vault link to open it in a new tab, outside any group. Long-press for **Open in new tab**, **Open in new tab group** (groups the tab you were on with the link; reads **Open in new tab in group** when that tab is already in one) and **Copy link**.
  - *Evidence:* emulator 2026-12-31: "Open in new tab group" showed the strip with 2 tabs, "Open in new tab in group" made it 3, "Open in new tab" opened outside the group, and "Copy link" said "Link copied".

- **Delete a saved link** ✅
  - *What:* long-press a link in a Collection → the same sheet also has **Add to favourites** (or Remove from favourites) and **Delete** (removed permanently).
  - *Evidence:* emulator 2026-11-13: a test link saved, starred and deleted from that sheet.

- **Vault PIN** ✅
  - *What:* a 4-digit PIN guards the Vault, on by default. It's stored only as a salted, slowly-hashed value (PBKDF2, 120,000 rounds), never the PIN itself.
  - *Evidence:* "Create a PIN" screen seen.

## Discretion

- **Black screen in recent apps** ✅: Android 13+ `setRecentsScreenshotEnabled(false)`, on by default.
  - *Evidence* (emulator, Android 16, 2026-11-15): with a page open in Corn, switching to another app and opening recent apps showed Corn's card blank (plain dark grey), next to other apps' normal previews. Known limit: opening recent apps straight from Corn shows Corn's live window (the launcher's "live tile") until you move away; the saved preview is blank.
- **App Lock** ✅: optional PIN to open Corn (same PIN as the Vault).
  - *Evidence* (emulator, 2026-11-15): turned on in Settings → Privacy; after Home and reopening, and again after a force-stop, Corn showed "Corn is locked · Enter your PIN"; the PIN opened it where it was (the Kept Session tab came back after the force-stop).
- **No notifications while closed** ✅: Corn has no notification code at all.
- **No backups** ✅: `allowBackup="false"` plus rules excluding all data from cloud backup and device transfer.
- **No logs of browsing** ✅: audited. Corn's 5 log messages contain no URLs; page console messages are kept out of Android's log; there's no record of what was blocked where.
- **WebView usage metrics opted out** ✅: `MetricsOptOut` in the manifest.
- **Safe Browsing switch** 🔨: Settings → Privacy, on by default.
- **Onboarding privacy choices** ✅: onboarding shows Safe Browsing (On) and Safe Search (Off) with a switch each, then **Start browsing** (no age gate since Round 24). Verified on a fresh install: tapping Safe Search turned the label to "On" and saved `safe_search = true`. Google Safe Browsing warns before malware and phishing pages; Google receives hashed address fragments, not full URLs. Applies to open tabs immediately.

## Search and navigation

- **Safe Search switch** 🧪: Settings → Search, off by default. Off adds each engine's "safe search off" parameter (`kp=-2`, `safe=off`, `safesearch=off`, `adlt=off`); on adds the strict one (`kp=1`, `safe=active`, `safesearch=strict`, `adlt=strict`). Startpage has no URL parameter, so its own setting applies. 3 unit tests (13 address checks).
- **Five search engines with a one-tap switcher** ✅: DuckDuckGo (default), Google, Brave Search, Startpage, Bing, each with its favicon (bundled, never fetched). Seen in the address bar and the engine sheet. The pick is remembered: the switcher and Settings → Search are one setting, kept by a Flush. Verified on the emulator 2026-12-31: Google picked in the address bar was still Google after a Flush and after an app restart (before the fix it went back to DuckDuckGo).
- **Full address in the address bar** ✅: always shows the page's full URL (e.g. `https://duckduckgo.com/?q=corn+browser`), like Brave.
- **Address bar top or bottom** ✅: a Settings choice (Settings → Appearance → Address bar: Top / Bottom).
  - *Evidence* (emulator, 2026-11-15): Bottom showed the toast "Address bar moved to the bottom" and put the bar just above the toolbar on a Wikipedia page and on the new tab; Top put it back.
- **Light and dark mode** ✅: Settings → Appearance: Dark (default), Light, or Phone (follows the phone's dark mode). Sites see the user's preference (`prefers-color-scheme`), so sites with a dark mode follow it; pages are otherwise shown as the site designed them, on the web's white default background, and a site's own light/dark switch works. **Darken all websites** (off by default) makes WebView also darken light-only pages in dark mode (`setAlgorithmicDarkeningAllowed`). Verified 2026-11-05: a site's own switch to light shows white on screen (was black); a beige light-only page shows its beige (was near-black). Switching rebuilds open pages so they change immediately.
- **Typed addresses fall back to http** ✅: typing `example.com` starts from `http://` and Corn's HTTPS upgrade tries https first. Verified: `httpforever.com` (https fails with a handshake error, checked from the Mac) opened at `http://httpforever.com/`; before, it showed a connection error. Unit-tested.
- **Corn's error page** ✅: a site that can't load shows "Can't open this page" with a plain-language reason and Try again, instead of WebView's grey page. Verified with an address that can't exist (`.invalid`): "Corn couldn't find this site. Check the address, or your connection."
- **Pull to refresh** ✅: pulling down while the page is at the top reloads it (Android's SwipeRefreshLayout, corn-yellow spinner). Each tab's page has its own pull container: SwipeRefreshLayout only ever measures the first child it saw, so swapping another tab's page into a shared one left it 0×0 and blank (bug from the first version, fixed; verified: switching between group tabs shows each page at full size, and pull still reloads after switching). Verified: the test server saw the page requested again after a pull (4 → 5); an upward scroll did not reload it. Like Chrome (since v41, 2015), Safari (iOS 15) and Firefox for Android (opt-in). Known limit: on pages that scroll inside their own box rather than the whole page, a pull at the top of the page can reload even if the inner box isn't at its top.
- **File uploads** ✅: a site's "Choose file" opens Android's file picker (several files when the site allows it). Verified: a test page received `corn-upload-test.txt (16 B)`, the exact file picked.
- **Downloads** ✅: tapping a download asks first ("Download this file? name · size · from site"), then Android's download manager saves it to the phone's Downloads folder (so it finishes even if Corn closes; a notification shows only while downloading). "Downloaded … · Open" when done. Files stay after a Flush. Verified: `corn-test.zip` saved at 20,000 bytes, identical to the original. Links that aren't http/https (e.g. `blob:`) say "Corn can't download this kind of file yet".
- **Camera, microphone and location for sites** ✅: a site asking shows "example.com wants to use your camera" with Allow / Block; Android's own permission is asked only after Allow. Answers last for the session (a Flush or restart forgets them) and show in the shield sheet, where a tap resets them. Browsers only allow these on https pages (seen: an http test page was refused by Chromium itself). Verified on https://example.com: location returned the emulator's GPS position (37.422, −122.084); the camera gave 1 live video track; Block on the microphone returned `NotAllowedError` without asking Android. One early location attempt failed with no Android dialog and didn't happen again in 3 later runs; cause unknown.
- **Address bar and suggestions** ✅: tapping the bar gives an empty box (like Brave) with the **current page** right under it: title, address, Share (Android's three dots), Copy and Edit (puts the address in the box). While typing, up to 6 matches from History and the Vault (Vault links only while the Vault is unlocked or the lock is off), each with the site's coloured letter ("Vault ·" marks Vault links) and a ↖ that puts the address in the box to refine it; computed on the phone, nothing is sent anywhere. Also under the new-tab page's search box. Verified: typing "feat" showed "Features test · 10.0.2.2" and opened it; on Wikipedia the bar emptied with the current-page row, Edit filled the box, typing "wi" listed Wikipedia and DuckDuckGo with their letters and ↖ (2026-11-13). Real site icons and collapsing duplicate rows are open on the checklist.
- **Find in page** ✅: Menu → Find in page; the address bar becomes a find bar with a match count and previous/next. Verified: "kernel" found 5 matches; Next moved to 2/5 with the current match highlighted.
- **Text size** ✅: Settings → Appearance → Text size: S 85%, M 100%, L 115%, XL 130%, for every page, applied immediately. Verified: a heading went from 38.5 px to 49.9 px tall at XL (×1.30).
- **Opens links from other apps** ✅: tested with links sent to Corn.
- **`http://` sites load** ✅: the Android default would block them; the count-test page loaded over http.
- **Fullscreen video** 🔨: built in the spike; not re-checked in the new UI.

## Passwords and split screen

- **Password store** ✅: after you log in, "Save password for example.com?" (Save / Not now / Never for this site; "Update password?" for a changed one). Next time a "Fill as you@…" chip appears; Corn fills only when you tap, only on https (local test addresses allowed in debug builds) and only on the exact site. If the Vault is locked, filling asks your PIN first (Settings → "Ask for PIN before filling" can turn that off). Vault → Passwords: search, grouped by site, reveal/copy/edit with the PIN, copies cleared from the clipboard after 45 s or when you leave Corn (verified by pasting), screenshots blocked. Encrypted AES-256-GCM with a key protected by the Android Keystore; survives every Flush; never synced or sent.
  - *Evidence (emulator):* a real login on a test page brought the save offer; a fill after the PIN put the exact saved password in the field; a second fill in the same session didn't ask the PIN; after a Flush the login was still offered. A bug found in testing and fixed: after tapping a site's "Show password" button the password field becomes a text field and no save offer appeared; the script now remembers password fields. 6 crypto + 6 matching JVM tests, 3 Rust tests (incl. no trace left after update/delete and the v2→v3 upgrade).
  - **Add by hand** ✅: Passwords → Add: site (e.g. `example.com`, saved as https), username or email, password with Show/Hide. Same encryption as automatic saves; the same site + username updates instead of duplicating. Verified: the login appeared in the list, and neither the username nor the password appears anywhere in `corn.db` or `corn.db-wal` (searched the raw files). Screenshots of the Passwords screens come out black (the screenshot block works).
  - **Export passwords** ✅: Passwords → Export passwords → PIN (every time) → "Your passwords will be saved as plain text" warning, Export disabled until "I understand the file isn't encrypted" is ticked → Android's "Save to…" (`corn-passwords-UNENCRYPTED-YYYY-MM-DD.csv`, Chrome's `name,url,username,password,note`) → "Saved. Import it, then delete this file." Disabled with no passwords.
  - *Not yet:* two-step logins (username and password on separate pages: only the password is saved), import.
- **Export links** ✅: Vault → ⋮ → Export links → Bookmarks file (HTML, recommended: every browser imports it; everything in a "Corn Vault" folder, a folder per Collection, tags and dates kept) or Spreadsheet (CSV: `title,url,collection,tags,saved_at`) → Android's "Save to…" (`corn-links-YYYY-MM-DD.html|csv`). See [13-vault-export](../02-technical/13-vault-export.md).
  - *Evidence (emulator):* a real version-3 database upgraded to 4 on install (both logins' `password_changed_at` = `created_at`). Exported 5 links into Downloads: the HTML parsed with Python's `html.parser` into Corn Vault → "2" (2 links), "Recipes" (`Quiet pasta, "fast" & <easy> 🌽`, tags pasta,quick) and 2 loose links; the CSV read back with 5 columns per row, the comma/quote title quoted, `=SUM…` and the `@at` tag prefixed with `'`. Passwords: 3 logins exported with `"me, myself"` and `"=p""w,d-1"` exactly as saved (no `'`); the PIN was asked even with the Vault open and right after another PIN on that screen; a wrong PIN and Back stopped it; "Export passwords" did nothing until the box was ticked; the box starts unticked each time; cancelling "Save to…" wrote nothing. Corn logged nothing about the export.
- **Split screen** ✅: Menu → Split screen → the same tab cards as the group sheet (previews, two per row; grouped tabs included) or New tab. The address bar works in split screen and loads into the focused pane. Verified: typing an address loaded it in the bottom pane only; with the address bar set to Bottom, suggestions appeared above it and the address loaded in the focused pane; a New tab's own search box inside the bottom pane loaded there; tapping a tab that's already in the other pane (Tabs screen) just moves the focus to that pane (no fullscreen). **The two tabs are a pair** (founder, 2026-11-13): opening a new tab (menu, Tabs screen, the group strip's +) or switching to any other tab shows it **full screen**, and the split is remembered; switching back to either of the pair's tabs brings the split back as it was (same panes, divider, focus on that tab). Verified on the emulator 2026-11-13: split GitHub + DuckDuckGo; strip + → new tab full screen; strip DuckDuckGo → split back; strip Wikipedia → full screen; DuckDuckGo → split back; Menu → New tab → full screen; Tabs screen → GitHub → split back, GitHub focused. Two tabs at once, top/bottom (side by side in landscape), a draggable divider (25–75%; drag to an edge to close a pane), the toolbar and address bar act on the pane you last touched (outlined), × on a pane closes the pane, not the tab.
  - *Evidence (emulator):* both pages full size (1080×930 each); tapping a pane moved the address bar to it and links still opened in that pane; dragging resized (548/1313 px, stopped at about 74/26%); landscape showed them side by side with content intact; "Try again" on an error page reloaded only that pane; × closed the pane and kept both tabs. The divider was widened from 14 to 24 dp after a drag 40 px off-centre missed it. 10 JVM tests.

## Brand

- **Corny logo** ✅: the app icon (adaptive, works with every launcher shape) and the logo on the new-tab page and onboarding are Corny, the winking "shh" cob. Seen on the emulator's home screen and new-tab page.

## Home page

- **Layout** ✅ (2026-11-13): no big logo or wordmark. The tagline ("Browse." / "Save what matters." / "Flush the rest.", one sentence per line) or, after a Flush, its one-liner, in corn yellow, sits right above the search box with Corny (56 dp) above it, where the wordmark used to be; the search box is about a third of the way down. Below it the Favourites row (Vault tile first), then Stats.

- **Favourites** ✅ (2026-11-13, layout A+)
  - *What:* a row under the search box: the Vault tile fixed at the start, a thin divider, then your favourites scrolling sideways, and a dashed **+ Favourite** tile last. Each tile shows the site's icon (or its coloured letter) and the name. The Vault and 4 favourites fit on a 360 dp phone; with 5 or more the edge tile is cut in half and fades, and **View all** (under the row, right) opens a bottom drawer: "Favourites (N)" with **+ Add**, every favourite 4 across. Tap a tile to open it in the current tab; long-press for **Move left**, **Move right**, **Remove from favourites**. With no favourites: just the Vault tile and + Favourite, centred.
  - *Adding:* a Vault link's long-press sheet → Add to favourites (copies its address and title), or + Favourite / + Add → address ("example.com" is fine; cleaned and upgraded to https like the address bar) and an optional name (default: the site).
  - *Own list:* favourites aren't Vault links: removing one doesn't touch the Vault and deleting a Vault link doesn't remove the favourite. They survive every Flush and show **without the PIN** (said when adding).
  - *Icons:* one per site (64×64 PNG), taken from the icon WebView gives for a page Corn shows: when a favourite is added while a tab on that site has its icon, or the next time its site is visited (refreshed after 30 days). Nothing is downloaded for this; deleted with the site's last favourite. A see-through icon too close to the tile's colour (GitHub's white mark in light mode) gets a small plate behind it.
  - *Evidence (emulator, 2026-11-13):* the founder's version-4 database upgraded to 5 with all 5 Vault links, 2 Collections, 3 logins and tags kept. Typed wikipedia.org showed a W letter, then its icon after one visit; a Vault link added from an open Mozilla tab showed its icon at once; removing the last mozilla favourite deleted its icon, and re-adding it showed the letter until a visit. 4 favourites: none cut off; 5: the 5th cut and View all shown; the drawer's + Add returned to the drawer with the new tile; Move left/right reordered (Move right disabled at the end); Remove returned to the drawer. Seen in dark and light, with the Vault locked. Unit tests: Rust (add, duplicate, remove, order, move, ends, icons per site and their clean-up, the 4 → 5 upgrade) and Kotlin (row tile width, address input).

  - *What:* two all-time totals: **trackers & ads blocked** and **pop-ups & redirects stopped**. Plain counts with no sites or URLs, kept across Flushes.
  - *Evidence:* the test page produced exactly **5** and **1**, in both debug and release builds.

## Size

| | Measured |
|---|---|
| Release APK (shrunk, phones only, includes starter lists + cookie-banner script) | **8.7 MB** |
| App data after first run | ~11 MB (block lists 5.9 MB + WebView data); grows with browsing, cleared by Flush |
| App process memory, 1 tab | 139 MB (page content runs in WebView's own process) |
