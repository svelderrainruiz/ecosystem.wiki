# INST-REQ-125

## Requirement

The filing kit shall install the pinned Git for Windows for all users when no `git.exe` is found in a machine location, after checking the installer against the version, size and sha256 in `filing\pins.json`, and shall start it with no prompt; when the install fails or Git is still not found afterwards, the kit shall make no plugins copy and end as it does without Git (exit code 3, reason `git-missing`), and the detection receipt shall record the step's final state as `ready` or `failed` with a reason. Git shall be started only from a machine location, never from PATH.

## Decision

D-F6

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-079]]

## Status

specified
