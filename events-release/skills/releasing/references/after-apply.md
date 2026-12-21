# After a green apply

Loaded from `releasing` → `SKILL.md` step 6. Only after the apply run is green: every family deployed,
the host checks passed, the release tag `prod/v<version>` pushed on Core and Surfaces (`v<version>`
alone is the test build).

## 1. `FEAT` features to `Released`

- The list is the scope from `gate.md`: the features that opened on prod with this version (in
  `opened` at the build, not `Released` before). A feature in `openedOnTest` stays where it is.
- **Removal due.** A feature keeps its marks in the code after it opens on prod, so it can be closed
  again by one line; they are deleted two prod releases later. After the moves, name to Artem every
  feature that was already in `opened` at the two previous `prod/v2.*` tags and still has a
  `mark("FEAT-N"` in Surfaces at this tag (`git grep` in a checkout at the tag), and every
  `CORE_SWITCH_*` line that has been `true` in `prod.env` for as long. Removing them is a PR in each
  repository, not this skill's.
- The whole scope moves right after the green apply (D-049 in the workspace): `Released` means on
  prod, not "invitations sent". A feature shipped under a known issue (not `QA passed`) moves too; the
  known issue in the release record says what was not checked. A `Public hosts` red only on a family
  that is `DEPLOY=off` counts as green here (`SKILL.md` step 5); that family's features are not in
  scope while it is off.
- Show Artem the list (`FEAT-N`, title, its current status), then, per feature:

```
mcp__linear-server__save_issue
  id: "FEAT-N"
  state: "Released"
```

- `Released` is the only write. No label, no mark, no `iteration` label, no description edit
  (`events-tracker-base` Invariant 6: marks are never set by hand). No comment unless Artem asks.
- No `ENG` status moves. 2.0 issues reached `Done` when QA checked them on test; a release does not
  touch them.
- Echo the result: which features moved, any that failed to move and why.

## 2. The team post draft

Where it goes:

- `#team-events-ru`, in Russian, for every release.
- `#team-events`, in English, only when the release is for people outside the team (Artem says so).
  When in doubt, draft only the first and ask.

What it says, in this order:

1. The version is on prod, and where (the public hosts by name).
2. What it brings, as features users can now use: one line per feature, in plain words, with `FEAT-N`
   in the Russian post only.
3. Known issues from the release record, one line each, without internal reasoning.
4. Anything people need to do (sign in again, a new address), only if there is something.

Leave out: images, commits, workflow runs, gate details.

Hand the draft to Artem in chat; he edits and sends it. If the host workspace has a skill for writing
in Artem's voice, follow it. No long dashes.
