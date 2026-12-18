# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v26.12.18

### Changed

- **The archived websites** (RoboStux Website v3, v2 and v1) moved from the Web group into a new **Archived** group, which starts closed on the page so they're still checked but out of the way. It opens itself while one of them is down or degraded. Their history carries on

## v26.11.28-1

### Added

- **The archived websites** are checked: RoboStux Website v3 (`https://v3.robo.st`, 2025-2026), v2 (`https://v2.robo.st`, 2020-2025) and v1 (`https://v1.robo.st`, the 2018-2020 holding page), in the Web group

### Removed

- The RoboStux Old Website and RoboStux Older Website monitors and their history: those addresses are retired, and the same sites are now the v2 and v1 archives

## v26.11.28

### Added

- **RoboStux for Fluxer** is checked: `https://shard1.robo.st/health/fluxer`, up on a 200 (the Fluxer bot connected and ready), down on a 503. It's in the Bot group next to RoboStux for Discord

### Changed

- **RoboStux Shard 1** counts Fluxer as well as Discord: its description says Discord and Fluxer, with only Twitch still coming soon. It still checks `https://shard1.robo.st/health/all`, the same as the new combined `https://shard1.robo.st/health`

## v26.11.15-1

### Changed

- **Branches: `test` → `staging` → `main`.** Work and releases still happen on `test`, but changes now reach `staging` through a pull request from `test`, and `main` (live) only through a pull request from `staging`. Nothing is pushed to `staging` or `main` directly; the status page still deploys only from `main`. `commit.sh`/`commit.bat` refuse to run on `staging` or `main`, and after tagging they print the push command and both `gh pr create` commands. CONTRIBUTING's "Branches and going live" section and the README's Versioning section describe it. CI also runs on `staging`

## v26.11.15

### Added

- `dev-server.sh`/`.bat --lan`: the local preview listens on all interfaces, so phones and other devices on your network can open it, and prints the addresses to open (usually the `192.168.x.x` one). Without it, it still listens on `127.0.0.1` only. Documented in the README and CONTRIBUTING

## v26.11.08

### Changed

- The README says the services are **checked regularly** instead of "every 5 minutes". The workflow still asks GitHub for a run every 5 minutes, but GitHub runs scheduled workflows best-effort, often only a few times a day, and the status page shows the real check rhythm. The comment on the workflow's schedule says the same. The schedule itself is unchanged

## v26.11.07-1

### Changed

- The bot's server is now **shard1.robo.st** (node1.robo.st redirects there). **RoboStux Node 1** is now **RoboStux Shard 1**, which checks `https://shard1.robo.st/health/all`: every platform, 200 when every live one is ready, with Fluxer and Twitch listed as coming soon. **RoboStux Bot** is now **RoboStux for Discord**, which checks `https://shard1.robo.st/health/discord`. Both only count a 200 as up, and both keep their slugs (`node-1`, `bot`), so their history carries on. The README Monitors table matches

## v26.11.07

### Added

- Three monitors: **RoboStux Old Website** (old.robo.st) and **RoboStux Older Website** (older.robo.st), the preserved older designs, and **RoboStux GitHub Pages** (robostux.github.io), so every live RoboStux site is checked. The README Monitors table lists them
- `.github/workflows/ci.yml`, which runs `tests/version.sh` on every push to `main` and `test` and on every pull request (`githup.yml` still deploys from `main` only)

### Changed

- Work happens on the new `test` branch and reaches `main` only through a pull request, reviewed and merged by Leo; releases are committed and tagged on `test`. `CONTRIBUTING.md` has a Branches section, the README's Versioning section says so, and `commit.sh`/`commit.bat` say to push `test`

## v26.11.06-2

### Changed

- `README.md` calls the bot's monitor RoboStux Bot, its full name, and describes `icons/` and `scripts/badge-icons.py`
- `CONTRIBUTING.md` drops its "Release process" section, which repeated the Versioning section in less detail

## v26.11.06-1

### Added

- `scripts/badge-icons.py` (copied from StuxGroup/Services, which adapted it from TheRidgwells/Projects), which builds badge-style icons in RoboStux's colours, and `icons/`, the favicon set it builds for the status page

### Changed

- The status page's logo and favicons are now its own badge icon (the RoboStux mark on a round avatar with a heartbeat badge in the bottom-right corner) instead of the plain RoboStux logo and icon. The README's header shows the same icon, with the alt text `RoboStux Status icon`

## v26.11.06

### Changed

- Every monitor on the status page now uses its full name: **RoboStux Website**, **RoboStux CDN**, **RoboStux Node 1** and **RoboStux Bot** instead of `Website`, `CDN`, `Node 1` and `Bot`. Slugs are unchanged, so each monitor keeps its history
- The Monitors table in `README.md` uses the same names, and `CONTRIBUTING.md` asks for full names on new monitors

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.3.6
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v1.3.6

### Changed

- `timeout` raised from 10 to 15 seconds per attempt, matching the 15-second `max_response_time` and GitHup's new defaults

## v1.3.5

### Changed

