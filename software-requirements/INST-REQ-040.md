# INST-REQ-040

## Requirement

Before an update the installer shall copy the program folder and the service definition to a backup folder, stop the service, swap the files, start the service, run a health check and restore the backup if the check fails (health check: the service stays in the running state for a fixed time after start, the length fixed in the code slice, and, in the forge modes only, the runner also shows online at the forge).

## Decision

D-R5-3, D-R6-10

## Priority

M

## Method

T

## Architecture

ARCH-8

## TestID

[[INST-TC-035]]

## Status

specified
