# INST-REQ-116

## Requirement

The filing kit shall check out each plugins copy (IE and AF) at the commit pinned in `filing/pins.json`, leaving a copy with local changes (untracked files included) or another origin untouched, and repairing a copy that has no index (a clone whose first checkout failed, timed out or was killed) by first verifying that its origin is the pinned URL, then deleting it only after it passes the admin-only check and never through a reparse point, and cloning it again, recording `repair-failed` with a path-free reason when the delete fails; it shall refuse to run when `%ProgramData%` is a reparse point or not trusted-owned, create each missing folder from there to its ProgramData folder with a protected admin-only allowlist in the call that creates it, refuse to run when a folder on that chain is not admin-only or the ProgramData folder's allowlist is not protected, never re-permissioning an existing folder, and run Git on an existing copy only when its Git metadata is its own `.git` folder (no `.git` file, no `commondir`) and the whole copy, worktree and `.git`, is admin-only; every Git call shall run without inherited `GIT_*`, `GCM_*`, `SSH_ASKPASS` or `SSLKEYLOGFILE` variables, with an empty `GIT_ASKPASS`, and without global configuration, hooks, fsmonitor or clone templates; an existing output file that is not admin-only shall be replaced, without being read, even when its content is unchanged.

## Decision

D-F2

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-070]]

## Status

specified
