# INST-REQ-117

## Requirement

The filing kit shall run a downloaded installer only from a folder that only administrators and SYSTEM can change, only after its size and sha256 equal its pin in `filing/pins.json` when it is downloaded and again immediately before it starts, and delete it afterwards. Each download shall go into a new folder of its own, deleted with the installer, so that two runs at once never share an installer file. That folder and the folder that holds them shall each get the kit's admin-only allowlist (owner Administrators, inheritance off) in the call that creates it, never the creator's default owner and permissions; an existing one that is not so shall be refused, never re-permissioned. Each download shall be written to a new file: whatever is at its path shall be removed first, and the download refused with `destination-not-removable` if it cannot be.

## Decision

D-F2

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-071]]

## Status

specified
