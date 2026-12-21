# The QA post draft

Loaded from `cutting-a-test-build` → `SKILL.md` step 5 (the post) and step 4 (the stand-status line).
The post goes to `#team-events-ru`, in Russian, because that is the team's channel for process on the test environment. The agent writes a draft and
hands it to Artem in chat; Artem edits and sends it. The agent never posts it.

If the host workspace has a skill for writing in Artem's voice, follow it for the wording. Either way:
short sentences, no filler, no long dashes.

## Parts, in this order

1. **The version and the stand.** One line: build `2.<stage>.<build>` is on the test stand (name the
   hosts QA uses), from when.
2. **What to check.** The `ENG` issues this build carries that are now in `QA`, one line each:
   `ENG-N`, what changed in plain words, the `FEAT-N` it relates to. Group by feature when several
   issues touch one. A change whose PR names no `ENG` issue still goes here, under its feature: what
   changed in plain words, from the PR, and the `FEAT-N`. A feature that is already `Released` and
   changed in this build is named so QA looks at it again.
3. **Features to look at again** (if any): features that were `QA failed`, whose fix this build
   carries, and that the skill has just moved back to `Ready for QA` (`procedure.md` § 5). Name them
   so QA rechecks them.
4. **Newly opened features** (if test's set in `release.json` changed since the last build): `FEAT-N` and its
   title, now `Ready for QA` (`procedure.md` § 5), where it shows (the console screen, the agent, the
   public page), and one line on where to look closely: the ways in that no end-to-end scenario
   covers (`procedure.md` § 1). No steps and no checklist.
5. **Known problems**: what is broken on this build and already filed, with its `ENG-N`, so QA does
   not file it again.
6. **The ask**: name the version in every bug report and comment about this build.

Leave out: commit hashes, image digests, workflow names, scenario counts. They are in the manifest for
whoever needs them.

## Example skeleton

```
Новая сборка на тестовом стенде: 2.2.4 (admin-test, mcp-test), с 14:20.

Что проверить:
- ENG-231: <что изменилось> (FEAT-3)
- ENG-235: <что изменилось> (FEAT-167)

Впервые открыто:
- FEAT-90, <название>: <где смотреть>. Особенно <путь без сквозного сценария>.

Известные проблемы: ENG-240 <коротко>, уже в работе.

В баг-репортах по этой сборке указывайте версию 2.2.4.
```

## Stand status

When a red build left test mixed (`procedure.md` § 4, "Which families moved"), draft one short line
for Artem, in Russian, for the same channel: which build each part of the stand runs now, that the
build did not finish, and what that means for checks in progress. No cause, no job names. Artem
decides whether and when to send it. It is drafted only after a red build, never before a dispatch.

```
На тестовом стенде сейчас смешанная версия: Core на 2.2.2, остальное на 2.2.1. Сборка 2.2.2 не
завершилась, следующая будет 2.2.3. Если проверяете сейчас: серверная часть уже новая, а
версия в интерфейсе ещё 2.2.1.
```
