# Changelog

## 1.2.2 — 2026-12-17

- Auto-detect public sitemap base URL from trusted administrator requests; optional Options override
- Generation root order: `sitemap_base_url` → CLI `--live-site` / `live_site` → detected → trusted admin request; CLI/scheduler skips safely when none are available
- Article / hreflang locs use relative Route + `SiteUrlResolver::absoluteUrl` (same host as other providers; external media/CDN unchanged)
- Subdirectory installs: `absoluteUrl` strips the real installation path for router inputs; same-host absolute URLs strip the public mount once (or the install path once when the public mount is non-root); root public mount keeps already-canonical paths
- Persist detected URL clears Joomla `_system` component cache; failed store does not mutate in-memory params
- Dashboard: selected URL, source, Rediscover, mixed-host warning; Options Save preserves detected URL
- `reconcileArchiveCompletion` / `rebuildArchiveFromStart` guard generation root before writes/resets
- CLI `--live-site` is honoured in the generation root chain
- Database queries use `createQuery()` instead of deprecated `getQuery(true)` (SM-02)

## 1.2.1 — 2026-12-14

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Ship the full GPL-3.0 license text in the repository, package ZIP, and every inner extension ZIP
- GitHub repository renamed to `devartgr/devart-sitemaps` — update server, changelog, and info URLs updated
- Package install/update migrates the Joomla update site from the legacy GitHub path to `devart-sitemaps` and keeps a single `#__update_sites` row
- Administrator Dashboard: GitHub / JED / Demo hubs plus project support note
- Update server description clarified for Joomla Extensions

## 1.2.0 — 2026-11-03

Public minor release after `1.1.2`. Intermediate local packs (`1.1.3` and
pre-release `1.2.0` builds) are not published separately.

### Changed
- Stable monthly urlset parts per provider (`articles/`, `video/`, `business/`,
  `events/`) under one root `sitemap.xml` (no nested provider indexes)
- Removed `hot_window_months`; Current = open UTC month; History seals older
  months from Tools; Google News stays independent
- Current jobs seal-pass recent unsealed months before rebuilding the open month
- Sealed-month ledger table `#__devartsitemaps_months`
- Identical sitemap publishes keep existing files when sha256 matches
- Archive Scheduled Task retired (existing rows disabled on update); Current
  Month keeps routine id `devartsitemaps.hotwindow`
- Legacy `live/` + `archive/` layout migrates by rename into provider folders
- Sitemap parts rotate before the 50 MiB protocol limit (soft ~48 MiB);
  oversized XML is rejected before publish
- Job claims use MariaDB/MySQL `GET_LOCK` around the claim UPDATE
- Rebuild From Start resets the sealed ledger only and keeps existing month
  files until History rewrites them; Clear remains destructive
- Google News Tools build is async (start/continue/stop/progress) and can run
  while History is building
- Includes unpublished `1.1.3` hardening: stepped Current UI, archive progress
  in admin cache, chunked association lookups, deferred archive diagnostics,
  and related Tools/docs cleanups

### Fixed
- Successful empty month builds clear stale month parts (no infinite stale URLs)
- Month rollover no longer risks dropping content that never moved live→archive
- History cursor follows contiguous sealed months so Current seal-pass cannot
  mark History complete early
- Scheduled Current Month runs all enabled providers (articles, video,
  business, events), not only articles
- Current finalize uses the job's frozen open-month label across month
  boundaries
- Seal-pass includes empty lookback months that still have on-disk parts or an
  open ledger row
- Root `sitemap.xml` excludes retiring month parts before orphan cleanup
  (3→1 / 1→0 no longer leave broken index refs)
- Scheduled Current/News tasks return `KNOCKOUT` when `BuildResult.success` is
  false (partial provider failure is no longer reported as OK)
- Month part writers flush and measure size every 100 URLs (not per URL), and
  every URL once a part reaches ~40 MiB, keeping the 48→50 MiB margin
- History Rebuild From Start is provider-aware and blocks clearly when another
  History worker is running
- Google News job file count reports `news.xml` only

### Notes
- Requires Joomla 6.0+ and PHP 8.3.0+
- Install/update only through `pkg_devartsitemaps`
- For production CLI/scheduler builds, set Options `sitemap_base_url` or Joomla
  `live_site`

## 1.1.3 — 2026-11-02 (Pack A + Pack B)

Unpublished intermediate local pack; changes are included in public `1.2.0`.

### Fixed
- Archive reconcile refreshes events indexes with video and business
- `registerFile` skips missing files instead of calling `filesize`/`hash_file`
- Empty recent/current builds no longer wipe existing live/provider files
- Articles `hasContent` without date filters uses `LIMIT 1` instead of `COUNT(*)`

### Changed
- Archive start defers expensive count/date-range diagnostics until no pending
  month remains, and logs them on the completed diagnostic job
- New installs / newly created profiles default `hot_window_months` to `2`
  (existing profile settings unchanged)
- Removed unused `buildIndex` stub and empty `scripts/clean-builds.php`
- Fixed duplicate `FileManager::cleanupByPrefix` docblock
- Documented Nginx `.tmp` deny, Cloudflare cache guidance, and optional
  large-site `#__content` index in `docs/architecture.md`
