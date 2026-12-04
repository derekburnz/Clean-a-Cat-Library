# Clean a Cat: handoff for a new project (2026-12-04)

Start here when a new Claude project is attached to **derekburnz/Clean-a-Cat** (the game) and **derekburnz/Clean-a-Cat-Library** (this repo), and Derek says "go through the README". The old project was deleted after this file was written, and nothing from it survives except what is in these two repos.

The repos are public. Never put a secret, key, token, email, player name, sales number or thread id in either of them.

## 1. Set up the new project (always in this order)
Derek's standing setup order (2026-12-04). It applies to every new project.
1. **Project instructions and project memory.**
   - Ask Derek to paste the whole of `memory/project-instructions.md` into the new project's settings. It is the old project's text, with one deliberate change on 2026-12-04: the coordinator-chat rule (short bullets for an impatient reader) replaces "Lists only when asked". Two lines in it are out of date: `library/Setup/3-working-rules.md` is now `library/Working-Rules.md`, and the Planning-Agent no longer exists. Offer Derek those fixes.
   - Seed project memory from `memory/project-memory.md` plus the current topic files. `memory/README.md` lists them all.
2. **Start every role thread with its proper model and effort.** There are 7 threads: Gameplay-Engineer, Design-Agent, Review-QA-Agent, Motion-FX-Agent, Model-Agent, Growth-Agent and Sync-Agent. Take each thread's model and effort from the table in `library/Roster.md`. It is the single source, and each role file's **Model:** line matches it. Derek's top rule 1 is no new threads without his own words, so ask him once, in plain text, for the go-ahead to start all 7. Each thread's first message:
   > You are <Role> for Clean a Cat. Read, in derekburnz/Clean-a-Cat-Library: HANDOFF.md, library/Working-Rules.md, library/Roster.md, library/<Role>/<Role Name>.md and library/<Role>/handoff.md. Then read the game repo's CLAUDE.md and the skill files your role uses (`.claude/skills/*/SKILL.md`; your role file lists them), so you know which tools and skills to use and how. Then pick up your open claims.
