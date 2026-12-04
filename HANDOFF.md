# Clean a Cat: handoff for a new project (2026-12-04)

Start here when a new Claude project is attached to **derekburnz/Clean-a-Cat** (the game) and **derekburnz/Clean-a-Cat-Library** (this repo), and Derek says "go through the README". The old project was deleted after this file was written, and nothing from it survives except what is in these two repos.

The repos are public. Never put a secret, key, token, email, player name, sales number or thread id in either of them.

## 1. Set up the new project (coordinator, first hour)
1. **Project instructions.** Ask Derek to paste the whole of `memory/project-instructions.md` into the new project's settings. It is a word-for-word copy of the old ones, checked on 2026-12-04. Two lines in it are out of date. It names `library/Setup/3-working-rules.md`, which is now `library/Working-Rules.md`. It also lists a Planning-Agent, which no longer exists. Offer Derek those two fixes when he pastes it.
2. **Project memory.** Seed it from `memory/project-memory.md` (the live key-facts page, word for word as of 2026-12-04 16:43 UTC). Add the topic files from `memory/` that are still current: the ones dated 2026-12-01 or later, plus `feedback-no-engagement-questions.md`, `no-events-before-launch.md`, `creampuff-group-brand.md` and `customers-floating-parts.md`. `memory/README.md` lists every topic file.
3. **Threads.** There are 7 role threads: Gameplay-Engineer, Design-Agent, Review-QA-Agent, Motion-FX-Agent, Model-Agent, Growth-Agent and Sync-Agent. Derek's top rule 1 is no new threads without his own words, so ask him once, in plain text, for the go-ahead to start all 7. Each thread's first message:
   > You are <Role> for Clean a Cat. Read, in derekburnz/Clean-a-Cat-Library: HANDOFF.md, library/Working-Rules.md, library/Roster.md, library/<Role>/<Role Name>.md and library/<Role>/handoff.md. Then read the game repo's CLAUDE.md and pick up your open claims.
4. **Remote Control.** Sync-Agent needs Remote Control on Derek's PC, DESKTOP-DFOGFG7, folder `C:\Users\Derek\Downloads`. Derek approves it once in the new project.
5. **Not attached by default:** derekburnz/Roblox-Asset-Library, derekburnz/Roblox-Game-Template and derekburnz/Cat-Cafe. Ask Derek to attach any that a task needs. The project instructions say to check the asset library before making new models, UI or sounds, so it is worth attaching.
6. **GitHub from cloud threads:** use `gh api` REST only. GraphQL, `gh pr` and `gh issue` are refused, and the GitHub MCP tools are retired. Cloud threads can't delete branches. GitHub login 2573351 is not a collaborator, so never assign it or request its review.

## 2. Where everything is
| What | Where |
|---|---|
| Studio rules, code layout, publish flow | game repo `CLAUDE.md` (its Read first points here, PR 1688), `.claude/skills/`, `docs/decisions.md` |
| Design | game repo `docs/design/clean-a-cat/gdd.md` |
| Working rules for every thread | `library/Working-Rules.md` |
| Roster, models and lanes | `library/Roster.md` |
| Each role's file and handoff | `library/<Role>/<Role Name>.md`, `library/<Role>/handoff.md` |
| Coordinator's routing and priorities | `library/Coordinator/handoff.md` (its `Coordinator.md` is older: no Planning-Agent, no `library/Setup`) |
| Derek's standing calls, switches, Studio facts | `memory/project-memory.md` and `memory/*.md` |
| Go-live checklist | game repo `docs/growth/go-live-checklist.md` (Growth-Agent owns the keys) |
| Studio test queue | `library/Sync-Agent/studio-queue.md` |
| Unpushed work | `library/Gameplay-Engineer/wip-2026-12-04/`: patches and PR bodies, opened as PRs one at a time in this order: window re-fit (open as PR 1692), scrub wear 1691, Check-in tap (1604), board fade 1687, day pill and captions (1598). `handoff.md` there has the details. |