- Archive progress JSON moved to `administrator/cache/com_devartsitemaps`
- Daily auto-prune also removes stale `.tmp` scratch XML
- Association `IN()` lookups are chunked; batch heartbeats update `touched`
- Invalid URL warnings include a first sample URL
- Component installer no longer force-sets `published`/`is_default` on update
- Recent/current builds are stepped one hot-window month per request with
  Archive-style progress UI (Start/Continue/Stop); Build All Current chains
  providers asynchronously
- Build Tools clarifies that updates are static and driven by manual builds or
  Joomla Scheduled Tasks (not calendar auto-rollover)

### Notes
- Requires Joomla 6.0+ and PHP 8.3.0+
- Install/update only through `pkg_devartsitemaps`

## 1.1.2 — 2026-10-23

### Fixed
- Fresh install no longer fails when `postflight` ensures retention indexes:
  `MaintenanceManager` is loaded from disk because the component PSR-4
  autoloader is not registered yet during installer `postflight`

### Notes
- Requires Joomla 6.0+ and PHP 8.3.0+
- Install/update only through `pkg_devartsitemaps`

## 1.1.1 — 2026-10-08

Hardening, large-site performance, and Joomla 7 API readiness after the 1.1.0
quality audits. Single public patch — no intermediate private releases.

### Fixed
- Stale recovery for all job modes (archive 120s, other 600s)
- Atomic `claimJob` to close the queued→running race
- `robots.txt` updates are non-fatal and compare-before-write
- Single-rename publish path (no `.previous` gap)
- Google News SQL 2-day date window (no PHP-only filter gap)
- Unicode SEF locs percent-encoded before URL validation
- Provider mappings no longer force `enabled=1` on every boot
- Install/update no longer force-re-enables disabled providers or plugins
- Tools/Dashboard no longer run expensive `#__content` probes on page load
- Recent/Current URL stats count video/business/events (not only `live`)

### Changed
- Runtime `.tmp/.htaccess` uses `IfModule` for Apache 2.4 / legacy
- Articles `Route::link` uses `xhtml=false`
- Removed unused `emitJsonAndContinue` helper
- `Factory::getLanguage()` → `$app->getLanguage()`
- Provider discovery via dispatcher + `GenericEvent` (no `triggerEvent`)
- Packaged `media/joomla.asset.json`; admin CSS stays on `addStyleSheet`
- Progress writes throttled to ~2s; `archive-progress.json` only for archive builds
- Auto retention prune (≤1/day, chunked) after successful Recent / Google News builds
- i18n for robots Options field and maintenance controller messages
- Articles/Video date windows use sargable OR predicates
- Archive month probes use index-friendly `hasContent()` LIMIT 1 lookups
- `archiveProgress` reconciles only when idle and caches status snapshots (~8s)
- Video provider mapping defaults to disabled on first insert

### Notes
- Requires Joomla 6.0+ and PHP 8.3.0+
- Install/update only through `pkg_devartsitemaps`
- For production CLI/scheduler builds, set Options `sitemap_base_url` or Joomla
  `live_site`

## 1.1.0 — 2026-08-25

Public minor release after baseline `1.0.1`. Intermediate local builds
(`1.0.2`–`1.0.14`) are not published separately.

### Added
- Fifteen packaged language packs (`en-GB`, `el-GR`, `fr-FR`, `de-DE`,
  `es-ES`, `it-IT`, `pt-PT`, `cs-CZ`, `nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`,
  `ja-JP`, `tr-TR`, `zh-CN`)
- `SiteUrlResolver` for canonical sitemap base URLs
- XmlGenerator rejection of overlong/invalid loc URLs
- Schema update markers for `1.0.x` and `1.1.0`
- Argos language generation and Google gap-fill maintenance scripts

### Changed
- Administrator Dashboard Exts-style hub cards and DevArt red active submenu
- Articles `loadAlternates()` public access/category/publish filters
- Business/Events/Video absolute URLs via `SiteUrlResolver`
- Google News 2-day window compared in UTC
- Package-only GitHub updateserver
- JED/JAMSS quieting for concurrent-build guard and control-character checks

### Security
- `.tmp` directories receive `.htaccess` + `web.config` deny rules
- Invalid sitemap locs are skipped without failing the full build

### Notes
- Requires Joomla 6.0+ and PHP 8.3.0+
- Install/update only through `pkg_devartsitemaps`
- Production CLI/scheduler builds should set Options `sitemap_base_url` or
  Joomla `live_site`

## 1.0.1 — 2026-07-22

Production stability and Google Search Console compatibility.

- Root `sitemap.xml` publishes only final sitemap files
- Nested sitemap indexes are skipped from the root sitemap with logging
- Dashboard links for Main Sitemap and Google News Sitemap
- robots.txt block publishes Main + Google News sitemaps
- Cloudflare recommendation: URI Path contains `sitemaps`

## 1.0.0 — 2026-07-22

Initial public stable release for Joomla 6.

- Static XML sitemap generation outside frontend rendering
- Providers: Articles, Business, Events, Video
- Google News sitemap, archive monthly splitting, Scheduled Tasks
- Dashboard, build history, activity logs, rebuild/continue/stop/clear
