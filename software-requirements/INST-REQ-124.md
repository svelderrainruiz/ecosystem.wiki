# INST-REQ-124

## Requirement

The filing kit shall start every child process (from the installer, the Python bootstrap and the helper; from the helper, every program it calls, taskkill included) with no variable whose name, compared without regard to case, starts with `COR_`, `CORECLR_`, `COMPLUS_`, `DOTNET_`, `PYTHON`, `GIT_`, `GCM_` or `OPENSSL_` or is `NODE_OPTIONS`, `SSH_ASKPASS` or `SSLKEYLOGFILE`, other than one the kit sets itself, and with `PSModulePath` either absent or set to Windows PowerShell's own module folder under the System folder Windows reports, which is what every Windows PowerShell child gets; every Windows PowerShell child is the 64-bit one.

## Decision

D-F1

## Priority

M

## Method

T

## Architecture

ARCH-16

## TestID

[[INST-TC-078]]

## Status

specified
