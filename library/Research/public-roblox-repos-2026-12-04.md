# Public Roblox repos and skills: what could help Clean a Cat (2026-12-04)

This was one quick pass on 2026-12-04, using GitHub search and reading each repo's README. No code was run or copied. Everything here is information only. Before installing anything, read it in full, and audit it the way we audit Creator Store models (rule 7).

Verdicts: **adopt** (take as is), **adapt** (take the idea, fit it to our rules), **skip**.

## Agent skills and Claude Code setups
| Source | What it is | How it applies to us | Verdict |
|---|---|---|---|
| [MSayib/roblox-dev-skill](https://github.com/MSayib/roblox-dev-skill) | A Roblox and Luau knowledge skill: a router SKILL.md plus 14 reference files, verified against Studio 0.748 (2026-11-23) | Our `.claude/skills/roblox-dev-skill` already matches this version. It is updated weekly. | **Adopt, keep updated.** Check monthly for a newer verified version and copy it in through a small PR. |
| [EL4CTEO/roblox-skills](https://github.com/EL4CTEO/roblox-skills) | 23 small skills (networking, security, data stores, monetization, analytics and live-ops, Open Cloud, code review). CI type-checks every example and flags deprecated APIs weekly. | Its `roblox-analytics-liveops` and `roblox-code-review` cover ground we only cover in our own review notes. Its "CI type-checks the skill examples" idea would stop our skills going stale. | **Adapt.** Read those two skills and fold anything new into `luau-reviewer` and the growth analytics plan. Don't install all 23, because they overlap ours. |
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
1. Read `roblox-analytics-liveops` and `roblox-code-review` from EL4CTEO/roblox-skills, and propose additions to our skills in one PR.
2. Ask Derek about a one-week trial of the Chrrxs Studio MCP on the PC for Sync-Agent (multi-client tests and scene cost).
3. Borrow the map playability checks for issue 1768 and for the walker.
4. Add a monthly check for a newer verified `roblox-dev-skill`.

## Open questions for Derek
- Is it OK to trial a community Studio MCP on the PC, on the dev place only? (Derek, 2026-12-04: he will decide in the new project.)
- Should we pull in more outside skills at all, or keep our own set lean? (Recommendation: keep it lean, and only adapt ideas.)
