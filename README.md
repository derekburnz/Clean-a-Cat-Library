# Clean a Cat library

The working library for Clean a Cat's Claude agent team. The game's code lives in derekburnz/Clean-a-Cat, which is the source of truth. This repo holds the team's rules, each role's files and handoffs, and a word for word copy of project memory.

This repo is public, so nothing private goes in it: no secrets, player names, user ids or sales numbers.

## Where things are
| Path | What |
|---|---|
| `library/Setup/` | The working rules every thread reads: `3-working-rules.md`, `4-library-and-sync.md` (the sync routine), `5-secrets-and-ids.md` (names only, never values), `owner-preferences.md`, `scheduled-tasks.md`, plus the coordinator guide and the thread roster. |
| `library/<Role>/` | Each role's starting file (`<Role Name>.md`), handoffs, and the work it keeps: renders, sheets, research. Roles: Coordinator, Gameplay-Engineer, Design-Agent, Model-Agent, Motion-FX-Agent, Growth-Agent, Review-QA-Agent, Sync-Agent. |
| `memory/` | A copy of project memory. The index is `memory/project-memory.md`, and the project instructions are in `memory/project-instructions.md`. |

## Removed on 2026-12-01
Derek asked to "clean up library organization after and delete old files/folders not needed like setup". Setup and planning are finished, so these were removed. They are still in git history if ever needed:
- `starter-game-repo/`, the template that the game repo was made from.
- `CHOICES.md`, the template's design notes.
- `library/Planning-Agent/`, the idea research and GDD drafts. The agreed design is `docs/design/clean-a-cat/gdd.md` in the game repo.
- `library/Setup/memory-seed/`, `library/Setup/setup-drafts-2026-11-23/` and `library/Setup/remake-threads-2026-11-26.md`, which were one-time setup material.

Older notes may still link to these paths. To read one, open the file at a commit before 2026-12-01.
