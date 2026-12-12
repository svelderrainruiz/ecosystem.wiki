# INST-TC-067

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-067.
- **Level:** L0, L3
- **Requirements:** 111, 112
- **Precondition:** `tests/test_filing.py` (`LabviewDetection`, `NsisScript`, `ProbeVi`); at L3, the operator's test VM with LabVIEW 2026 Q3 64-bit
- **Steps:** Detect from a fake registry with the 2026 Q3 key, without it, with another 26.0 release, with only a 32-bit key, with only the 2025 Q3 key and without `LabVIEW.exe`; run the probe with exit 0 and 42, a non-zero exit, a time-out, wrong answers (420, -42, 42e3, a 42 inside other text or only in stderr), with LabVIEW, the CLI or the VI missing, and with a VI whose size or sha256 differs from its pin; check that the installer puts the VI where the helper looks and that the shipped VI matches its pin; read the shipped VI's resources; at L3, run the kit
- **Expected result:** Only the 64-bit 26.3.x key with `LabVIEW.exe` is present; the serial, owner and organization values are not in the result; the probe runs only the kit's VI while it matches its pin, passes only on exit 0 with 42 as the last number-only line of its output, fails with `exit-code`, `timeout` or `wrong-answer`, and is `not-run` with a reason when a part is missing (`probe-vi-missing`) or the VI changed (`probe-vi-size-mismatch`, `probe-vi-sha256-mismatch`), which leaves `labview-activation-not-proven`; the shipped VI was saved by LabVIEW 2026 Q3 with its compiled code in the file, and its connector pane is the type RunVI opens it with (every terminal Recommended), so the CLI never fails it with LabVIEW error 1031; at L3 the receipt shows the probe `passed`
