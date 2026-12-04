# Plan

- **Wrap finding**: the `CLAUDE.md` line citing "Luck gain applied by the
  system" says the module needs `game.CoC7.developLuck` but not why it does not
  copy the system's rules or read the card's dice itself. Proposed: add "rather
  than copying its rules or reading a card's internal dice data, which nothing
  keeps stable".

- **Migrate to hh-rules v0.34.0**, the next work started: move each
  diary-decision citation in `CLAUDE.md` (7) and
  `.claude/rules/hh-coc7-group-check-checks.md` (1) out of its sentence into one
  block-level HTML comment after its bullet or paragraph, at the left margin
  with a blank line before and after, each citation in the form it had, changing
  no other word. Checked by `.hh/shared/hh-drift` and
  `.hh/shared/hh-drift --carried` passing and each file's citation count the
  same before and after.

- **Review the existing docs.** Read `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`
  and `LICENSING.md` as a set against the `principles` rule: lines wrong or
  stale against the code, the plan or the diary; lines restating the code;
  history, dates or counts; what is not yet built; passages that belong where
  they load instead; repetition; and decisions without their citation.

## Later

- **A player rolling their own Luck improvement card**: not tried; only the
  Keeper's roll was. Settled by the operator, in 14.369 as Gamemaster
  (reloaded), Player and Player 2, pressing **Recover Luck Points** and rolling
  each card as its player, then Claude reading the cards back: who rolled each,
  `appliedDevelopment` set, and the card public. The question for the operator:
  whether to make that trial, or accept the Keeper's roll as enough.

- **A sanity card going public once its SAN roll is made**: a group check's
  sanity card for a player-owned investigator turning public once its SAN roll
  is made was not tried on CoC7 9.2.hh.1. The servers are now offered the fork's
  9.2.hh.4, and 14.369 runs a branch build matching it. The question for the
  operator, put before as C1 and not answered: whether a pass in 14.369 settles
  this, or it is rolled in a server world on the fork's latest release and seen
  to turn public there.
