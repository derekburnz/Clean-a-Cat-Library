# Gameplay-Engineer handoff

Written 2026-12-04, last updated about 17:35 UTC, for a new session that starts with no memory. Read `Gameplay Engineer.md` beside this file first (role, rules, traps), then this page (what is in flight today). Times are UTC. No secrets, thread ids or player names are in here, and none may be added: the repos are public.

## 1. What I am doing right now

Derek's top priority (2026-12-03) is the customer rework, issue 1579, which this thread leads with Motion-FX and Model-Agent. His rule for it: earlier fixes were only tested in code and did not hold up, so judge every result in the published dev game, not in code or Studio alone. Priority 2 is cats bugging out on the counter, issue 1595 (Motion-FX's claim).

Today's work is fixing what Sync-Agent's Studio run on dev build `3bdf1688` found.

### Open pull request
- None at 17:35; the window re-fit one is in its pre-push check and opens next.
- PR 1686 (the scrub entry step and the Studio readout) is on dev since 17:24. Sync-Agent's check: the press beside the cat is taken and rubs (pass), but two slides showed nothing and the third cleared three patches at once, and the cat turned away on each lift. That is issue 1691, built and queued (below).
- PR 1683 (the day line and the More tray) is on dev since 17:04 and passed Sync-Agent's recheck, except that no day event was running.

### Built and waiting for their turn (one pull request at a time on a thread branch)
Each is saved as patch files in `wip-2026-12-04/`, with its pull request text in `pr-body.md`. Apply with `git am` on a branch from the newest main, run `prepush.sh`, then open the pull request. If a pull request with the same title is already open or merged, that patch is done and can be deleted. Open them in this order:

1. **`window-refit/`**. New switch `windowRefit`: a window that is open when the screen changes size is fitted again. The UI gate cannot test it. It needs a Studio device-emulator check: open a window, change the device size, the window should be centred and on screen.
2. **`scrub-wear-1691/`** (closes issue 1691). Two new switches. `scrubWear`: a mud patch fades as it is rubbed, so every pass shows. `turnWait`: the cat does not turn away on a lift while mud the player can see is part rubbed.
3. **`checkin-tap-1604/`** (part of issue 1604). New switch `checkinTap`: the Check in card never opens by itself; the red "!" on its button says a day is waiting and a tap opens it. Design-Agent's call, 2026-12-04: "no menu opens by itself is the rule".
4. **`board-fade-1687/`** (closes issue 1687). New switch `boardFade`: the Tools board or builder board turns see-through when it stands between the camera and the player, so a new player at the door can see the door cat.
5. **`day-pill-over-wash-steps/`** (part of issue 1598, two commits). The day event's line also steps aside for the wash step line, which the Bow Day pill covered at desktop size during every wash. And the More tray's tiles stand far enough apart for their captions, measured: "Settings" and "Supplies" were 4 px apart on a phone. No new switch. New gate scene `HudWashDay`.

When each opens: message Review-QA with what changed, and send Growth every new switch key with its one line for the go-live checklist (`windowRefit`, `scrubWear`, `turnWait`, `checkinTap`, `boardFade`). After each publishes, send Sync-Agent its check from the pull request's test plan.

`scrub-entry-and-readout/` merged as PR 1686 and can be deleted.