## 3. State on 2026-12-04
- **Stage:** BUILD. Launch is planned for around **2026-12-10**. No event or Christmas work until Derek says.
- **Roblox:**
  - Dev: Clean-a-Cat-Dev, universe 10778775478, place 111265803618777. Merges to main publish to dev by themselves, and new switches go on in dev with that publish.
  - Live: universe 10778773655, place 79301459457383. It gets a build only on Derek's own words.
  - Owner: the Roblox group Creampuff Games. Uploads must be group owned.
- **Merging:** PRs that passed Review-QA merge to dev without asking Derek. Nothing goes live without his OK.
- **Priorities, in order:**
  1. 1579 customers rebuilt the Cat Cafe way.
  2. 1595 counter cats.
  3. 1604 calm first minute and 1583 first-time finger: on in dev and passed in a new-save Studio check.
  4. 1598 and 1605 phone and wash-view polish.
  5. 1490 street triangle budget.
  6. Done 2026-12-04: guide quest panel (PR 1685), supply pictures (PR 1689), gold Take pill (PR 1690, switch takeTheme), scrub entry rub and readout (PR 1686).
  Parked: 1573, 1542 and 1437.
- **Waiting on Derek:**
  - 1236 Robux purchases and odds on dev (critical), and 1448 policy review (critical).
  - 1450 go-live dry run, 1451 returning player, 1442 funnel read.
  - 1490 which shapes to cut, and 1322 the helper's loaf (QA says good enough).
  - Tone down the cat stretch, which tips about 26°.
  - Allowing Roblox Studio screen control at the PC.
- **Open PRs at the move (2026-12-04 17:40 UTC):** 1692 window re-fit and 1693 go-live checklist key (both normal flow).
- **Studio results 2026-12-04** (on issues 1490, 1572, 1579, 1581, 1583, 1595, 1598, 1599, 1604, 1605, 1606 and 1648):
  - Passed: the crate list fits on a small phone, the Build list order, customers and counter cats look steady, and the Tools board post is gone.
  - Failed: a rub that starts beside the cat's face doesn't clean it (1606). The Lucky Day pill covered the Pets button; PR 1683 (1598) fixes it, merged 2026-12-04, and waits only on the small-phone Studio recheck. New-save checks in a local Rojo build passed: calm first minute, first-time finger (door and tub; tip jar not reached), intro camera and guide quest. Street triangles are still over budget with six plots (242k to 246k against 200k). Later the same day: the 1598 More tray recheck passed with no day event running, and the guide panel passed. A rub from beside the cat now starts a stroke, but a patch shows nothing until it pops (fix built: issue 1691, switches scrubWear and turnWait). Gameplay has the new findings: the Bow Day pill over the step title, the door camera behind the tools board, the 279-coin grand opening gift, the tip jar staying empty and a Check-in panel opening by itself.

## 4. How Derek works
- Derek writes short notes in the project chat and doesn't read threads. The coordinator turns each note into an issue (Design-Agent files it) and gives him the number back.
- Replies to him: answer first, brief and plain, with no emojis, no dashes, no Oxford commas and no decision cards. Give plain options with a pick. Use Eastern time, and explain a Roblox concept the first time it comes up.
- He tests in the published dev game, not in Studio. After a dev publish, post one line on what is new and tell him to rejoin on a new server.
- Little kids play the game, so everything must be understandable from pictures.
- The full list of his standing calls, with dates, is in `memory/project-memory.md`.

## 5. Known traps
- An open Studio window on the dev place blocks the dev publish (HTTP 409). Sync-Agent tells Gameplay before a run and closes Studio after.
- Studio reads its own switch store (`CleanACat_Flags_dev`). It follows dev after each publish, but compare the two before trusting a result.
- A new save in Studio either needs screen control (Test tab) or a local `rojo build` place, which runs on a mock store and starts fresh on every Play.
- Before every game push, run `bash games/clean-a-cat/tools/prepush.sh`. It must end with "Pre-push check passed".
- A decision card in the project chat can open a stray thread, so ask in plain text.
- Thread ids die with a project. Never write them into the repos or memory.
- More traps per role are in each role's file and handoff, and in the game repo `CLAUDE.md`.
