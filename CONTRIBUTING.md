# Contributing to VanguardMod

**Deutsch:** [CONTRIBUTING.de.md](CONTRIBUTING.de.md)

Thanks for wanting to help! Everyone taking part follows our
[Code of Conduct](CODE_OF_CONDUCT.md). This is the organisation-wide guide. It
applies to every public VanguardMod repository; a repository that has
its own `CONTRIBUTING.md` adds build and test steps for that repository
on top of these rules.

| Repository | What | Repo guide |
|---|---|---|
| [vanguard](https://github.com/vanguardmod/vanguard) | the mod (C, ETLegacy SDK) | [CONTRIBUTING.md](https://github.com/vanguardmod/vanguard/blob/main/CONTRIBUTING.md) |
| [docs](https://github.com/vanguardmod/docs) | the manual (AsciiDoc, EN + DE) | [CONTRIBUTING.md](https://github.com/vanguardmod/docs/blob/main/CONTRIBUTING.md) |
| [server-tools](https://github.com/vanguardmod/server-tools) | config builder, server updater (Python) | [CONTRIBUTING.md](https://github.com/vanguardmod/server-tools/blob/main/CONTRIBUTING.md) |
| [media](https://github.com/vanguardmod/media) | screenshots for manual and website | [CONTRIBUTING.md](https://github.com/vanguardmod/media/blob/main/CONTRIBUTING.md) |

The website, the WolfGuard anti-cheat and the dev tooling are private
repositories; access is by invitation.

## Reporting bugs

- **Normal bugs and ideas:** open an issue in the repository the problem
  belongs to (crash or gameplay → `vanguard`, wrong text in the manual →
  `docs`, config builder → `server-tools`). The issue forms ask for the
  version, platform and steps; please fill them in, English or German.
  Not sure which repository? Use `vanguard`.
- **Security problems, WolfGuard / anti-cheat bypasses, ways to get
  around a ban: never in a public issue.** A public report hands the
  bypass to every cheater before it is fixed. Report it privately as
  described in [SECURITY.md](SECURITY.md).
- Never post IP addresses, GUIDs, passwords, rcon passwords or other
  people's personal data in an issue; cut them out of logs and
  screenshots.

## Workflow

1. For anything bigger than a small fix, open an issue first so we can
   agree on the approach.
2. Fork the repository (or, with write access, create a branch) from
   `main`. Branch names: `feat/<topic>`, `fix/<topic>`, `docs/<topic>`,
   `chore/<topic>`.
3. Make the change, **with tests where the repository has tests**, and
   run the repository's checks locally (see its `CONTRIBUTING.md`).
4. Open a pull request against `main`. Fill in the checklist of the
   pull request template. CI must be green before anything is merged.
5. A maintainer reviews and merges. Please do not force-push to a
   branch once review has started; push new commits instead.

## Rules every pull request follows

### Conventional Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):

    <type>(<optional scope>): <summary in the imperative, lowercase>

    <optional body: what changed and why>

Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`,
`chore`. Examples: `feat(admin): add !mute`,
`fix(config-builder): keep stdlib packages in the bundle`. One logical
change per commit.

### Comment everything

Every function, every non-obvious block and every config or data entry
you add or change gets a comment that explains **why** it exists and
what it interacts with, not only what it does. When behaviour changes,
update the comment in the same commit. Code inherited from upstream
ETLegacy keeps its style; comment your own additions to it. Skip pure
noise like `/* increment i */`.

### Changelog

Every repository keeps a changelog in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.
**Add a line under `[Unreleased]` with every change**, in the right
group (Added / Changed / Fixed / Removed / Security), written for the
people who use it. The mod (`vanguard`) keeps its changelog in
`docs/RELEASE_NOTES.md` under `## Unreleased`; the root `CHANGELOG.md`
there explains this. Releases turn `[Unreleased]` into the release
notes, so the line you write is what players and admins will read.

### English and German

Everything user-facing exists in **English and German**: manual pages,
config builder texts, website strings, README sections aimed at users.
English is the source of truth; a change to user-visible text updates
both languages in the same pull request. If you cannot write German,
say so in the pull request and a maintainer adds the translation before
merging. Code, comments and commit messages are English.

### Documentation

Update the README of the repository when your change affects what it
describes (features, build steps, status). Changes to cvars or commands
also need the manual in [docs](https://github.com/vanguardmod/docs).

### No secrets

Never commit passwords, rcon passwords, tokens, keys, `.env` files,
private server addresses or personal data, also not in tests, logs or
screenshots. If it happened anyway, tell a maintainer at once; deleting
the file in a later commit does not remove it from history.

## Licence of contributions

Code contributions to `vanguard`, `docs` and `server-tools` are made
under the repository's licence (GPL-3.0-or-later). The `media`
repository is not openly licensed; read its README before submitting
images.

## Questions

Ask on [Discord](https://discord.gg/umnM8wVrth) or in an issue.
