---
name: wire-into-my-server
description: Install Lombo-Forge apps into the user's own self-hosted media server and wire them into their stack and dashboard (cards, buttons, hand-offs between apps), following each app's integration docs. Use when the user asks to add, connect or integrate a Lombo app (LomboAudit, LomboSubs, LomboNap, LomboTier, LomboShrink, LomboNudge, LomboVisa, LomboFarewell, LomboVault and the others) into their server or repository.
---

# Wire Lombo-Forge apps into the user's server

The map is `docs/integrate.md` in the Lombo-Forge hub repository
(https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md). Read it first, then the page each row links to.

## 1. Look before you ask

Read the user's repository: the compose file (service names, networks, where data folders live, how secrets are
loaded), the reverse proxy config, and their dashboard if they have one (framework, how it reads files, how it calls
other services, how its tests run). Fit everything to what is there; never add a second way of doing a thing they
already do.

## 2. Ask only what the repo cannot tell you

Which apps they want, and for each one whether the quick start is enough or they want a connection from the map's
table. Then the values only they have: URLs as their containers see them, API keys (they paste them into `.env`
themselves; never print one back), webhook URLs.

## 3. Install each app with its quick start

Follow the app's README, "Install in a minute", adapted to their compose file: pin the image to a version tag, create
the data folder before the first start with the owner the container runs as, put secrets in `.env`, keep dry run on.
Run `doctor` and fix every `[FAIL]` before going further.

## 4. Wire each connection

Follow the linked page's steps, in the user's language and framework. Rules that hold for every one:

- Read files the app writes defensively: a missing or damaged file is a state to show, never a crash. Ignore unknown
  fields. Mount read-only unless your side writes.
- Apps with an API (Nudge, Visa) stay on a private network, called only from the dashboard's server, never published.
- Add a test on their side for the new reader (a sample file, a missing file, a damaged file), in their test style.

## 5. Prove it

Finish with the "Check that it works" list on each linked page, on their machine, and show the result. Then tell them
what is still in dry run and what turning it off will do (for example: Audit's "Check now" also posts the report).

Never commit `.env`, a key, a token or a webhook URL. Never turn dry run off without the user's yes.
