---
title: Plan - Feature: Roll Out Proactive Planning Offer
ticket: https://app.notion.com/p/FT-Plan-Feature-Roll-Out-Proactive-Planning-Offer-4290b9c6786f81d7ab31d57db26535b4
status: shipped
priority: 
state: 
due: 
appetite: S
version: 
impact: none
dependsOn: 
devTicketKey: FT:FT-Plan-Roll-Out-Proactive-Planning-Offer-2026-12
agent: Codex
branch: codex/grill-offer-workflow-rollout
worktree: FluentTimer
reviewedBy: Codex
reviewVerdict: pass
reviewSession: 01a23178-0c2e-7131-bfb8-33c3fc72d1d9
baseBranch: main
reviewFingerprint: 41d3db1870a371d5b92e6d47d15ec49f31de37bce126cbc108b133b84bb77d0f
pr: https://github.com/AaronPG095/FluentTimer/pull/17
---

# Roll Out Proactive Planning Offer

## Summary

Roll out the proactive choice between one-at-a-time grilling, batch questions, or continuing. Retain the repository's existing Universal installation.

## Context

The approved fleet pin is 80854c2b4701c9045ac3fa6bc68194bd927e2597. FluentOverlay PR #54 validated the rollout and merged. The FluentTimer default branch still lacks the offer.

## Open questions

None.

## Acceptance criteria

- [x] AC1: The planning instructions offer the three choices before new-project approval and again for a consequential decision. The shared Universal CLI and workflow skill resolve to the pinned source. verified(cmd): Confirmed a one-line AGENTS diff and verified the installed Universal CLI and workflow skill links against the approved pin.
- [x] AC2: The tracker and repository behavior remain intact. The configured FluentTimer verification passes and the only workflow diff is the planning instruction. verified(test): FluentTimer core suite passed all 104 tests. Config blob matches main and Step 1 is the only workflow diff.

## Steps

- [x] Apply the pinned Universal planning instruction and compare the resulting diff and settings (AC1, AC2).
- [x] Run the configured tests and record verification (AC2).

## Risks

Review the workflow diff against the protected-baseline configuration and keep this rollout separate from product work.

## Out of scope

Product changes, tracker or install-mode changes, and unrelated workflow PRs.

## Notes

Aaron approved the fleet rollout on 2026-11-29 and asked us to continue this wave on 2026-12-01.

> Start with TokenHUD and FluentTimer. TokenHUD has no open workflow PR. FluentTimer already uses Universal mode, so it only needs the planning instructions refreshed and the shared skill verified.

## Progress log
- 2026-12-01 12:02 UTC, Codex (review: pass): Independent review confirmed the exact pinned Step 1, verified Universal links, and unchanged config. All 104 core tests passed. [reviewer: 01a23178-0c2e-7131-bfb8-33c3fc72d1d9]
- 2026-12-01 12:02 UTC, Codex (handoff): Done: Pinned instructions, local tests and independent review passed.; Next: Publish, validate against the default branch and merge.; Open: none; Tree: 2 dirty file(s)
