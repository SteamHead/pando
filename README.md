# pando

**Pando: collaborative projects across schools.** Students at different schools
help build each other's projects by exchanging assets, feedback, culture and
ideas. The first project is **Pando: Card Games**. This repository holds the
design notes. The software is not built yet.

Pando is a SteamHead project, called Seed Swap until 2026-12-22. The public
description is the concept page at <https://steamhead.space/pando/>; this repository is where the thinking
behind it lives, and where the software will live once there is some.

## Status

Concept stage, as of 2026-12-22 (manual). The design has been talked through
but not tested. The first exchange is planned between School-Lyceum No. 38 in
Astana and SteamHead in San Francisco: see
<https://steamhead.space/pando/card-exchange/>. It may run on teachers simply
sharing files, with pieces of Pando added as they are ready to try.

Most things that are not in [docs/design.md](docs/design.md) are undecided,
including which network or backend it runs on. Where a choice is open, the
design notes say so rather than guessing.

## Contents

| Document | What it covers |
|---|---|
| [docs/design.md](docs/design.md) | What Pando is, the decisions made so far, what comes after card games, privacy, where AI fits, and the open questions |

## Elsewhere

This repository does not restate facts that other SteamHead documents own.

- **Branding, licensing, and org-wide conventions** live in SteamHead's
  standards repository (private to the team). The public licence statement is
  at <https://steamhead.space/license/>: writing is CC BY-SA 4.0, code is MIT,
  and photographs or video of identifiable people are all rights reserved.
- **The concept page** is `src/pages/pando.astro`, and the first
  exchange is `src/pages/pando/card-exchange.astro`, in
  [SteamHead/steamhead-site-rebuild](https://github.com/SteamHead/steamhead-site-rebuild).
  When a decision here changes, check whether the page needs to change too.

## Rules for this repository

This repository is public. Never commit student work, student names,
photographs, recordings, transcripts, credentials, keys, or tokens.

## Get involved

Advice is as welcome as code. Email james@steamhead.space, or find James on
Farcaster as [@jameslearns](https://farcaster.xyz/jameslearns). Issues on this
repository are open for questions and suggestions.
