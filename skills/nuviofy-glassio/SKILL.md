# Nuviofy / Glassio Navigation and Customization

Shareable skill for an agent operating a Fire TV (or similar Android TV) running
Glassio as launcher and Nuviofy as media player, via ADB remote control.
Written from verified live sessions, Dec 2026. App versions at verification:
Nuviofy 2.1.8 to 2.1.9, Glassio 6.3.1, Fire OS Android 11, armeabi-v7a.
Placeholders like `<TV_IP>`, `<ACCOUNT_EMAIL>`, `<ADDON_URL>` are yours to fill.
Never put real passwords, tokens, personal addon URLs, or device IPs in this file
or in chat logs.

## Core method: blind remote sequences

- Menus and entries are stable. They only change when the app updates and adds
  entries, or when you modify lists, rows, or addons yourself.
- Learn each menu once, record the key sequence, then run it blind:
  memorized D-pad / Enter / Back sequences, unattended, no screenshot per step.
- Screenshot only three times: start state, final verify, failure diagnosis.
  Screenshot capture plus processing is the bottleneck, remote keys are fast.
- Relearn a menu only after a version change (your updater should log versions)
  or after a blind sequence fails its verify screenshot.
- Exception: destructive or ambiguous focus (Sign Out, Delete, Remove list).
  Screenshot before Enter there, every time. Focus in settings hubs can mislead.
- Trust the user screen over telemetry. If the user says the screen is pink,
  frozen, or empty, that beats a healthy looking log line.
- Remote first, always. Never ask the user to unplug, replug, install by hand,
  or hunt settings while ADB, push, and screenshot routes exist.
- If the user is actively browsing, stop sending keys. Your D-pad moves their
  focus. Wait for idle or an explicit go ahead.

## Connection setup (generic)

- Enable ADB debugging on the TV: Settings, My Fire TV, About, tap device name
  7 times, Developer Options, ADB Debugging ON, Install unknown apps ON for
  your installer app.
- Reach the TV over LAN or a mesh VPN (for example Tailscale always-on VPN on
  the TV, so the route survives reboots). ADB port is 5555.
- Use real `adb` plus a driver that sends keyevents and snapshots. A local TCP
  forwarder to `<TV_IP>:5555` works when direct routing does not.
- Reuse one ADB keypair. A new key triggers an on-TV authorization prompt that
  may never appear. Keep the private key chmod 600, never print it.
- File push: native filesync can stall on large files through proxies.
  Chunked base64 push plus decode on device is a proven fallback.
  Verify md5 after every push.
- Screenshot: `adb exec-out screencap -p` works, timing varies with TV load.
  Canvas drawn launchers (Glassio) expose no readable text nodes, so
  accessibility snapshots are empty there. Screenshot is the read route.

## Hard safety rules

- Never `pm clear` anything without a verified restorable backup plus explicit
  user yes. Cache clear labels lie: a cache clear wiped app data, settings,
  button mappings, and logins in a verified incident. After any storage work,
  check every affected app login state before reporting.
- Animation scale must stay 1x. 0, 0.25, and 0.5 break Settings and side menus
  on Fire OS (verified). If a debloat script zeroes animations, restore 1x in
  the same task, every run.
- Storage guard: Fire OS installer fails with insufficient storage far above
  APK size. Aim for about 1 GB / 1024 MB free before installs, delete staging
  files after, verify versionName after install.
- Backups before every change, all platforms. Export or archive the addon list
  for each player (Nuvio, Stremio, ArcTV or equivalents) before editing any of
  them. Verify the backup file exists, size sane, contents readable, names,
  counts, and order reported. A started backup is not a backup.
- Addon order is mandatory, not cosmetic. Installs append at the end, so a
  late install drops to the bottom. Plan order first, install in order, or use
  an API sortOrder field where the backend supports it. Verify fresh pull:
  count plus exact order, every time.
- Full replace APIs: pull complete, push complete, verify fresh. Never push a
  partial list. Keep stored URL forms exactly as the server returns them.
- Secrets separation: addon URLs often embed API keys. Treat every personal
  manifest URL as a credential. Never print, commit, or log one. Sanitize
  changelogs to length plus hash fingerprint only.

## Glassio launcher

