# INST-REQ-007

## Requirement

The build script shall use the downloaded NSIS 3.13 portable zip only after its sha256 equals the recorded fingerprint. Where the zip's `makensis.exe` cannot run, it shall refuse a host `makensis` older than NSIS 3.12, or one whose version it cannot read, for an installer that runs elevated (`installer.exe`, the filing kit; ecosystem#152).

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
