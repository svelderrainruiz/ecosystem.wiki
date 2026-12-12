# INST-TC-007

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-007.
- **Level:** L1
- **Requirements:** 007, 008
- **Precondition:** No NSIS present
- **Steps:** Download zip; then tamper one byte; on a host that is not Windows, build with a host makensis that reports 3.09, 3.10, 3.11, 3.12 and no readable version (none, a failed run, or output that cannot be decoded)
- **Expected result:** Genuine zip is used; tampered zip is refused with a message; for `installer.exe` and the filing kit, 3.09, 3.10, 3.11 and an unreadable version are refused with `OutdatedTool`, naming the CVEs each has, and 3.12 is used; the concentrator kit uses the host makensis as it is
