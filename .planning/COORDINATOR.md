# Coordinator

Updated: 2026-12-27 00:16

## Milestone
- Milestone: v1 (the roadmap gives it no other name)
- Discuss with `--auto`: 2, 3, 4, 5, 6
- Owner takes part in discuss: 1
- Launching phases automatically when earlier ones complete: yes, with at most two phases running at once
- Retro action items: reviewed with the owner

## Child sessions
| Session | Work | Branch | Status | Handoff | Since |
|---|---|---|---|---|---|
| Phase 1: First Live Feed (phase-1) | `/gsd-autonomous --only 1 --interactive` | `claude/phase-01-first-live-feed-0711e5` | running | | 2026-12-27 00:16 |

## Waiting to land

## Clean-up skipped

## Waiting on the owner
- Deleting the renamed old repository, GirthquakeMag11/grabit-old. The coordinator's GitHub access can't delete repositories.

## Notes
- Dependency analysis, 2026-12-27: no change to "Depends on". Phases 2, 3, 4 and 6 need Phase 1; Phase 5 also needs Phase 2 for posts with several images. Phases 2 and 3 both work on the viewer, and Phases 4 and 6 both on feed settings; the one that lands second reconciles, as ROADMAP.md says.