Package `com.glasslauncher.tv`. Fire OS blocks the default home chooser, so
Glassio cannot become the true default home. The working pattern:

- Accessibility service ON (needed for button detection, for example Menu).
- "Home button opens Glassio" toggle OFF. With it ON, physical Home froze the
  screen in verified testing. Accessibility stays on for Menu mapping.
- Map Menu button to Glassio home: Glassio settings, System, Remote buttons,
  Add a button, press Menu (keyevent 82), choose "Glassio home screen from
  any app". Result reads "Menu Opens Glassio".
- Menu is mappable. Prime, Netflix, Disney+, Peacock, Home, Alexa, and power
  are hardwired by Fire OS before Glassio sees them. Live TV button
  mappability is unproven, test in Add a button before promising.
- Button mappings are NOT in the Glassio backup file. A restore brings layout
  back, mappings must be re-added. Backup restore also needs storage
  permission granted, and the backup file at the exact path Glassio scans.
  If restore says no backup found, create a fresh backup, then overwrite that
  new file with the old backup contents, verify md5 match, then restore.
- "Open Glassio when TV starts" ON helps cold boot only. Deep sleep wake is
  not a boot, the boot receiver does not fire on wake.

### Home watcher concept (household proof Home)

Physical Home lands on the Amazon launcher, which can show black or freeze.
Fix with a tokenless code poller on a companion host, not agent polling:

- Poll foreground activity fast (about 0.2 to 1 s). If the Amazon launcher
  (`com.amazon.tv.launcher`) is foreground, launch Glassio. Sleep a few
  seconds after redirect to avoid loops.
- Poll wakefulness too. Asleep or Dozing to Awake arms a short retry window:
  launch Glassio if Amazon launcher is foreground or no activity resumed
  (pink or black wake screen). Hold if a real app resumed, never interrupt
  playback.
- Cold start gap: if the Glassio process has not run, its accessibility
  service is not bound and Menu mapping is dead. On wake, Amazon foreground,
  or no foreground, launch Glassio MainActivity explicitly, verify pid plus
  accessibility bound via dumpsys, bounded retries, log each attempt.
  Periodic pid check while awake, same hold rules.
- Keep stay-on-while-plugged-in OFF unless the user asks. It prevents deep
  sleep and wastes electricity. The watcher wake redirect is the green fix.
- Enroll the watcher in a service watchdog so a host restart reinstalls and
  restarts it. A stopped unit is restarted, not treated as retired, unless the
  user explicitly retires it.
- Verify with a physical Home press by the user. Synthetic keyevents bypass
  layers the physical button uses, a synthetic pass is not proof.

## Nuviofy player

Package `casa.nuviofy.tv`. Account addons, history, and collections are
server side, local prefs (subtitle choices, Live TV lists) can be lost in a
data wipe and may need redoing.

### Home rows vs collections sidebar

- Home rows are catalogs. Collections are folders pinned in the sidebar.
  Folder sources only open when you enter the folder, they do not render as
  home rows. That is why collection content looks hidden behind the sidebar.
- A catalog heavy addon (100+ catalogs) would flood home if every catalog
  rendered. Collections exist to group them. Promote only selected sources
  as home rows, for example Latest Shows and Latest Movies for the few
  languages or services the user actually watches, placed below the
  collection entry.
- Saved home layouts go stale: they reference removed addons, miss new ones,
  and new rows append at the bottom. Audit layout against installed addons
  before blaming an addon for missing or misplaced rows.
- Collection folder order: pair shows before movies, Latest pair first, then
  Popular, Top Rated, and so on. Verify by pulling collections back and
  diffing, keep an Undo snapshot.
- Trim collections to real interests. Example pattern: keep the languages the
  user watches, add adjacent ones they ask for, drop low use folders, put
  heritage language last if they say so. Fewer folders, faster D-pad travel.
- Live TV addon catalogs (type tv) do render as home rows, usually at the
  bottom when the addon is installed last. Check the manifest before
  installing: catalogs list tells you exactly which rows will appear.
  Movie and series catalogs mean movie and series home rows. If the user
  wants Live TV only, require zero movie and series catalogs in the manifest,
  stop before installing if the config cannot disable them.
