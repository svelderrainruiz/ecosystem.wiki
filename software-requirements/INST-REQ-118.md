# INST-REQ-118

## Requirement

The filing kit shall write `filing.json` with exactly the keys `schema` (`ecosystem-filing@1`), `pluginsCopies` (a non-empty list of the absolute paths of the copies that are at their pinned commits) and `labview` (`2026 Q3 64-bit`). When no copy is ready it shall neither write nor replace `filing.json`, leave an existing one as it is, record why in the detection receipt and exit non-zero.

## Decision

D-F3, D-F5

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-072]]

## Status

specified
