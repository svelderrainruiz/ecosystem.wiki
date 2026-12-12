# INST-TC-007

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-007.
- **Level:** L1
- **Requirements:** 007, 008
- **Precondition:** No NSIS present
- **Steps:** Download zip; then tamper one byte; on a host that is not Windows, build with a host makensis that reports 3.09, 3.10, 3.11, 3.12 and no readable version (none, a failed run, output that cannot be decoded, text or a blank line before the `v`, no `v`, digits that are not ASCII, in a part or after it, a part of more than nine digits, or a hang); run `fetch`; build with `NSISDIR` and `NSISCONFDIR` set
- **Expected result:** Genuine zip is used; tampered zip is refused with a message; for `installer.exe` and the filing kit, 3.09, 3.10, 3.11 and an unreadable version are refused with `OutdatedTool`, naming the CVEs each has, a hang after the short version timeout, and 3.12 is used; a refusal quotes the first line read, or the start of the output when that line is blank; a digit after the version is a decimal digit of any script (Unicode Nd), so `v3.12²` reads as 3.12; the concentrator kit uses the host makensis as it is; `fetch` prints the zip's sha256 and, on a line of its own, which makensis compiles (the pinned zip's, or the host's with the version it reported); neither variable reaches the version read, the compile or the kits' runs, and on Windows the pinned makensis builds the same installer with `NSISDIR` at an older NSIS's data as without it