- Row limit gate, verified 2026-12-29: Settings, Home, Rows, Row limit
  default 7, range 3 to 40 or Unlimited. Home builds only that many rows,
  each row is one network request. Addons installed after the cap, and
  their catalogs, do not render home rows at all. Raising the limit alone
  floods home with the next catalogs in order, it does not promote chosen
  rows. Promote intentionally: set home layout items to the exact catalogs
  wanted, in order, then raise Row limit only to the intentional row count.
  TV local rows override the server home layout: Settings, Home, Rows,
  Reorder and enable rows shows On Home plus queued count, only for this TV
  and profile. Verified 2026-12-29: On Home 11, Row limit 7, 25 queued.
  Raising limit to 15 pulled 8 queued AIOMetadata rows, to 40 pulled all
  35 turned on rows, neither promoted Latest World catalogs. Not on Home
  Add to Home for Latest Chinese TV did not register at limit 7, 15, or 40
  by OK, Right then OK, tap, or long press, counts unchanged, while Remove
  on an On Home row worked. Restore the original Row limit if Add fails,
  do not leave queued rows flooding Home. Screen off test same day: Roku
  display off, Fire TV still Awake, Display Power ON, ADB and screenshot
  worked, Nuviofy foreground.
- Collections redo method: pull collections fresh, archive backup, edit
  folders in the pulled JSON, push complete collections, pull back and diff
  folder titles, source catalog IDs, and order. Full replace API, never
  push a partial collection list. Keep Streaming or other collections
  byte identical unless the user asked to change them.
- Verify catalog existence in the installed manifest before adding a folder.
  Verified 2026-12-29: Xperience world catalogs exist only for zh, ko, ja,
  es, fr, it, de, pt, ru, tr (latest, popular, top rated, movies and
  series each). There are no world_th or world_vi catalogs in the manifest,
  and those catalog endpoints return zero metas. A Thai or Vietnamese
  folder built on guessed IDs would be empty. Add those languages only via
  a builder or addon that proves non-empty Thai and Vietnamese catalogs in
  its manifest and catalog endpoint, then replace the addon on every player
  with backups and order preserved.
- Home layout API shape: settings_json items with type, order, enabled,
  addon_id, catalog_id, custom_title, collection_id, is_collection.
  Stale layouts reference removed addons and enabled rows that no longer
  exist. Pull fresh per platform before pushing, archive it, and verify by
  fresh pull plus TV screenshot of the actual rows.

### Addons

- Configure first addons: many Live TV and stream addons need a configure page
  visit to generate a personal install URL. The public manifest may show zero
  catalogs until Live TV is enabled in config. Enable it, then check the
  personal manifest catalogs before installing anywhere.
- If clipboard paste is blocked in your browser tool, a manifest URL encoding
  the same config values can work, but account side config changes will not
  auto sync to that install. Record that caveat for the user.
- Mirror the same addon set and order across players the user runs. Back up
  each platform before the change, verify count and order on each after.
- Subtitle addons that merge two languages into one track solve players that
  only auto enable one subtitle track. Verify with a real playback pair,
  endpoint track counts alone do not prove on-screen rows.

### Live TV: native M3U and EPG

Settings, Live TV. Verified screen layout:

- Accounts and playlists: M3U, Xtream, Stalker entries.
- Lists and guides by URL: Add M3U list, Remove chosen list.
- TV Guide: sort order (Category), hide categories.
- Quality menu has exactly three options: Show all, Show only 4K, Prefer 4K
  (prefer 4K without duplicate channels). There is NO 1080p floor option.
  Confirmed in app strings, not just UI.

Setup that works:

- Add a maintained free playlist by URL, for example iptv-org country lists:
  `https://iptv-org.github.io/iptv/countries/<country>.m3u`.
  Verify the playlist URL returns HTTP 200 before typing it on TV.
- EPG: if the playlist header carries an XMLTV guide URL (`x-tvg-url`), the
  guide auto adds and programme data populates. Verify a known channel shows
  now and next programmes.
- On-screen keyboard typing: ADB text input may be ignored by custom
  keyboards. D-pad typing works, screenshot verify character count before OK.
- Verify end to end: guide channel count and categories, EPG populated,
  test play one reliable channel full screen, back out clean to guide.
