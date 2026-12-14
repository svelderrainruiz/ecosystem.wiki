# INST-REQ-109

## Requirement

The filing kit shall run every external program it calls, and every download (all its attempts together, however slowly the data arrives, connecting, a proxy's reply to CONNECT, the TLS handshake and the response headers included), with a time limit, with no console input and with `VIPM_NONINTERACTIVE=1` in its environment, and shall start VIPM, Git and Node only from a machine location (Program Files, or a folder an HKLM key names), never from a PATH search. Program Files, the System folder (from which it starts PowerShell, msiexec and taskkill) and ProgramData shall be the folders Windows reports, never taken from an environment variable. The installer starts the Python bootstrap and `python -m filing setup` with no limit of its own, because each of them limits every program it starts and every download (the bootstrap ends a stalled Python installer with a taskkill that has its own limit), and nsExec's `/TIMEOUT` would limit only a silence (any output, even part of a line, starts it again) and end only the child it started, not that child's children. The helper's account-name lookup (`LookupAccountSidW`) is not an external program: it runs in the helper and, for a domain account, may wait as long as Windows' own network time-out. Resolving a server's name, the proxy's name included, is outside every download's time limit, and Windows bounds that lookup itself.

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
