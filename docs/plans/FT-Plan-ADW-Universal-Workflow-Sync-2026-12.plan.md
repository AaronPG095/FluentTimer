---
title: Plan - Feature: ADW Universal Workflow Sync
ticket: https://app.notion.com/p/FT-Plan-Feature-ADW-Universal-Workflow-Sync-43d0b9c6786f816c8efdf677a479ebd7
status: planned
priority: 
state: 
due: 
appetite: 
version: 
impact: 
dependsOn: 
devTicketKey: FT:FT-Plan-ADW-Universal-Workflow-Sync-2026-12
agent: Gemini
---
# ADW Universal Workflow Sync



## Summary

Sync universal ADW workflow files from `AI-Dev-Workflow` @ `4edeab1` so this repository stays aligned with the canonical workflow and zero vendored drift remains.

## Context

Synced files in `FluentTimer`:
- `D .agents/skills/dev-workflow/SKILL.md`
- `D .claude/skills/dev-workflow/SKILL.md`

## Open questions

None

## Acceptance criteria

- [ ] AC1: Managed universal workflow files match AI-Dev-Workflow @ 4edeab1 with sync.mjs --universal --check exit 0 and doctor --compact clean.

## Steps

- [ ] Apply universal workflow sync from AI-Dev-Workflow @ 4edeab1 and verify with sync.mjs --universal --check and doctor --compact (AC1)
- [ ] Complete independent review --codex, check, and merge (AC1)

## Risks

Minimal risk: workflow-only sync preserving local configuration and application code.

## Out of scope

Application code changes or unrelated repository edits.

## Notes

> User approval (2026-12-21): "A" + "Commit merge do any remaining stuff that needs to be done there"

## Progress log

<!-- One line per session/review, added with `ticket.mjs log` or `ticket.mjs review` -->
