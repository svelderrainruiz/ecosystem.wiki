# INST-REQ-116

## Requirement

The filing kit shall check out each plugins copy (IE and AF) at the commit pinned in `filing/pins.json`, leaving a copy with local changes (untracked files included) or another origin untouched, and repairing a copy that has no index (a clone whose first checkout failed, timed out or was killed) by first verifying that its origin is the pinned URL, then deleting it only after it passes the admin-only check and never through a reparse point, and cloning it again, recording `repair-failed` with a path-free reason when the delete fails; it shall refuse to run when `%ProgramData%` is a reparse point or not trusted-owned, logging the reason (`base-reparse-point`, `base-owner` and so on), create each missing folder from there to its ProgramData folder with a protected admin-only allowlist in the call that creates it, refuse to run when a folder on that chain is not admin-only or the ProgramData folder's allowlist is not protected, never re-permissioning an existing folder; it shall make `receipts`, `sbom`, `plugins` and `downloads` the same way (owner Administrators, inheritance off, and an `OWNER RIGHTS` entry, read and execute, that everything below inherits, so that whoever owns a folder or file below the root cannot re-permission it: ecosystem#120), refusing an existing one whose entries are inherited with the reason `inherited`, and run Git on an existing copy only when its Git metadata is its own `.git` folder (no `.git` file, no `commondir`) and the whole copy, worktree and `.git`, is admin-only; it shall read what is at a copy's path and at `receipts`, `sbom`, `plugins` and `downloads` without following any link, refuse a link or other reparse point at a copy's path as `untrusted-reparse-point` without looking behind it, look below an existing copy (its `.git`, `commondir` or `index`) only after the whole copy has passed the admin-only check, and stop the run with exit 3, logging `not-a-folder` or `reparse-point`, when a file or a link is in place of `receipts`, `sbom` or `plugins` (`downloads` is checked only by [[INST-REQ-117]]'s admin-only check, which logs a file or a file symbolic link there as `error`, and a folder link or junction as `reparse-point`); every Git call shall run without inherited `GIT_*`, `GCM_*`, `SSH_ASKPASS` or `SSLKEYLOGFILE` variables, with an empty `GIT_ASKPASS`, and without global configuration, hooks, fsmonitor or clone templates; an existing output file that is not admin-only shall be replaced, without being read, even when its content is unchanged.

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
