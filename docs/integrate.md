# Wire the apps into your own server

Each app's README has an **Install in a minute** quick start: a compose service, a few settings, `doctor`. That is all
most people need. This page is for going further: cards and buttons in your own admin page, apps that hand work to each
other, and the small touches that make it feel like your server. It is the map of how the author's own server is wired,
so you can copy as much or as little of it as you want.

It is written for a coding agent as much as for a person. The expected way to use it: open your own server's repository
in a coding agent (Claude Code, or any other), and ask it to "wire LomboX into my server following
https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md". The agent reads your compose file and your
dashboard's code, then follows the page linked from each row below. Claude Code users can copy the
[`wire-into-my-server` skill](../.claude/skills/wire-into-my-server/SKILL.md) into their repo's `.claude/skills/`.

## Contents

- [Before you wire anything](#before-you-wire-anything)
- [The connections](#the-connections)
- [Make it yours](#make-it-yours)
- [How the author's server fits together](#how-the-authors-server-fits-together)

## Before you wire anything

- **Install the app with its quick start first** and get every `doctor` line to `ok`. Wiring an app that does not run
  only hides the problem.
- **One app at a time, in dry run.** Every app that changes something starts in dry run. Read its log (or `plan`) for a
  few days before you turn it off.
- **Files over network calls.** Most connections are one JSON file in the app's data folder that your dashboard mounts.
  Mount it read-only unless the row says your side writes.
- **APIs stay private.** The two apps with an HTTP API for your dashboard (Nudge, Visa) must sit on a private network
  that only your dashboard's **server** reaches: never a published port, never called from a browser.
- **Secrets only in `.env`.** API keys, tokens and webhook URLs never go into a committed file.
- **Data folders exist before the container starts**, owned by the user the container runs as; otherwise Docker
  creates them as root and the app cannot write.

## The connections

| You want | Apps | Turned on by | Follow |
|---|---|---|---|
| A card with the weekly library audit, and a "Check now" button | Audit | `REPORT_FILE`, `RUN_NOW_FILE` | [lombo-audit: integrate.md](https://github.com/Lombo-Forge/lombo-audit/blob/main/docs/integrate.md) |
| A card listing titles still missing subtitles | Subs | its state file | [lombo-subs: integrate.md](https://github.com/Lombo-Forge/lombo-subs/blob/main/docs/integrate.md) |
| Each person sets their own "Still watching?" hours; a page shows who is about to be asked | Nap | `LIMITS_FILE`, `STATUS_FILE` | [lombo-nap: contracts.md, "How a page or panel uses this"](https://github.com/Lombo-Forge/lombo-nap/blob/main/docs/contracts.md#how-a-page-or-panel-uses-this) |
| Stuck requests in your dashboard, with a Retry button | Nudge | `lombo-nudge serve`, `API_TOKEN` | [lombo-nudge: contracts.md, "How a page or panel uses this"](https://github.com/Lombo-Forge/lombo-nudge/blob/main/docs/contracts.md#how-a-page-or-panel-uses-this) |
| Refuse sign-ins from abroad before they happen; travel windows from an admin page or an "I'm travelling" button | Visa | `gateway`, `api`, the two tokens | [lombo-visa: integrate.md](https://github.com/Lombo-Forge/lombo-visa/blob/main/docs/integrate.md) |
| Titles that never leave a chosen disk, picked from your dashboard | Tier | `PIN_FILE`, `PIN_BRANCH` | [lombo-tier: pinned-titles.md](https://github.com/Lombo-Forge/lombo-tier/blob/main/docs/pinned-titles.md) |
| Show where each title lives (SSD or HDD) | Tier | `tiers.json` in `DATA_DIR` | [lombo-tier: contracts.md, tiers.json](https://github.com/Lombo-Forge/lombo-tier/blob/main/docs/contracts.md#tiersjson-where-each-title-lives) |
| Nothing is moved between disks while files are being converted | Shrink and Tier | one shared `SESSION_FILE` | [contracts.md, C1](contracts.md#c1-the-conversion-session-file) |
| Sonarr and Radarr see a converted file at once | Shrink | `SONARR_URLS`, `RADARR_URLS`, `ARR_LIBRARY_DIR` (1.1.0 and later); before that, `POST_SWAP_COMMAND` | [lombo-shrink: how-it-works.md, the swap](https://github.com/Lombo-Forge/lombo-shrink/blob/main/docs/how-it-works.md#the-swap) |
| A "Leaving soon" row in Jellyfin and a "Keep it longer" button | Farewell | its keep call | [lombo-farewell: contracts.md](https://github.com/Lombo-Forge/lombo-farewell/blob/main/docs/contracts.md) |
| Backups that hold consistent copies of live databases | Vault | `PRE_BACKUP_COMMAND` | [lombo-vault: how-it-works.md, live databases](https://github.com/Lombo-Forge/lombo-vault/blob/main/docs/how-it-works.md#live-databases) |
| A ping to an uptime monitor after each run | Tier, Vault | `PING_URL` | each app's README, Settings |

Each linked page has the setup, the file or call with its rules, and a list to check that it works. An agent should
finish with that list, not with "the code compiles".

## Make it yours

None of these need code:

- **Your server's name** in posts (Wrapped's "November on *Name*"): Jellyfin, Dashboard > General > Server name.
- **The sender's name and picture** of every Discord post: each webhook has its own (channel settings > Integrations >
  Webhooks). Name them after your server and upload your logo; every app's posts then come from "your server".
- **Where posts go:** one webhook per channel. The author gives the monthly Wrapped post its own webhook and sends the
  alerts (Audit, Subs, Tier, Vault) to an admin-only channel.
- **When things run:** each app's `INTERVAL_SECONDS` or `POST_HOUR`, in the container's `TZ`.
- **Names left out:** `LOMBO_WRAPPED_SHOW_VIEWERS=false` keeps people's names out of the monthly post.

## How the author's server fits together

One Docker Compose stack on one Linux box: Jellyfin, Seerr, Sonarr, Radarr (a second one for 4K), Bazarr, Maintainerr,
a reverse proxy, and a small Python web panel (FastAPI) for the admin and for friends' account pages. Every app runs as
its own compose service from the published image, pinned to a version tag, with its data folder under one appdata
folder on the SSD. The panel is the only custom code; it holds no app logic of its own any more, only the wiring below.

| App | How it is wired |
|---|---|
| Audit | Data folder mounted into the panel, writable. The Library tab card and "Check now" are built from its integrate page. |
| Subs | Data folder mounted into the panel read-only; the "Missing subtitles" card. Its state file was seeded from the panel's old list so no clock restarted. |
| Nap | The panel's "My account" page lets each person pick 1 to 6 hours (3 by default) and writes the limits file; the admin page reads the status file. |
| Nudge | A second container from the same image runs `serve` on the private network; the panel's Requests tab reads its findings and calls Retry (Decline is the panel's own call to Seerr). |
| Visa | The reverse proxy sends Jellyfin's sign-in paths to `lombo-visa gateway`; a third container runs `api`; the panel's admin page lists and allows trips. |
| Tier | Two containers: `plan` (read-only mounts, feeds the panel's Library tab through `tiers.json`) and `run` nightly (writable mounts). The panel's "Keepers" list is the pin file, kept on one dedicated SSD. |
| Shrink | Converts on the main PC with a discrete graphics card and swaps on the server. A host script opens the conversion session (same file format as `lombo-shrink session`), which Tier reads to stand down. |
| Farewell | Keeps the Jellyfin "Leaving soon" collection in step with Maintainerr. The "Keep it longer" button is still the panel's own (it predates Farewell's keep call). |
| Vault | A host script run by a systemd timer as root: copies every SQLite database with `sqlite3 .backup` (checked with `PRAGMA integrity_check`) and dumps a Postgres database into a stage folder, then runs Vault over appdata plus that folder. |
| Gate | Seerr's request rules; reads free space from the media pool, mounted read-only. |
| Genres, Wrapped, Hangup, Saga | Quick-start installs: settings only (Saga also reads a rules file from the repo), no wiring. |
