# INST-TC-067

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-067.
- **Level:** L0, L3
- **Requirements:** 111, 112
- **Precondition:** `tests/test_filing.py` (`LabviewDetection`); at L3, the operator's PC with LabVIEW 2025 Q3 64-bit
- **Steps:** Detect from a fake registry with the 2025 Q3 key, without it, with another 25.0 release, with only a 32-bit key and without `LabVIEW.exe`; run the probe with exit 0 and 42, a non-zero exit, a time-out, wrong answers (420, -42, 42e3, a 42 inside other text or only in stderr), and with LabVIEW, the CLI or the VI missing; at L3, run the kit
- **Expected result:** Only the 64-bit 25.3.x key with `LabVIEW.exe` is present; the serial, owner and organization values are not in the result; the probe passes only on exit 0 with 42 as the last number-only line of its output, fails with `exit-code`, `timeout` or `wrong-answer`, and is `not-run` with a reason when a part is missing; at L3 the receipt shows the probe's state
