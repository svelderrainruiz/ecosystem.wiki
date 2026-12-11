# INST-REQ-109

## Requirement

The filing kit shall run every external program it calls, and every download (all its attempts together, however slowly the data arrives, connecting, a proxy's reply to CONNECT, the TLS handshake and the response headers included), with a time limit, with no console input and with `VIPM_NONINTERACTIVE=1` in its environment, and shall start VIPM, Git and Node only from a machine location (Program Files, or a folder an HKLM key names), never from a PATH search. Program Files, the System folder (from which it starts PowerShell, msiexec and taskkill) and ProgramData shall be the folders Windows reports, never taken from an environment variable.

## Decision

D-F3

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-065]]

## Status

specified
