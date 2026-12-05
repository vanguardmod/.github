# VanguardMod

> A modern, competitive-grade mod for Wolfenstein: Enemy Territory — built on ETLegacy, designed for the next generation of ET players.

VanguardMod bridges the gap between legacy community mods (NoQuarter, NitMod, Silent, ETPub, Jaymod) and what a modern, competitive-oriented player base actually needs in 2026: tight netcode, modern UI, ESL/cup-ready match tooling, and a serious anti-cheat solution — without losing the fun-mode and quality-of-life features the broader community loves.

## What we’re building

- **Tight, modern gameplay** — reworked hitboxes, per-shot antilag reconciliation (Unlagged 2.0), competitive movement presets
- **Modern UI** — animated server browser, live in-game stats, match-summary screens, in-game demo browser
- **Match-mode out of the box** — ready-up, pause/unpause, sub-player system, map-veto, demo recording, casting/director mode
- **Fun-modes as plugins** — Gun Game, LMS, Zombie, Trickjump, plus custom modes via Lua API
- **WolfGuard anti-cheat** — exclusive server-side and ML-driven detection with a centralized, transparent global ban database

## Status

![Mod release](https://img.shields.io/github/v/release/vanguardmod/vanguard?label=mod)
![Manual](https://img.shields.io/github/v/release/vanguardmod/docs?label=manual)

**Available today:** Cup Mode and Fun Mode (`vg_fun`) with double-jump, fast reload and tunable fall damage · reworked hitboxes and damage model · netcode profiles · the [manual](https://github.com/vanguardmod/docs/releases/latest) (PDF/HTML) · the server [config-builder](https://github.com/vanguardmod/server-tools) · public ban list, server list and leaderboards on the website (in staging).

**In progress:** WolfGuard phase 1 (server-side signals and telemetry).

**Planned:** everything else in the list above — the roadmap lives in the [docs repo](https://github.com/vanguardmod/docs).

## Repositories

- **[vanguard](https://github.com/vanguardmod/vanguard)** — the mod itself. Public, GPL-3.0 (like ETLegacy). Builds native modules (`.so`/`.dll`) for Linux and Windows plus a ready-to-use `.pk3`; works without WolfGuard.
- **wolfguard** — the WolfGuard anti-cheat. Private. A separate judging service (game-server agent + backend), not linked into the mod.
- **website** — [vanguardmod.com](https://vanguardmod.com): downloads, server list, leaderboards, player profiles, public ban list and appeals, issue tracker, admin portals. Private repo.
- **[docs](https://github.com/vanguardmod/docs)** — the VanguardMod manual (server admins, cvars, commands, WolfGuard), released as PDF/HTML.
- **[server-tools](https://github.com/vanguardmod/server-tools)** — tools for server operators, starting with the config-builder (GUI + CLI to generate and validate `server.cfg`).
- **[media](https://github.com/vanguardmod/media)** — screenshots and media of VanguardMod (hitboxes, fun modes, menus, config-builder), used by the manual and the website.

## Architecture

The mod is fully open source. It only **collects neutral signals** (aim, shots, hits, input timing, integrity checks) and **enforces verdicts** (kick, ban message with a `WG-XXXX-XXXX` ban id). The **judging** happens in WolfGuard, a separate closed service: clear-cut cases directly on the game server, statistical aim/trigger/wallhack analysis only in the vanguardmod.com backend — so the detection rules never leave our servers.

Which judging mode a server uses is set centrally and delivered as a signed policy; a server running a modified build simply loses its "WolfGuard protected" status, its place in the official server list and its say in the shared ban list. Bans follow one five-tier model everywhere: observed → flagged → kick → temp ban → global ban.

This means anyone can build, audit and run VanguardMod independently — but the WolfGuard ecosystem remains exclusive to verified servers participating in the ban-sharing network.

## Project status

**Phase 1 — Playable mod & anti-cheat groundwork** (we are here)

The foundation is done: build and release pipeline (Linux + Windows, pk3), Cup/Fun mode, manual, config-builder and the website with ban list and appeals. Now WolfGuard phase 1 is being built. Public alpha is targeted for Q4 2026, public beta with WolfGuard in 2027.

See the full roadmap in the [docs repo](https://github.com/vanguardmod/docs).

## Get involved

We’re looking for trusted developers, especially with experience in:

- ETLegacy SDK / mod development (C)
- Network programming, antilag, prediction
- UI/UX for in-game interfaces
- Anti-cheat / heuristic detection / ML
- Laravel / Filament for the website

Reach out on [Discord](https://discord.gg/umnM8wVrth) or open a discussion on any of our public repos.

## Contributing / Mitmachen

**English:** Bug reports, ideas and pull requests are welcome in every
public repository. Everyone follows our
[Code of Conduct](https://github.com/vanguardmod/.github/blob/main/CODE_OF_CONDUCT.md)
([Deutsch](https://github.com/vanguardmod/.github/blob/main/translations/CODE_OF_CONDUCT.de.md)). Start with the
[contributing guide](https://github.com/vanguardmod/.github/blob/main/CONTRIBUTING.md)
(workflow, Conventional Commits, comments, changelog, English + German);
each repository's `CONTRIBUTING.md` adds its build and test steps, and
its `CHANGELOG.md` shows what changed. **Security problems and
WolfGuard / anti-cheat bypasses: report them privately, never in a
public issue** — see [SECURITY.md](https://github.com/vanguardmod/.github/blob/main/SECURITY.md).

**Deutsch:** Bug-Reports, Ideen und Pull Requests sind in jedem
öffentlichen Repository willkommen. Alle halten sich an unseren
[Verhaltenskodex](https://github.com/vanguardmod/.github/blob/main/translations/CODE_OF_CONDUCT.de.md).
Fang mit dem
[Leitfaden zum Mitmachen](https://github.com/vanguardmod/.github/blob/main/CONTRIBUTING.de.md)
an (Ablauf, Conventional Commits, Kommentare, Changelog, Englisch +
Deutsch); die `CONTRIBUTING.de.md` jedes Repositorys ergänzt Build- und
Test-Schritte, seine `CHANGELOG.md` zeigt, was sich geändert hat.
**Sicherheitslücken und WolfGuard-/Anti-Cheat-Umgehungen bitte privat
melden, nie in einem öffentlichen Issue** — siehe
[SECURITY.md](https://github.com/vanguardmod/.github/blob/main/SECURITY.md).

## Principles

- **Competitive-first** — ESL/cup suitability is the core objective, not an afterthought
- **Community-friendly** — Pub servers get fun modes, cosmetics, and QoL
- **Transparent (mod)** — Public repository, auditable, GPL-3.0
- **Closed-source (WolfGuard)** — Detection logic must be private; otherwise, cheaters can train against it
- **Federated** — Server owners can use VanguardMod without WolfGuard
- **Exclusive (WolfGuard)** — WolfGuard is VanguardMod's unique selling point; it's not available for other mods

-----

**vanguardmod.com** · Built with ❤️ for the ET community
