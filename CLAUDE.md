# Group Checks for CoC7

Foundry VTT module `hh-coc7-group-check`: a Keeper dialog (Keeper's tools
button, Shift+G, or `game.modules.get('hh-coc7-group-check').api.groupCheck()`)
that sends one skill, characteristic, Luck or Sanity check to several
investigators. GPL-3.0-only, the CoC7 system's license, since the module copies
its code.

<!--
(diary decision 2026-11-16: the module's license)
-->

- `README.md` describes what the module does for users.
- `CONTRIBUTING.md` covers building, tests, project layout, CI and releasing.
  Read it before changing code or releasing.
- Passages about particular files are in this project's path-scoped rules, which
  load when a session reads one of those files:
  `.claude/rules/hh-coc7-group-check-localization.md`, the user-facing strings
  in all languages, which loads on the module's code and templates too, where
  strings are written; `.claude/rules/hh-coc7-group-check-checks.md`, the commit
  checks, CI and where the tests live.

<!--
(diary decision 2026-11-27: the localization rule loaded on code and templates)
(diary decision 2026-11-19: file-tied passages in path-scoped rules)
-->

## Repositories

- **This repo**: `ImproperSubset/hh-coc7-group-check`, public. `main` is what
  releases are cut from.
- **CoC7 system fork**: `ImproperSubset/CoC7-FoundryVTT`, local clone
  `~/git/CoC7-FoundryVTT` (remote `origin` is the fork, `upstream` is upstream).
  The module needs its `game.CoC7.sanCheck` and `game.CoC7.developLuck`. How the
  fork is versioned and released is in that clone's `.hh/docs/releases.md`; read
  it before changing the fork.

<!--
(diary decision 2026-11-16: Luck gain applied by the system)
-->

- **Upstream CoC7**: `Miskatonic-Investigative-Society/CoC7-FoundryVTT`. Read
  its source to learn how the system works. Never push to it, open pull
  requests, issues or comments on it, or fork it again without the user's
  explicit permission for that specific action.

## How to work here

- Match the CoC7 system: use its APIs, localization keys (`CoC7.*`, `CHARAC.*`,
  `SETTINGS.*`) and terminology, and check its source before assuming how it
  behaves, citing `file:line`.
- Support Foundry VTT 14 and CoC7 9.2 or later, with Sanity checks on the fork's
  9.2.hh.1 or later and Luck improvement on 9.2.hh.4 or later. Code kept only
  for an older Foundry release is marked with the system's
  `/* // FoundryVTT V<release> */` convention.

<!--
(diary decision 2026-11-16: narrow version support with Luck improvement)
-->

- Docs and comments state what is true now, with no mention of removed features;
  a comment is only for a constraint that stops a wrong edit. Spell it
  "license". Keep side discussions out of docs.
- Docs name the versions the module needs and where to get them, never what is
  inside a dependency or how it is built, branched or released. The fork's own
  maintenance lives in its clone's `CLAUDE.md` and `.hh/docs/`.
- An issue or request to another project, such as the fork, asks for the change
  and its tests, never for a release; it may say which version the module will
  require once a release carries the change.

<!--
(diary decision 2026-11-19: requests to other projects never ask for a release)
-->

- Before warning about a risk, trace it to the conditions under which it
  actually happens. If it can't be confirmed, say it's unconfirmed.
- This repo is public. Server, infrastructure and personal details never go in
  it; keep local notes in `CLAUDE.local.md`, which `.git/info/exclude` keeps out
  of git. Such a detail found in unpushed commits, diary entries included, is
  removed by rebuilding those commits before the push.

<!--
(diary decision 2026-11-16: unpushed details removed from history)
-->

- Commit as `ImproperSubset <1039371+ImproperSubset@users.noreply.github.com>`;
  GitHub rejects pushes containing the user's private email.

## Glossary

Terms used only in this project; shared terms are in the `glossary` rule.
