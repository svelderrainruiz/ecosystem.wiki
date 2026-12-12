# INST-REQ-112

## Requirement

The filing kit shall record the LabVIEW activation as proven only when the LabVIEW CLI's RunVI operation runs the probe VI the kit installs (`filing\probe\activation-probe.vi`), while that VI still has the size and sha256 pinned in `filing/pins.json`, and, given 20 and 22, exits 0 and prints 42 as a complete number on a line of its own (not -42, 42e3 or a 42 inside other text). It shall call the CLI only when the `LabVIEW.ini` beside the target's `LabVIEW.exe` sets `server.tcp.enabled` to `True` (in any case) in its `[LabVIEW]` section and `server.tcp.port` (3363 when absent) to the pinned probe port, and otherwise record the probe `not-run` with `vi-server-tcp-off`, `vi-server-port-mismatch` or `labview-ini-unreadable`; it shall not edit `LabVIEW.ini`.

## Decision

D-F3, D-F5

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-067]]

## Status

specified
