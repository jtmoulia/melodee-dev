---
name: pr-flow
description: Landing Melodee changes upstream. Use when preparing branches and draft PRs for keremimo/melodee-sample (and ellic-core).
---

# PR flow

## Order

Core PR first, then refresh the sample's `core` pointer to the merge commit.
GitHub has no cross-repo deps — say the order in both bodies. Cut lines are
the promise: name the exact core SHA the sample side needs.

## Commits

Pre-PR branches are mutable: push early, amend + force-push if the build
complains. Carve mixed trees with the keep pattern: back up files to /tmp,
`checkout`, re-apply per commit, hand-split entangled hunks.

## Gate

Post drafts only after: host tests green, device ear-check, screenshots
attached (`docs/images/screens/` are `@2x` page previews, plain demo names).

## Credit

Melodee is Kerem M. Kilic (Ellic Studio). Keep his copyright/SPDX headers,
his name in README/About/release notes, and the origin line wherever a fork
describes where it comes from (AGENTS.md). Boot art (`boot_logo.cpp`,
`boot_backdrop.cpp`) is not AGPL — replace before any public fork release.
