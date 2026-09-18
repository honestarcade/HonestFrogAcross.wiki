# Frog Across

A landscape 2D Unity game (Unity 6000.5.10f1, URP 2D, Input System) — a frogger-style arcade game with 100 data-defined levels. Package `com.honestarcade.frogacross`.

## Project status

**v0.12.0 is on the Google Play internal track** (versionCode 113, shipped 2026-09-18 from `eef765d`).

| | |
|---|---|
| Shipped | M0 Infrastructure, M1 CI/CD, M5 Level Content — verified-closed |
| In flight | **M9 Gameplay & UI polish** — code verified twice, awaiting the owner's device pass |
| Queued | **M10 Cleanup & verification debt** — planned, not started |
| Verification debt | M2, M3, M4, M6 executed but not yet verified (owned by M10) |
| Remaining | M7 Release (Play listing, data-safety forms, 12 testers × 14 days), M11 Audit |

v0.12.0 exists to let the owner close M9's last three acceptance criteria, all of which read "owner confirms on device". Everything it fixes was found by playing the previous build on a phone — the level-time preview, the gator's ride zone, and the gator's missing warning.

A device round has now caught three defects that a full automated verification could not: one lived entirely in the pointer lifecycle, one was a requirements disagreement only the owner could settle, and one was a missing telegraph that no assertion would think to look for.

## Project invariants

Load-bearing constraints no story may breach without an explicit conversation:

1. **No ads, no tracking, no analytics, no network calls** — all player data stays on-device *(test-enforced)*
2. **Levels are pure data (JSON)** — adding a level requires zero code changes *(test-enforced)*
3. **Every game piece is a data-defined object type** *(honor-system, checked by audits)*
4. **Deterministic levels** — a level plays identically every run *(test-enforced)*

## Where things live

- **The plan** is GitHub Issues — epics → stories → subtasks, grouped into milestones. `/n8-stat` shows where things stand.
- **Decisions** are in `.n8/decisions.md` — every choice between alternatives, with the why and the issue number.
- **Verification records** are comments on the epics: what was actually exercised, with evidence, per acceptance criterion.
- Repo: https://github.com/honestarcade/HonestFrogAcross

*This page tracks status only. Architecture notes and documentation land here via `/n8-wiki`.*