- The Settings Live TV tile can keep a stale "Not set up" label while the
  guide works. Trust the guide, not the tile.
- Multiple lists are supported, add country lists one at a time, verify each.
- Prefer disable or archive over delete for an unused list, so the user can
  toggle it back manually. If the UI has no toggle, replace directly and
  record the original URL for restore.

### 1080p+ only workaround (filtered M3U)

Native quality menu cannot floor at 1080p, so filter the playlist itself:

- iptv-org channel names carry quality tags: 2160p, 1280p, 1080p, 720p,
  lower, or untagged. Measured example, US list: 1535 entries, 1080p 670,
  2160p 2, 1280p 1, 720p 483, untagged 240. 1080p+ total 673.
- Build a filtered playlist keeping only entries tagged 1080p or higher.
  Preserve the header EPG URL, tvg-id, logo, and group untouched, so guide
  matching carries over. Verify every kept entry tag and stream URL.
- Host it where the TV can fetch it by URL (static hosting or companion host
  HTTP). A local file on the TV is a snapshot and may not load through the
  URL list UI, test before relying on it. Hosted URL list is the reliable
  route.
- Refresh: upstream playlists update often (iptv-org about twice daily).
  Regenerate on a schedule and republish the same URL, tokenless poller,
  delta only. A static file alone goes stale.
- Add filtered as a second list first, verify guide count, EPG, playback,
  then disable or remove the original per user preference. Keep original URL
  recorded.
- Watch the quality menu while testing: Show only 4K hides 1080p channels,
  which looks like an empty filtered list. Set Show all or Prefer 4K.
- Guide counts differ from playlist counts: dedupe and hide logic reduces
  shown channels. Compare like for like before calling entries missing.

## Silent app updater concept

- Tokenless poller, source check every few hours, inactive check every minute.
- Install only when TV is not in active use: screen off or dreaming, or
  launcher foreground idle about 30 minutes with no playback. Never interrupt
  a foreground app.
- Official sources only (project release pages). Skip apps with no verified
  official direct APK, log the skip. Store managed apps stay store managed.
- Guards: about 1 GB / 1024 MB free storage, sha256 verify against published
  digest, correct ABI asset (armeabi-v7a on many Fire TVs), signature mismatch
  means skip and log, never uninstall, never pm clear.
- Back up launcher settings before updating the launcher, hold the update if
  backup fails. Install with `adb install -r`, fallback chunked push plus
  `pm install -r`. Verify versionName after.
- System package installer UI cannot be redesigned without root, and silent
  no-confirm install needs installer-of-record status unavailable on
  Android 11. ADB install is the no-UI route.
- Log version changes. A version change is the signal to relearn menus.

## Performance notes

- Low RAM TVs (about 1.71 GB / 1710 MB class) need restraint: single app
  focus, background kill or trim on a timer, debloat by disabling packages,
  never uninstall system packages, keep a rollback enable list.
- Protected packages refuse disable, leave them alone.
- Debloat can kill voice, mic, or settings paths. Test the exact paths the
  household uses after each round, re-enable the piece that broke.
- Wi-Fi drops and VPN route drops look alike. Check signal, ping, and VPN
  state before blaming the app.

## Web tool UI rules, enforced

These rules govern every companion web page for this workflow: account
managers, addon editors, copy-URL pages, collection tools, and setup pages.
They are a publish gate, not a style preference. A page that breaks them is
not done, however well the underlying API calls work.

### One uniform system

- Build on one shared layout skeleton and CSS system: same spacing scale,
  typography, color tokens, dark mode by default, and card, button, form,
  banner, pill, and toggle components on every page. No page invents a
  one-off look, banner height, or button style.
- Mobile first. Nothing wider than the screen, no horizontal overflow, cards
  stack in one column on phones, tap targets stay thumb sized.
- Compact equal rows and buttons: repeated items (addons, profiles, lists)
  render as uniform rows with equal height, equal padding, and aligned
  actions. Buttons in a row share height and baseline. Uneven sized banners,
  ragged button blocks, and rows whose height depends on text length are
  defects to fix before publish, not cosmetic quirks.
- Long host names and labels wrap or truncate cleanly inside their row.
  They never push the action button off line or stretch the row.

### Production vs sandbox architecture