- `max_response_time` raised to 15 seconds (GitHup's new default), so a slow but working site is no longer shown as degraded

## [1.3.4] - 2026-10-01

### Added

- `.markdownlint.json`, the same markdownlint settings the other Stux status repos and GitHup use

### Fixed

- A double blank line in `CHANGELOG.md`, so the Markdown files pass markdownlint

## [1.3.3] - 2026-10-01

### Changed

- Opted in to GitHup v1.8.0's `fill-gaps` option (`repeat: 4`, `repeat-interval: 300`): when GitHub runs the 5-minute schedule late, a run now checks up to 4 times, 5 minutes apart, instead of once. A run that is on time still checks once. GitHub often runs the 5-minute schedule only every few hours. The check job's timeout is now 25 minutes

## [1.3.2] - 2026-10-01

### Removed

- The copyright line in the status page footer: `site.copyright` is no longer set, as status pages don't need one

## [1.3.1] - 2026-10-01

### Added

- A copyright line in the footer (Copyright © START–CURRENT HOLDER), from the new `site.copyright` setting in `.githup.yml`; it needs GitHup 1.7.0 or later

## [1.3.0] - 2026-10-01

### Added

- A `legal:` block in `.githup.yml` (operator, company, contact, host, effective date): GitHup generates the **Boring Legal Stuff** hub at `/legal/` and its six sub-pages, a themed 404 page, `sitemap.xml`, `robots.txt` and `/sitemap/`, all in the status page's own template (needs GitHup v1.6.0, picked up through `StuxGroup/GitHup@v1`)
- The sitemap's base URL comes from `site.cname`

### Changed

- The status page comes entirely from GitHup's template, with one version and one changelog: the footer shows only **Powered by GitHup vX.Y.Z**, linking to GitHup's changelog
- `dev-server.sh`/`.bat` and the workflow no longer copy `site/`, `CHANGELOG.md` or `VERSION.md` into the page; the dev server still builds with the local GitHup checkout, so the new pages show locally

### Removed

- The hand-made `site/` folder: the legal hub and sub-pages, the `/changelogs/` page (and `/changelog/` redirect), the 404 page and their shared assets. This repo keeps its own `CHANGELOG.md`, `VERSION.md` and tags
- `site.changelog` (and `site.legal`) from `.githup.yml`; `site.changelog` is deprecated in GitHup v1.6.0

## [1.2.0] - 2026-09-30

### Added

- A **Created with** line in the footer of the hand-made `/changelogs/` page: a heart, code brackets and a coffee mug, by StuxieDev

### Changed

- The dev-mode banner on the hand-made pages is the shared Stux site banner: a muted strip in the page's colours with a label chip and a faint icon pattern, replacing the yellow hazard stripes. It stays at the top and pushes the page down by its exact height, so it never covers anything, including on phones. In dev mode, `?banner=soon,maintenance,site` previews the other banner styles
- The dev banner is switched on by `dev-server.sh`/`.bat` (they write `assets/dev-mode.js` into the local build) instead of by looking at the hostname, so `--no-dev-mode` now hides it everywhere; the old `?nodev=1` is gone
- The footer's **Powered by GitHup** and service links are muted until hovered or focused, and footer logos are 28px and fade in without the hover glitch (the same filter functions in every state)
- `dev-server.sh`/`.bat` use a local GitHup checkout (`../GitHup` or `../../Stux.Group/GitHup`) when there is one, so local previews show the newest GitHup
- Needs GitHup v1.5.0 for the status page's own new banner and muted footer (it's picked up through `StuxGroup/GitHup@v1`)

## [1.1.0] - 2026-09-30

### Added
- A **Changelogs** page at `status.robo.st/changelogs/` with two tabs: this status page's own changelog (with its version) and GitHup's (read live from its `v1` release), with each release's sections sorted into a fixed order and coloured type badges; `/changelogs/#githup` opens the GitHup tab, and `/changelog/` redirects to `/changelogs/`, keeping the `#tab`
- `site/`, holding the changelogs page and its styles, published with the status page along with `CHANGELOG.md` and `VERSION.md`

### Changed
- Monitors are grouped on the status page and in the README table, using GitHup v1.4.0's `groups`: **Web** (Website, CDN) and **Bot** (Node 1, Bot); slugs are unchanged, so every monitor keeps its history
- The status page footer's first link is now this page's version (`v1.1.0`), linking to `/changelogs/` (GitHup v1.4.0's `site.changelog`), and the footer shows the GitHup version that built the page
- The page is now deployed with `actions/deploy-pages` (GitHup builds it into `_site` with `deploy: "false"`, then `site/` and the changelog files are copied on top) instead of GitHup pushing a `gh-pages` branch, so the repository's Pages source must be **GitHub Actions**; pushes that change `site/`, `CHANGELOG.md` or `VERSION.md` rebuild the page
- The workflow uses `actions/checkout@v7`
- `dev-server.sh`/`dev-server.bat` copy `site/`, `CHANGELOG.md` and `VERSION.md` onto the built page, like the workflow

## [1.0.0] - 2026-09-29

The first release of RoboStux's status page under a fresh version history. Earlier versions and their tags have been retired.

### Added
- A GitHup status page at `status.robo.st` monitoring the website (`robo.st`), Node 1 (`node1.robo.st`), the bot's health endpoint (`node1.robo.st/health`, where only a 200 counts as up) and the CDN (`global.media.robo.st`), checked every 5 minutes by `.github/workflows/githup.yml` using `StuxGroup/GitHup@v1`
- `.githup.yml` with the monitors, the RoboStux logo, icon and accent colour, and a "Boring Legal Stuff" link to `robo.st/legal`
- Incident issues opened automatically when a monitor goes down and closed when it recovers
- Monitoring data in `data/` (seeded empty) and a live status table in `README.md`
- A "Monitors" section in `README.md` listing what each monitor checks
- `dev-server.sh`/`dev-server.bat` to preview the status page locally with a DEV MODE banner
- `commit.sh`/`commit.bat` release scripts that read `VERSION.md` and tag `vX.Y.Z`

### Changed
- Replaced the previous status monitor with GitHup; the status page is now MIT-licensed under StuxieDev