3. **Each thread reads its skills** (step 2's first message covers this) and confirms in one line which skills and tools it will use.
4. **Delete the starter thread** that was created to run the setup, once the 7 threads are running.
5. **Tell Derek in the coordinator chat that setup is done,** in short bullets.

Also during setup:
- **Remote Control.** Sync-Agent needs Remote Control on Derek's PC, DESKTOP-DFOGFG7, folder `C:\Users\Derek\Downloads`. Derek approves it once.
- **Other repos are not attached by default:** derekburnz/Roblox-Asset-Library, derekburnz/Roblox-Game-Template and derekburnz/Cat-Cafe. Ask Derek to attach any that a task needs. Check the asset library before making new models, UI or sounds.
- **GitHub from cloud threads:** use `gh api` REST only. GraphQL, `gh pr` and `gh issue` are refused. Cloud threads can't delete branches. GitHub login 2573351 is not a collaborator, so never assign it or request its review.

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
| Tool picks page for Derek (16 outside skills and tools, recommended pick each; published at https://claude.ai/artifact/BdiUPiquLcD77hxLhCMQmz). Show it to him again in the new project and record his picks. If they work well, update the Roblox-Game-Template too (issue 1542) | `library/Research/tool-picks.html` |
| Ideas from public Roblox repos and skills (what to adopt, adapt or skip) | `library/Research/public-roblox-repos-2026-12-04.md` |
| Studio test queue | `library/Sync-Agent/studio-queue.md` |
| Unpushed work | `library/Gameplay-Engineer/wip-2026-12-04/`: patches and PR bodies. Still to open: `tip-line-fixes` (issues 1703 and 1705, plus tipTray), `board-fade-follow-up` and `switch-notes`. The other folders there have already merged. `library/Gameplay-Engineer/handoff.md` has the order and details. |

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
  6. Done 2026-12-04, all merged and on dev: guide quest panel (1685), scrub entry rub (1686), supply pictures (1689, 1697), gold Take pill (1690, takeTheme), window re-fit (1692, windowRefit), street triangle cuts (1695, 1699), scrub wear (1696, 1701, scrubWear and turnWait), wash tool pictures (1700, 1702, 1709), show-how hand (1707, handPicture, with the paw picture on its way through 1710 and 1712), Check-in on tap only (1708, checkinTap) and see-through boards (1711, boardFade).
  Parked: 1573, 1542 and 1437.
- **Waiting on Derek:**
  - 1236 Robux purchases and odds on dev (critical), and 1448 policy review (critical).
  - 1450 go-live dry run, 1451 returning player, 1442 funnel read.
  - 1490 which shapes to cut, and 1322 the helper's loaf (QA says good enough).
  - Tone down the cat stretch, which tips about 26°.
  - Allowing Roblox Studio screen control at the PC.
- **Open PRs at the move (2026-12-04 22:25 UTC):** none. Dev is at commit 60d701e, place version 607. The last merges were 1713 (the day line steps aside for the wash step line, and the More tray captions stand apart, issue 1598) and 1730 (the four wash tool pictures and the paw hand for the show-how hint). 1713 still needs a Studio check: at 667x375 with a day event running, "Settings" and "Supplies" read as two words and every tile fits; during a wash the day line sits below the step line and goes back up after; check the wash at desktop size too. The paw and the four tool pictures also need a check that they load on dev. Every thread has stopped with its handoff final.
- **New issues from Derek, not started:** he filed about 51 notes on the evening of 2026-12-04: issues 1714 to 1764, plus reopened 1578. Four came after Review-QA's list: 1761 (make the pet cards slightly shorter) and 1762 (move Equip Best near the top of the Pets window), both ui and able to share one PR with 1760; and 1763 (a helper-washed cat gets cleaner step by step, and cats sit centred in the tubs; gameplay, animation and bug); and 1764 (the floating "new bow" label becomes a brief NEW BOW pop-up; ui and animation). Review-QA's handoff (`library/Review-QA-Agent/handoff.md`, section 2a) lists them in a suggested order. Issues 1765 to 1776 came later the same evening: 1765 tutorial circles too big, 1766 feedback station, 1767 thank-you and what's new street board, 1768 Catch a Cat Cafe town map with 8 spas, 1769 store redo with codes inside, 1770 new cat ideas from Catch a Cat Cafe, 1771 Catch a Cat Cafe deep dive (parent, keep only what is truly good), 1772 daily treats board, 1773 empty spas with a "Waiting for owner" sign, 1774 cats off centre in the tubs (split from 1763), 1775 go through all of EL4CTEO's repos, and 1776 invite friends button with an obvious friend bonus.
- **Combined and split on 2026-12-04:** duplicates were closed into one issue each, with the text and checklist moved over: 1758 into 1742, 1740 into 1756, 1735 into 1736 and 1705 into 1703. 1774 was split out of 1763. Big issues got step-by-step checklists.
- **Growth reading:** video notes from 12 transcripts are in `library/Growth-Agent/video-notes-2026-12-04.md`, with 7 more videos listed as unread. Tool picks waiting on Derek: `library/Research/tool-picks.html`.
- **Dev state to know:** openingReplay is off in dev but on in the Studio switch store, so a Studio Play on Derek's save replays the opening. Hold it off on the Play server for other checks. The show-how hint is moving from a pale yellow emoji hand to a white paw picture with pink pads (1704). On a new save the small floating Starter Pack ad appears about 2 minutes in, once the first wash is done. That is as designed (calmStart), not a window opening by itself.
- **Studio results 2026-12-04** (on issues 1490, 1572, 1579, 1581, 1583, 1595, 1598, 1599, 1604, 1605, 1606 and 1648):
  - Passed: the crate list fits on a small phone, the Build list order, customers and counter cats look steady, and the Tools board post is gone.
  - Failed: a rub that starts beside the cat's face doesn't clean it (1606). The Lucky Day pill covered the Pets button; PR 1683 (1598) fixes it, merged 2026-12-04, and waits only on the small-phone Studio recheck. New-save checks in a local Rojo build passed: calm first minute, first-time finger (door and tub; tip jar not reached), intro camera and guide quest. Street triangles are still over budget with six plots (242k to 246k against 200k). Later the same day: the 1598 More tray recheck passed with no day event running, and the guide panel passed. A rub from beside the cat now starts a stroke, but a patch shows nothing until it pops (fix built: issue 1691, switches scrubWear and turnWait). Gameplay has the new findings: the Bow Day pill over the step title, the 279-coin grand opening gift and the tip jar staying empty. Evening Studio checks passed: scrub wear fade (1701), supply pictures (1697), Check-in on tap only on an old and a new save (1604), and see-through boards (1687). The one gap is the Bell's "ComeBack" billboard, which the board fade does not cover.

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
