---
title: Plan - process: Canonical Roadmap Migration
ticket: https://app.notion.com/p/FT-Plan-process-Canonical-Roadmap-Migration-43c0b9c6786f8176916fec1884deaae9
status: planned
priority: 
state: 
due: 
appetite: S
version: 
impact: 
dependsOn: 
devTicketKey: FT:FT-Plan-Canonical-Roadmap-Migration-2026-12
agent: Gemini
---
# Canonical Roadmap Migration

## Summary

Migrate FluentTimer's `docs/ROADMAP.md` to the canonical v2 schema enforced by `AI-Dev-Workflow#161`, archive completed `Stage 2 (v0.2)` checklist details verbatim into `docs/archive/ROADMAP-ARCHIVE.md`, reconcile status with latest git tag `v0.3.0`, and add `versioning` (`enabled: false`, `0.3.0`/`0.4.0`) plus `roadmap.lint: "strict"` in `scripts/ticket.config.json`.

## Context

- Previous `docs/ROADMAP.md` used `## Stage 2 (v0.2)` / `## Later` while the repository's latest git tag is `v0.3.0`.
- Missing `versioning` block in `scripts/ticket.config.json`.

## Open questions

None

## Acceptance criteria

- [ ] AC1: `docs/archive/ROADMAP-ARCHIVE.md` preserves the Stage 2 (v0.2) checklist verbatim.
- [ ] AC2: `docs/ROADMAP.md` follows canonical v2 (`- None currently active.`, `0.3.0` and `0.2.0` under `## Recently Shipped`, former `## Later` items under `## Backlog (Unassigned)`) and passes `adw roadmap lint --strict` with 0 warnings.
- [ ] AC3: `scripts/ticket.config.json` adds `versioning` (`enabled: false`, `0.3.0`/`0.4.0`) and `roadmap.lint: "strict"`.

## Steps

- [ ] Archive Stage 2 (v0.2) to `docs/archive/ROADMAP-ARCHIVE.md`, rewrite `docs/ROADMAP.md`, and update `scripts/ticket.config.json` (AC1, AC2, AC3)
- [ ] Validate with `adw roadmap lint --strict`, independent review, and `adw check` (AC1, AC2, AC3)

## Risks

- Reconciling to `v0.3.0` could invent details not verified in repo history. Mitigated by recording `v0.3.0` minimally as the shipped GitHub tag without unverified feature claims.

## Out of scope

- Any C#/WPF code changes or committing new `0.4.0` scope.

## Notes

Aaron approved the full 6-PR plan and defaults in chat: "Go." Depends on `AI-Dev-Workflow#161`.

## Progress log

<!-- One line per session/review, added with `ticket.mjs log` or `ticket.mjs review` -->
