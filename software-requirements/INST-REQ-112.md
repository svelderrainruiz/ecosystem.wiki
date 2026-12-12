# INST-REQ-112

## Requirement

The filing kit shall record the LabVIEW activation as proven only when the LabVIEW CLI's RunVI operation runs the probe VI the kit installs (`filing\probe\activation-probe.vi`), while that VI still has the size and sha256 pinned in `filing/pins.json`, and, given 20 and 22, exits 0 and prints 42 as a complete number on a line of its own (not -42, 42e3 or a 42 inside other text).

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
