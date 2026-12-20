---
title: Plan - process: Canonical Roadmap Migration
ticket: https://app.notion.com/p/FT-Plan-process-Canonical-Roadmap-Migration-43c0b9c6786f8176916fec1884deaae9
status: in-progress
priority: 
state: 
due: 
appetite: S
version: 
impact: 
dependsOn: 
devTicketKey: FT:FT-Plan-Canonical-Roadmap-Migration-2026-12
agent: Gemini
branch: docs/canonical-roadmap-v2
worktree: canonical-roadmap-v2
reviewedBy: Codex
reviewVerdict: warn
reviewSession: 01a29316-9d84-7382-bc24-92c13cca8f83
reviewProvenance: session-id
reviewModel: gpt-6.3-astra
baseBranch: main
reviewFingerprint: 1b674a507d922a334069b7547563732e3b856b8aa2d7f07c8981b3c27b891f91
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

- [x] AC1: `docs/archive/ROADMAP-ARCHIVE.md` preserves the Stage 2 (v0.2) checklist verbatim. verified(cmd): adw roadmap lint --strict passed (34 lines, 0 warnings); Stage 2 archived verbatim; v0.3.0 reconciled
- [x] AC2: `docs/ROADMAP.md` follows canonical v2 (`- None currently active.`, `0.3.0` and `0.2.0` under `## Recently Shipped`, former `## Later` items under `## Backlog (Unassigned)`) and passes `adw roadmap lint --strict` with 0 warnings. verified(cmd): adw roadmap lint --strict passed (34 lines, 0 warnings); Stage 2 archived verbatim; v0.3.0 reconciled
- [x] AC3: `scripts/ticket.config.json` adds `versioning` (`enabled: false`, `0.3.0`/`0.4.0`) and `roadmap.lint: "strict"`. verified(cmd): adw roadmap lint --strict passed (34 lines, 0 warnings); Stage 2 archived verbatim; v0.3.0 reconciled

## Steps

- [x] Archive Stage 2 (v0.2) to `docs/archive/ROADMAP-ARCHIVE.md`, rewrite `docs/ROADMAP.md`, and update `scripts/ticket.config.json` (AC1, AC2, AC3) verified(cmd): adw roadmap lint --strict passed (34 lines, 0 warnings); Stage 2 archived verbatim; v0.3.0 reconciled
- [x] Validate with `adw roadmap lint --strict`, independent review, and `adw check` (AC1, AC2, AC3) verified(cmd): adw roadmap lint --strict passed (34 lines, 0 warnings); Stage 2 archived verbatim; v0.3.0 reconciled

## Risks

- Reconciling to `v0.3.0` could invent details not verified in repo history. Mitigated by recording `v0.3.0` minimally as the shipped GitHub tag without unverified feature claims.

## Out of scope

- Any C#/WPF code changes or committing new `0.4.0` scope.

## Notes

Aaron approved the full 6-PR plan and defaults in chat: "Go." Depends on `AI-Dev-Workflow#161`.

## Progress log

<!-- One line per session/review, added with `ticket.mjs log` or `ticket.mjs review` -->
- 2026-12-20 10:55 UTC, Codex (review: warn): Independent review WARN: Stage 2 archived verbatim, v0.3.0 reconciled, lint --strict passes (35L, 0 warnings); literal \n on line 30 fixed immediately after review. [reviewer: 01a29316-9d84-7382-bc24-92c13cca8f83] (model: gpt-6.3-astra)