- Two builds from one shared core. **Production** is the generic public
  tool: sign in, profiles, addons copy/edit/order, plugins, home layout
  and collections pull, generic folder reorder, collection cover URL
  editing, exact shared home row reorder, mirror, backup, restore,
  library, log. Nothing else.
- **Sandbox** is the personal build: same core plus one-time recipes
  (named language/catalog builds, named collection redos, account layout
  repairs, named addon clipboard fixes) behind a collapsed recipes
  runner. Sandbox is a local file or private path only, never published,
  never indexed, never linked from production.
- Personal operations do not ship in production at all, not even hidden
  behind a toggle or collapsed section. Hidden production code is still
  public code: readable, copyable, and clutter for every other user.
- Implementation: shared core template, personal blocks wrapped in
  explicit sandbox-only markers, build flag `--target production|sandbox`
  strips marked HTML, JS implementations, and wiring for production.
  The production build fails if personal markers leak into the output.
  Verify by grepping the production artifact, not by trusting the UI.
- New personal operation: add it inside sandbox markers plus one runner
  config entry, preserving fresh pull, backup first, inline confirm,
  verify pull, Undo, masked secrets. Never add it to the generic core.
- Promotion: an operation enters production only when genuinely generic
  and repeated, renamed generically, account constants removed, and
  documented as a public feature. Example v2.14.0: a named folder cover
  repair and a named row move became generic editors (pick any folder,
  enter any https cover URL; move any shared home row to any position)
  in the shared core, collapsed in the Home card, fresh pull, backup,
  inline confirm, concurrency guard, verify, Undo. Sandbox inherits
  generic editors; account values stay runtime input, never code.
- Publish production only: local commit plus annotated tag first, push
  only the production artifact, served hash byte-matches local. Record
  the architecture in the repo (ARCHITECTURE.md) so future agents do not
  re-merge the builds.

### Navigation first, no long scroll

- Summary card at the very top: key numbers, account or profile state, and
  primary controls reachable with zero scrolling.
- Compact in-flow "Jump to" pill index under the header, plus in-flow
  "back to top" links at section ends. Never sticky or floating nav,
  filters, or banners on mobile.
- No page may be one long vertical scroll that forces hunting up and down.
  Long secondary sections collapse by default behind the standard toggle.
  A large component (full addon editor, log, backup panel) gets its own
  section or page tab instead of living inline in the main scroll.
- Long lists render truncated, about the first 15 rows, with a
  show-all / show-less expander. Page or tab switches preserve the user's
  current selections, profile, and filters.
- Helper text rule: all italic subtext, explanatory lines, and fine print
  that is not core content is hidden by default behind a collapsed toggle
  with a short title naming what the text is about, one tap to unhide.
  Core content (data, counts, dates, primary labels, controls, warnings
  that block an action) always stays visible. Walls of secondary text
  above the controls are a defect.

### Masked URLs, copy and edit

- Personal addon and manifest URLs embed API keys and auth tokens. Treat
  them as credentials in the UI too: never display a full personal URL by
  default. Show addon name, host only, and length or fingerprint if useful.
- Copy route: a Copy URL button per row writes the exact stored URL to the
  clipboard with `navigator.clipboard.writeText` on the tap gesture, URL
  never rendered on screen or written to the log. Confirmation and log
  lines name the addon only. Copy-all-as-markdown follows the same rule:
  clipboard only, never displayed.
- Edit route: URL fields start masked or collapsed behind an explicit
  Edit toggle. Revealing or editing is a deliberate tap, the field wraps
  or scrolls internally without breaking the row, and re-masking happens
  on save, cancel, or section collapse. One-line broken URL fields that
  clip the value with no copy or edit affordance are a defect.
- Clipboard read route (paste-in fixes): a Read clipboard button using
  `navigator.clipboard.readText` on the tap gesture, validate host and
  shape, reject public unauthenticated URLs, log host and length only.
  Note some browsers need the user's own tap on the button itself before
  clipboard access succeeds, design the flow for one tap, not a prompt hunt.
- Logs are sanitized always: names, hosts, counts, lengths, hashes. Never
  full URLs, tokens, or key fragments, in the page, console, or reports.

### Screenshot verify on mobile before publish