### My claims, by issue number
| Issue | What | My part | State |
|---|---|---|---|
| 1579 | Customers rebuilt so they stay in one piece | Lead; server and client wiring | On dev. Sync's Studio run passed. Still missing: FigureWatch totals from the published dev game (see section 2). |
| 1604 | First minute: Starter Pack ad over step 1, cards opening by themselves | All | Points 2 to 4 on dev (`calmStart`, PR 1676). Passed on a new save in a local build (Sync, 16:55). The same look in the published dev game is left. |
| 1583 | Pointer on the first meeting of every step | The save's memory of met steps | On dev (`firstPointer`). Door and tub passed on a new save in a local build. The tip jar pointer needs the published dev game: the jar fills only from time away, so hire Jo, leave for a few minutes, join again. |
| 1581 | Guide quest | The chain in the save, the counting, the skip for old saves | Merged (PR 1678, `guideQuest` on in dev) and passed on a new save in a local build. Design-Agent's side panel is PR 1685. |
| 1691 | Scrub: a patch shows nothing until it pops, and the cat turns away from mud being rubbed | All | Built behind `scrubWear` and `turnWait`, waiting for its turn as a pull request. |
| 1687 | At the door the camera sits behind the Tools board | All | Built behind `boardFade`, waiting for its turn as a pull request. |
| 1605 | Wash view | The grey wall panel (the Tools board's back) | On dev. Not yet seen on dev: the bow on a cat with a head piece, the fourth tub's wall. |

Not mine: 1595 and 1322 (Motion-FX), 1490 (Model), 1448 (Design and Growth), 1437 (held by Sync-Agent; I released it 2026-12-03). Issue 1598 (phone overlaps) has no claim; PR 1683 covers one part of it.

### Merged today and on dev
PR 1676 `calmStart` (on in dev 07:50), PR 1678 `guideQuest` (08:11), PR 1681 `crateRowFit` and the UI gate's true font widths (08:46, closed issue 1599).

### Not yet verified in the dev game
The More tray fix; the scrub entry step; `windowRefit`; the day pill during a wash; `boardFade`; the tip jar pointer; the bow on a head-piece cat; the fourth tub's wall; helpers' level 4 top; FigureWatch totals. `calmStart`, `firstPointer` (door and tub), `introFollow` and `guideQuest` passed on a new save in a local Rojo build of the same code, which is not the published dev game.

### Known and not done
- When More is opened during the opening, the "1/3 Open the box" tip covers the tray's top row (taps go through). Sync-Agent, issue 1598. The tip line is tutorial UI, so a fix needs its own off switch. Low priority.
- Sync-Agent could not check the tray against a live day event: none was running and there is no Studio hook to start one.

## 2. What waits on Derek
1. **A few minutes in the published dev game standing near a spa door while customers come and go.** That fills the FigureWatch totals, which are the only evidence about customers from the real game rather than Studio. Asked 2026-12-04 08:47. Afterwards run the `watch` workflow (input `days`) and read the totals on issue 1579.
2. **His go-ahead, in his own words, for anything on live:** a live publish, a live switch, a live restart. Nothing of mine is waiting to go live today; the go-live list is Growth-Agent's `docs/growth/go-live-checklist.md`.
3. Nothing else. His standing words cover the rest: go with recommendations, finish issues and PRs and post them to dev, reviewed PRs merge to dev without asking.

## 3. Next 3 steps
1. Confirm the dev publish for PR 1683 really uploaded (section 4) and tell Sync-Agent the More tray check. When PR 1686 merges, do the same for it, then open the parked changes in order, one at a time.
2. Fix what Sync-Agent's checks on dev find. Each first-session fix needs its own off switch (rule 16, no exception).
3. Read FigureWatch with the `watch` workflow once someone has stood at a spa door on dev, post the totals on 1579 and decide with Motion-FX and Model-Agent whether the customer rework is done. Also pass Sync's note to Motion-FX for 1595: one counter cat jumped 2.31 studs once as a customer arrived, which looks like a spawn snap.

## 4. Traps for this role today
These add to section 5 of `Gameplay Engineer.md`.

**Switches**
- A new switch turns itself on in dev when the pull request's publish lands (since PR 1458). Do not run `flags.yml` to turn a new switch on. Read the publish run's last job, "Turn new switches on in dev", for "Turned on" or "No new".
- The same job also turns the switch on in the Studio store (`CleanACat_Flags_dev`). Studio playtests read that store, not dev's (`CleanACat_Flags`). Compare the two before trusting a Studio result.
- A switch that must stay off on dev gets a line in `games/clean-a-cat/tools/opencloud/dev-switch-hold.txt` in the same pull request.
- All A/B and split switches stay off (Derek, 2026-12-02). Never name a switch `split<Name>` or turn a split on without his word.
- Growth-Agent owns the go-live checklist. Send Growth each new switch key and its one line; do not edit the checklist.

**Publish**
- Merges to main publish to dev by themselves. A green publish run can be a skipped one: only trust a run whose "upload" job ran. Take the run created after the merge time.
- An open Studio window on the dev place blocks the publish (HTTP 409 "Server is busy"). Ask Sync-Agent to close Studio, then re-run.
- By hand, this thread alone runs `publish.yml`, `flags.yml`, `watch.yml`, `nightly.yml`, `restart-servers.yml` and the upload workflows, and only with dev or studio targets.
- Live: never, unless Derek says so in his own words. Then `publish.yml` with target `live`, `commit` set to the full sha he tested and `owner_go_ahead` set to his words. Do not start a live run to test the refusal or to read something.

**Restarts**
- Never restart servers unless Derek says so in his own words. A publish reaches new servers only, so on dev a tester rejoins to get the new build.

**Pull requests and review**
- One thread branch, so one open pull request at a time. Park the next change in a git worktree or as `git format-patch` files in this folder.
- Run `bash games/clean-a-cat/tools/prepush.sh` before every push and push only on "Pre-push check passed".
- Never reset or force-push the branch while its pull request is open. After a merge, start again from the newest main.
- GitHub from a cloud thread is `gh api` REST only (GraphQL is refused, so `gh pr` and `gh issue` fail). Auto-merge, ready-for-review and review threads are under `repos/<owner>/<repo>/pulls/<n>/ccr/`.
- Review-QA posts "Review-QA: PASS at <sha>" as a comment and arms auto-merge. A push after that needs the reviewer again.
- After a pull request opens: message Review-QA with what changed, Growth with any new switch, Design when a screen they built is touched.
- Never assign the pull request to, or request review from, GitHub login 2573351 (not a collaborator).

**Code**
- `ScrubController.luau` is close to Luau's 200 locals. Add state as fields on the module table or on the Visit, never a new top-level local.
- The UI gate measures text with each font's own widths since PR 1681. `pillfit` fails the gate in dev's switch state (`node uigate.mjs --devstate`) and is a warning at the default switches.
- A UI gate scene that needs a switch must turn it on in `tools/cloudcheck/uigate-scenes.luau`.

## 5. Files in this folder
- `Gameplay Engineer.md`: the role file. Start there.
- `handoff.md`: this page. It replaces `handoff-2026-11-28.md`, which can move to `archive/`.
- `wip-2026-12-04/`: the parked changes above.
- `tools/`: helper scripts this thread uses every day. Set `THREAD_BRANCH` to the thread's branch and `S` to a scratch folder first; they assume the game repo is at `/home/claude/Clean-a-Cat`.
  - `nextpr.sh WORKTREE`: moves the thread branch to the newest main, cherry-picks the worktree's commits (keeps both sides of a `LiveFlags.luau` conflict), runs `prepush.sh`. Only when no pull request of the thread is open.
  - `openpr.sh TITLE BODYFILE`: pushes, opens a draft pull request, marks it ready, prints the number.
  - `lsp.sh WORKTREE`: runs CI's luau-lsp and the test type check on a worktree.
  - `addflag.py <LiveFlags path> <key> '<description>'`: adds a switch in both lists.
  - `shot.js <svg>=<png>`: turns a UI gate SVG into a PNG to look at.
- `build-catalogue-2026-11-30.md`: the builds and upgrades catalogue as drafted for Derek, with why each number was chosen. Design-Agent's `tuning.md` holds the final numbers; keep this for the reasons.
- `portraits-2026-11-30-sha256.txt`, `uploads-2026-11-28/no-blush-8-ids.txt`: records of group uploads (asset ids and file hashes), kept so nobody uploads the same pictures twice.
- `wip-staffcarry-1138/`: old patches. That work merged as PR 1163 on 2026-11-28, so the folder can be dropped.
- `archive/`: older handoffs.
