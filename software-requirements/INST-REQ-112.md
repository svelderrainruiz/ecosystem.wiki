# INST-REQ-112

## Requirement

The filing kit shall record the LabVIEW activation as proven only when the LabVIEW CLI's RunVI operation runs the probe VI the kit installs (`filing\probe\activation-probe.vi`), while that VI still has the size and sha256 pinned in `filing/pins.json`, and, given 20 and 22, exits 0 and prints 42 as a complete number on a line of its own (not -42, 42e3 or a 42 inside other text). It shall call the CLI only when the `LabVIEW.ini` beside the target's `LabVIEW.exe` sets `server.tcp.enabled` to `True` (in any case) in its `[LabVIEW]` section and `server.tcp.port` (3363 when absent) to the pinned probe port, and otherwise record the probe `not-run` with `vi-server-tcp-off`, `vi-server-port-mismatch` or `labview-ini-unreadable`; it shall not edit `LabVIEW.ini`. Just before the call it shall record whether the target's `LabVIEW.exe`, matched by its full path, is running (`labviewWasRunning`, null when Windows does not list the processes), and after the call, whatever its outcome, and also when a call raised the helper's own error (a temporary folder or file that could not be made: the probe then records `failed` with `exit-code` and the receipt keeps the close), it shall close only a target LabVIEW that was not running before and is running after, with the CLI's `CloseLabVIEW` bounded by `labview.probe.closeTimeoutSeconds`, shall never end a process itself, and shall record `labviewClose` (`closed`, `close-failed`, `still-running`, `not-started-by-probe`, `not-running`, `process-list-failed` or `not-run`) without changing the probe's state. When the call fails with -350000 in its output, it shall make the same call exactly once more, bounded by what is left of `labview.probe.timeoutSeconds` so that both calls together stay within it, shall take the second call's outcome as the probe's, and shall record `retry` (`retried`, `no-time-left`, `not-needed` or `not-run`); it shall not edit `LabVIEWCLI.ini`.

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