- Before publishing any web tool change, render it at a phone viewport and
  screenshot it: top summary, jump pills, each section collapsed and
  expanded, the longest list, and the copy/edit rows.
- Check the screenshots, not just the code: no horizontal overflow, no
  uneven banners or ragged buttons, no walls of helper text, no exposed
  full URLs, primary controls reachable without hunting, back-to-top
  present. Fix and re-screenshot until clean.
- Verify the served page byte matches the local build (hash compare) and
  the header shows the new tool version, so the screenshot proves the
  exact build users will load.
- Local git first: meaningful commit plus annotated semver tag before any
  publish, push mirrors that exact revision. Every UI lesson learned from
  a real screenshot or user complaint upgrades this section in the same
  task, with a changelog entry and a version bump.

## Verification checklist

- [ ] Start screenshot, blind sequence, verify screenshot. No per step shots.
- [ ] Screenshot processing: never feed raw 1920x1080 PNG (~2.2MB, ~1844 vision
  tokens) to vision. Local pipeline first: 960x540 JPEG q70 (~66KB, ~461
  tokens, ~150ms), row-title crop (~10KB, ~141 tokens), dhash diff to skip
  unchanged frames, OCR title crop to text (RapidOCR ~2.7s warm CPU,
  PaddleOCR lite ~3.9s) before any vision call. Vision only on the small
  JPEG or relevant crop. External screenshot MCPs (persistent scrcpy ROI,
  visual compressors, half-JPEG device agents) only if benchmarked faster
  on the actual TV link than this local pipeline.
- [ ] Backup archived and read back before any addon, list, or layout change.
- [ ] Fresh pull after change: count, names, order match intent.
- [ ] Manifest catalogs checked before install, home row impact stated.
- [ ] Live TV: guide count, categories, EPG now/next, one channel plays.
- [ ] Physical button test by user for Home and Menu mapping claims.
- [ ] Version, storage free, and animation scale 1x read back after installs.
- [ ] No secrets in logs, reports, or this skill. Placeholders only.
- [ ] Web tool: mobile screenshot verified before publish, summary top,
  jump pills, helper text behind toggles, compact equal rows and buttons,
  no uneven banners, no long scroll, URLs masked with copy/edit only.

## Changelog

- v1.5.0, 2026-12-29: generic production editors promoted from a
  named repair: collection cover URL edit plus exact shared home row
  reorder in shared core, sandbox inherits, no account constants in
  production.
- v1.4.0, 2026-12-29: production vs sandbox architecture. Personal
  one-time operations leave production entirely, not hidden behind a
  toggle: shared core template, sandbox-only markers, build flag strips
  personal HTML/JS/wiring from production with leak-check failure,
  sandbox local file only never published. Supersedes the v1.3.0
  collapsed Advanced maintenance placement.
- v1.3.0, 2026-12-29: one-time operations are not public buttons. Generic
  reusable features only in main UI; account-specific builds, redos,
  repairs, and named addon fixes live behind collapsed Advanced
  maintenance with a config-driven operation runner, preserving backup,
  confirm, verify, and Undo. Lesson source: explicit Thai/Vietnamese,
  World redo, shared-home, and PenguPlay clipboard buttons cluttering the
  public tool.
- v1.2.0, 2026-12-29: enforced web tool UI rules. Uniform dark mobile
  system, summary top with jump pills, helper text hidden behind titled
  toggles, compact equal rows and buttons, masked URLs with copy/edit
  only, no long scroll or uneven banners, mobile screenshot verification
  as a publish gate. Lesson source: account manager page screenshot with
  uneven banners, long scroll, hard navigation, and one-line broken URL
  fields.
- v1.1.1, 2026-12-29: TV local home rows override, queued row pull on
  Row limit raise, Add to Home blocker, screen off ADB proof.
- v1.1.0, 2026-12-29: collections redo method, Row limit gate, verified
  Xperience world catalog language limits.
- v1.0.0, 2026-12-29: initial skill, blind remote sequences, Glassio
  Menu and Home watcher, Nuviofy collections, Live TV M3U and 1080p+
  filtered list, silent updater concept.

## References

- `references/menu-map.md`: recorded menu entries and blind sequences to fill
  in per device and app version.
