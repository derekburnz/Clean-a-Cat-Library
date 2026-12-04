# Public Roblox repos and skills: what could help Clean a Cat (2026-12-04)

This was one quick pass on 2026-12-04, using GitHub search and reading each repo's README. No code was run or copied. Everything here is information only. Before installing anything, read it in full, and audit it the way we audit Creator Store models (rule 7).

Verdicts: **adopt** (take as is), **adapt** (take the idea, fit it to our rules), **skip**.

## Derek's priority: EL4CTEO/roblox-skills (go through this first in the new project)
[EL4CTEO/roblox-skills](https://github.com/EL4CTEO/roblox-skills) (MIT) is by the same author as the Blender skills our Model-Agent already uses (`blender-*`, which work well). It has 23 skills, checked against Studio 0.748, and CI type-checks their examples weekly. **We already copied 5 of them** into the game repo's `.claude/skills/` (listed in `THIRD_PARTY.md`): `roblox-testing`, `roblox-audio`, `roblox-characters-animation` (from commit a7538bc), and `roblox-ui`, `roblox-input` (cac3ce0). The read below is from each SKILL.md's description on 2026-12-04. A thread should read the full skill before copying it. Copy whole folders, log them in `THIRD_PARTY.md`, and never run its install scripts.

| Skill | Verdict | Helps | Adds to or replaces in ours |
|---|---|---|---|
| roblox-code-review | **Adopt** | Review-QA | A severity-ranked checklist with the 2026 deprecation map. It adds to `luau-reviewer` and `remote-security-checklist`, which have no deprecation map today. |
| roblox-analytics-liveops | **Adopt** | Growth, Gameplay | AnalyticsService funnels and onboarding events, ConfigService, timed events, daily rewards and season passes. It fills a gap: we have no analytics or live-ops skill, and issues 1736, 1772 and 1442 need one. |
| roblox-security | **Adopt** | Gameplay, Review-QA | NaN and spoofed-instance checks, ProximityPrompt abuse and economy duplication. It goes deeper than our `remote-security-checklist`, so keep ours as the short house checklist and point to this one. |
| roblox-data-stores | **Adapt** | Gameplay | ProfileStore session locking, migrations, MemoryStore and right-to-be-forgotten. It overlaps `roblox-dev-skill` references, so take the migration and right-to-be-forgotten parts for `SaveSchema` work. |
| roblox-monetization | **Adapt** | Gameplay, Growth | Idempotent ProcessReceipt, rewarded ads, regional pricing and PolicyService. Our `monetization-policy` keeps our own rules. Take the receipt and rewarded-ad parts for the store redo (1769). |
| roblox-performance | **Adopt** | Gameplay, Model, Sync | MicroProfiler, Scene Analysis, memory leaks and streaming. It fills a gap for phone lag and the street triangle budget (1490). |
| roblox-open-cloud | **Adapt** | Gameplay | Publishing, restarts, configs and webhooks. Check it against `merge-and-publish` and `tools/opencloud/`, and take only what is missing (configs and experiments, Luau execution). |
| roblox-npc-ai | **Adapt** | Gameplay, Motion-FX | Pathfinding, state machines and pooling many NPCs. It helps the customers (1579, 1723 and 1725), which we already rebuilt the Cat Cafe way, so use it as a reference only. |
| roblox-game-systems | **Adapt** | Design, Gameplay | Recipes for currency, XP, shops, daily rewards and pets. Useful patterns for 1760 (pet fusing) and 1772 (daily board). We have no copy. |
| roblox-world-building | **Adapt** | Model | Lighting, Atmosphere, Terrain, CSG and EditableMesh, for the town map (1768). Model-Agent's Blender skills cover the meshes. |
| roblox-text-chat | **Adopt when needed** | Gameplay | TextService filtering is mandatory for typed text. It is needed if the feedback station (1766) allows typing. |
| roblox-studio-mcp | **Adapt** | Sync | Studio MCP use. Compare it with our `studio-test-movement` and Sync handoff, and add only what's new (multi-client playtests). |
| roblox-tooling | **Skip mostly** | Gameplay | Rokit, Rojo, luau-lsp, StyLua and selene, which `prepush.sh` and `check.sh` already set up. Skim it for one-off fixes. |
| roblox-testing, roblox-audio, roblox-characters-animation, roblox-ui, roblox-input | **Already have** | various | We have them at older commits. Update them to its latest commit in one small PR. |
| roblox-luau, roblox-architecture, roblox-networking | **Skip** | n/a | Already covered by `roblox-dev-skill` and our `luau-conventions`. Two sources on the same topic would conflict. |
| roblox-physics | **Skip for now** | n/a | We have no physics gameplay. The carry and counter bugs are animation and welds, which `roblox-characters-animation` covers. |
| roblox-teleport-matchmaking | **Skip** | n/a | The game is one place, with no multiple places or matchmaking. |

### Also from EL4CTEO: fast-anything
[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) profiles an app and finds its few slowest functions. It has a coding agent rewrite only those in Rust, proves the rewrite returns the same results by replaying real recorded calls, then switches it in. It supports Python, JS/TS, Go, Java, C#, PHP, Ruby, C/C++, R and PowerShell.

**Verdict: skip for the game.** Our game code is Luau running inside Roblox, which can't load Rust or native code, and Luau isn't on its language list. Our own tools (`prepush.sh`, sync scripts, the Open Cloud workflows) aren't slow enough to need it.

**One idea worth adapting:** its "proof, not vibes" method. When Gameplay rewrites a slow Luau function for phone lag, record real inputs and outputs from a Studio Play run, replay them against the new version, and keep it switched off until every case matches. Hold back some cases the agent never saw. This fits our live switches (rule 16) and the `roblox-performance` skill above.

**All of EL4CTEO's other repos** (Studio MCP, DevForum MCP, shrink-anything, greenci and more) are listed with first verdicts in game repo issue #1775.

**Top picks, in order:** roblox-code-review, roblox-analytics-liveops, roblox-security, roblox-performance, then refresh the 5 we already have.

## Other agent skills and Claude Code setups
| Source | What it is | How it applies to us | Verdict |
|---|---|---|---|
| [MSayib/roblox-dev-skill](https://github.com/MSayib/roblox-dev-skill) | A Roblox and Luau knowledge skill: a router SKILL.md plus 14 reference files, verified against Studio 0.748 (2026-11-23) | Our `.claude/skills/roblox-dev-skill` already matches this version. It is updated weekly. | **Adopt, keep updated.** Check monthly for a newer verified version and copy it in through a small PR. |
| [EL4CTEO/roblox-skills](https://github.com/EL4CTEO/roblox-skills) (see the priority section above) | 23 small skills (networking, security, data stores, monetization, analytics and live-ops, Open Cloud, code review). CI type-checks every example and flags deprecated APIs weekly. | Its `roblox-analytics-liveops` and `roblox-code-review` cover ground we only cover in our own review notes. Its "CI type-checks the skill examples" idea would stop our skills going stale. | **Adapt.** Read those two skills and fold anything new into `luau-reviewer` and the growth analytics plan. Don't install all 23, because they overlap ours. |
| [brockmartin/roblox-game-skill](https://github.com/brockmartin/roblox-game-skill) | One big skill: a 121-line router with 16 reference files, including `sharp-edges.md` and `testing-patterns.md`, plus genre templates | The "sharp edges" idea matches our Known traps list. Last updated 2026-03, so it is older than ours. | **Skip installing.** At most, skim `sharp-edges.md` for traps we haven't hit yet. |
| [SyphoDev-yt/roblox-ai-skills](https://github.com/SyphoDev-yt/roblox-ai-skills) | A skill pack with an orchestrator. Its `roblox-map` proves a map is playable (reach, falls, sightlines), and its `roblox-ui` builds UI from a JSON spec to a PNG mockup and Luau. It also has a setup skill that writes a LOCAL.md per machine. | The map "prove it is playable" checks would help the town or street work (issue 1768) and our walker (`qaWalk.luau`). The per-machine LOCAL.md idea fits the PC setup, which we now keep in handoffs. It is built on Knit, which we don't use. | **Adapt** the map-proof checks and the LOCAL.md idea. **Skip** the code scaffold. |

## Studio connection (MCP)
| Source | What it is | How it applies to us | Verdict |
|---|---|---|---|
| [Roblox/studio-rust-mcp-server](https://github.com/Roblox/studio-rust-mcp-server) | Roblox's own Studio MCP server | We use Studio's built-in MCP already. Official and safest. | **Keep** as the default. |
| [Chrrxs/robloxstudio-mcp](https://github.com/Chrrxs/robloxstudio-mcp) | A community Studio MCP with live server and client Luau eval, multi-client playtests, runtime logs per peer, script and micro profiler captures, memory and scene-cost breakdowns, video capture, and asset insert that strips scripts | This targets our pain points directly: two-player tests without screen control, the triangle budget (scene analysis, issue 1490), phone lag, and safe Creator Store inserts (rule 7). | **Adapt, worth a trial.** On the PC only, with Derek's OK, on the dev place. Compare it with the built-in MCP for one week of Sync-Agent runs. |
| [boshyxd/robloxstudio-mcp](https://github.com/boshyxd/robloxstudio-mcp) | An older community Studio MCP | The Chrrxs one is newer and covers more. | **Skip.** |

## Project templates and frameworks
| Source | What it is | Verdict |
|---|---|---|
| [BrookenRecord/roblox-project-template](https://github.com/BrookenRecord/roblox-project-template) | Rojo, Darklua and Wally starter. Its guide isn't written, last updated 2024. | **Skip.** Our repo and Roblox-Game-Template are further along. |
| [Sleitnick/Knit](https://github.com/Sleitnick/Knit) | Well-known service and controller framework, unmaintained since 2024 | **Skip.** We already use our own Service and Controller modules (`luau-conventions`). |
| [ryanlua/templates](https://github.com/ryanlua/templates) | Dev Container templates for Rojo | **Skip for now.** Our cloud threads already run `prepush.sh` with rokit. |

## Warning: spam "template" repos
GitHub search is full of repos named "... Template 2026" or "... Forge 2026". Many of them were all pushed on 2026-12-04 with about 68 stars each, for example `felixscd/Roblox-Project-Foundation` and `Ankitsingh099/Roblox-Shop-Forge`. That pattern matches star-farmed repos that often carry malware in a release zip. **Never download or run anything from them.** Trust only repos with a real history, a known author, or an official Roblox owner.

## Suggested next steps (new project)
1. **First:** work through the EL4CTEO/roblox-skills section above. Copy in the four top picks and refresh the five we have, in one PR logged in `THIRD_PARTY.md`.
2. Ask Derek about a one-week trial of the Chrrxs Studio MCP on the PC for Sync-Agent (multi-client tests and scene cost).
3. Borrow the map playability checks for issue 1768 and for the walker.
4. Add a monthly check for a newer verified `roblox-dev-skill`.

## Open questions for Derek
- Is it OK to trial a community Studio MCP on the PC, on the dev place only? (Derek, 2026-12-04: he will decide in the new project.)
- Should we pull in more outside skills at all, or keep our own set lean? (Recommendation: keep it lean, and only adapt ideas.)
