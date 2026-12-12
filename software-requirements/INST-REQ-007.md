# INST-REQ-007

## Requirement

The build script shall use the downloaded NSIS 3.13 portable zip only after its sha256 equals the recorded fingerprint. Where the zip's `makensis.exe` cannot run, it shall refuse a host `makensis` older than NSIS 3.12, or one whose version it cannot read, for an installer that runs elevated (`installer.exe`, the filing kit; ecosystem#152). It shall read that version only from a first line that starts with `v` and ASCII digits, within a short timeout of its own, and say which makensis compiles; and it shall run makensis, the pinned one included, without `NSISDIR` and `NSISCONFDIR`, which would give it other stubs, plugins and `nsisconf.nsh` (ecosystem#162, #163).

## Decision

D-R4-5, D-B1

## Priority

M

## Method

T

## Architecture

ARCH-2

## TestID

[[INST-TC-007]]

## Status

specified
