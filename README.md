<p align="center"><img src="brand/lombo-forge-banner.png" alt="Lombo Forge: small, sharp tools for self-hosted media" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/github/license/Lombo-Forge/lombo"></a>
  <a href="https://github.com/Lombo-Forge/lombo/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo/ci.yml?branch=main&label=CI"></a>
  <a href="https://ko-fi.com/datlombardo"><img alt="Support on Ko-fi" src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white"></a>
</p>

# Lombo

The hub of [Lombo Forge](https://github.com/Lombo-Forge): small, open-source tools for people who run their own media
server. Each tool does one job, lives in its own repository and works without this one. This repo holds the three things
they share: the **plugin repository manifest**, the **brand assets**, and the **list of tools**.

None of it is affiliated with or endorsed by the Jellyfin project; "for Jellyfin" only says what it works with.

## Contents

- [The tools](#the-tools)
- [Install the plugin from the manifest](#install-the-plugin-from-the-manifest)
- [How the apps work together](#how-the-apps-work-together)
- [Brand assets](#brand-assets)
- [Make your own](#make-your-own)
- [Website](#website)
- [Contributing](#contributing)

## The tools

Each README has a quick start and its known limits; the [organization page](https://github.com/Lombo-Forge) shows them all at a glance.

| Tool | What it does | Repository |
|---|---|---|
| **LomboTier** | Moves movies and seasons between SSD and HDD based on what people actually watch (mergerfs). | [lombo-tier](https://github.com/Lombo-Forge/lombo-tier) |
| **LomboShrink** | Uses the discrete graphics card in your main PC to re-encode a library to H.265, then swaps the smaller files in safely. | [lombo-shrink](https://github.com/Lombo-Forge/lombo-shrink) |
| **LomboShelf** | A streaming-style home screen and theme for Jellyfin's web client, as a plugin. | [jellyfin-plugin-lomboshelf](https://github.com/Lombo-Forge/jellyfin-plugin-lomboshelf) |
| **LomboNudge** | Finds requests that were approved but never arrived, and says why. | [lombo-nudge](https://github.com/Lombo-Forge/lombo-nudge) |
| **LomboNap** | Asks "Still watching?" and stops playback nobody is watching; reports what woke your sleeping disks. | [lombo-nap](https://github.com/Lombo-Forge/lombo-nap) |
| **LomboGate** | Approves small Seerr requests by itself and holds big TV requests for the admin. | [lombo-gate](https://github.com/Lombo-Forge/lombo-gate) |
| **LomboSaga** | Keeps Kavita collections for book series filled from rules you write. | [lombo-saga](https://github.com/Lombo-Forge/lombo-saga) |
| **LomboHangup** | Frees Live TV streams that Jellyfin keeps open after the viewer has gone. | [lombo-hangup](https://github.com/Lombo-Forge/lombo-hangup) |
| **LomboFarewell** | Mirrors titles scheduled for deletion into a "Leaving soon" collection and postpones them on request. | [lombo-farewell](https://github.com/Lombo-Forge/lombo-farewell) |
| **LomboVisa** | Blocks new Jellyfin sign-ins from abroad, with travel windows; fails open. | [lombo-visa](https://github.com/Lombo-Forge/lombo-visa) |
| **LomboVault** | Age-encrypted config backups and a restore drill that proves they restore. | [lombo-vault](https://github.com/Lombo-Forge/lombo-vault) |
| **LomboWrapped** | A monthly and yearly viewing summary, posted to Discord or any webhook. Reads Jellyfin's Playback Reporting plugin. | [lombo-wrapped](https://github.com/Lombo-Forge/lombo-wrapped) |
| **LomboGenres** | Keeps one Jellyfin collection per genre, so TV apps can browse by genre. | [lombo-genres](https://github.com/Lombo-Forge/lombo-genres) |
| **LomboAudit** | Weekly read-only audit: missing episodes, duplicates, no English, low bitrate, transcodes. | [lombo-audit](https://github.com/Lombo-Forge/lombo-audit) |
| **LomboIdle** | Finds Jellyfin accounts nobody has used for months, warns, and can disable them. | [lombo-idle](https://github.com/Lombo-Forge/lombo-idle) |
| **LomboSubs** | Finds titles Bazarr has had no subtitles for in a while and asks Bazarr to search again. | [lombo-subs](https://github.com/Lombo-Forge/lombo-subs) |
| **LomboInvite** | Invite links where a new user picks a name, a PIN and a profile picture; codes can be imported, links reused and the page themed. | [lombo-invite](https://github.com/Lombo-Forge/lombo-invite) |
| **Template** | Starting point for your own small Jellyfin companion app. | [lombo-jellyfin-template](https://github.com/Lombo-Forge/lombo-jellyfin-template) |

The container and Python tools are dry-run by default (LomboShelf is a Jellyfin plugin; LomboVault still writes backups in dry run). Each README says how far the tool has been tested.

## Install the plugin from the manifest

LomboShelf is the one tool installed through Jellyfin itself: Jellyfin dashboard, **Plugins**, **Repositories**, **Add**, and paste
`https://lombo-forge.github.io/lombo/manifest.json`. Then install LomboShelf from the catalogue. It also needs the File Transformation plugin; see its README.

## How the apps work together

A few apps hand work to each other through small JSON files and one HTTP call: [docs/contracts.md](docs/contracts.md).

Each app's README starts with a quick start. To go further (cards and buttons in your own dashboard, apps handing work
to each other, your server's name on the posts), follow [docs/integrate.md](docs/integrate.md): the map of how the
author's own server is wired, written so a coding agent can follow it in your repository. Claude Code users can copy the
[`wire-into-my-server` skill](.claude/skills/wire-into-my-server/SKILL.md).

## Brand assets

`brand/` has the Lombo Forge logo and banner and, under `brand/apps/`, every tool's icon and banner. The Lombo **L** is in
every icon. How the artwork is made and what the palette is: [docs/branding.md](docs/branding.md). Artwork is GPL-3.0 like
the code; the Cinzel font is under the SIL Open Font License ([NOTICE.md](NOTICE.md)).

## Make your own

Click **Use this template** on [lombo-jellyfin-template](https://github.com/Lombo-Forge/lombo-jellyfin-template), run one
script, replace one function.

## Website

`site/` is a one-page static site (no framework, no build, no external requests) published with GitHub Pages; it also
serves `manifest.json`. How to change it and turn it on: [docs/site.md](docs/site.md).

## Contributing

Issues and pull requests are welcome. The short rules are in the organization's
[CONTRIBUTING](https://github.com/Lombo-Forge/.github/blob/main/CONTRIBUTING.md); `AGENTS.md` here is the map for an AI agent.
