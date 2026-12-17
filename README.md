# DevArt Sitemaps

DevArt Sitemaps is a Joomla 6 package for generating static XML sitemap files
outside normal frontend rendering.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-1.2.2-orange)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-blue)

---

## Overview

DevArt Sitemaps is a Joomla 6 package with:

- Component `com_devartsitemaps`
- Provider plugin `plg_devartsitemap_devartarticles`
- Provider plugin `plg_devartsitemap_devartbusiness`
- Provider plugin `plg_devartsitemap_devartevents`
- Provider plugin `plg_devartsitemap_devartvideo`
- Scheduler plugin `plg_task_devartsitemaps`

The package provides an administrator dashboard, provider discovery,
batch-based Current (open UTC month) and History sitemap generation, a
dedicated Google News sitemap, provider-specific clear and rebuild flows,
Joomla Scheduled Tasks integration, static sitemap file output, and a single
root `sitemap.xml` that references monthly provider parts under `articles/`,
`video/`, `business/`, and `events/`. Provider plugins remain independently
discoverable through the `devartsitemap` plugin group.

Fifteen administrator language packs are included (`en-GB`, `el-GR`, `fr-FR`,
`de-DE`, `es-ES`, `it-IT`, `pt-PT`, `cs-CZ`, `nl-NL`, `pl-PL`, `ru-RU`,
`uk-UA`, `ja-JP`, `tr-TR`, `zh-CN`).

---

## Version 1.2.2

DevArt Sitemaps **1.2.2** auto-detects the public site URL from trusted
administrator requests, keeps an optional manual override, and avoids silent
wrong-host writes from CLI or Scheduled Tasks.

### What's new

- Generation root order: Options override → CLI `--live-site` / Joomla `live_site` → saved detected URL → trusted admin request
- Auto-detect persists only from authenticated administrator / installer contexts (cache-safe)
- Dashboard shows selected URL, source, Rediscover action, and mixed-host warnings
- Article / hreflang locs use relative routing + subdirectory-safe `absoluteUrl` (external media/CDN unchanged)
- Same-host absolute URLs: one public-mount strip (or install-path strip when mount is non-root); root public mount keeps already-canonical paths
- CLI / scheduler skips safely when no public URL is available; published XML stays intact
- Database layer uses `createQuery()` (Joomla 6 deprecation cleanup)
- Continues 1.2.1: GPL-3.0-or-later, renamed GitHub repo, Dashboard GitHub / JED / Demo hubs

### Requirements

- Joomla 6.0+
- PHP 8.3+

### Safe update

Install or update using the full `pkg_devartsitemaps` package only. Safe update
from **1.2.1** / **1.2.0**.

Open the administrator Dashboard once after update so the public URL can be
auto-detected for later CLI or Scheduled Task builds. Optional: set Options
`Public sitemap base URL` or Joomla `live_site` as a manual override.

---

## Download

Latest package:

`pkg_devartsitemaps_v1.2.2.zip`

GitHub releases:

https://github.com/devartgr/devart-sitemaps/releases

Direct download:

https://github.com/devartgr/devart-sitemaps/releases/download/v1.2.2/pkg_devartsitemaps_v1.2.2.zip

---

## Development

`source/` is the only development source. Generated packages belong under
`builds/`. Public release ZIPs are copied under `releases/`.

Validate and build with:

```shell
php scripts/validate.php
php scripts/build.php
```

---

## Support

Project repository:

https://github.com/devartgr/devart-sitemaps

Website:

https://devart.gr

---

DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
Joomla! is a registered trademark of Open Source Matters, Inc.
