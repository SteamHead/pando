# student-collabs

**Seed Swap: students at different schools making parts of each other's
projects, starting with card games.** This repository holds the design notes.
Nothing is built yet.

Seed Swap is a SteamHead project. The public description is the concept page at
<https://steamhead.space/seedswap/>; this repository is where the thinking
behind it lives, and where the software will live once there is some.

## Status

Concept stage, as of 2026-12-17 (manual). The design below has been talked
through but not tested. The plan is to build it in small pieces and try each
one in SteamHead's own makerspace classes before building the next, starting
with card games exchanged between schools we already teach at.

Most things that are not in [docs/design.md](docs/design.md) are undecided,
including which network or backend it runs on. Where a choice is open, the
design notes say so rather than guessing.

## Contents

| Document | What it covers |
|---|---|
| [docs/design.md](docs/design.md) | What Seed Swap is, the decisions made so far, what comes after card games, privacy, where AI fits, and the open questions |

## Elsewhere

This repository does not restate facts that other SteamHead documents own.

- **Branding, licensing, and org-wide conventions** live in SteamHead's
  standards repository (private to the team). The public licence statement is
  at <https://steamhead.space/license/>: writing is CC BY-SA 4.0, code is MIT,
  and photographs or video of identifiable people are all rights reserved.
- **The concept page** is `src/pages/seedswap.astro` in
  [SteamHead/steamhead-site-rebuild](https://github.com/SteamHead/steamhead-site-rebuild).
  When a decision here changes, check whether the page needs to change too.

## Rules for this repository

This repository is public. Never commit student work, student names,
photographs, recordings, transcripts, credentials, keys, or tokens.

## Get involved

Advice is as welcome as code. Email james@steamhead.space, or find James on
Farcaster as [@jameslearns](https://farcaster.xyz/jameslearns). Issues on this
repository are open for questions and suggestions.
