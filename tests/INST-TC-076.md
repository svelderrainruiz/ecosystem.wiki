# INST-TC-076

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-076.
- **Level:** L0, L2
- **Requirements:** 122
- **Precondition:** `tests/test_filing.py` (`Setup`); at L2, Windows Sandbox (no NI software, no VIPM)
- **Steps:** Run the setup with VIPM Community and no LabVIEW, then with no VIPM and an unproven activation; at L2, run the kit
- **Expected result:** Exit code 0; all three files are written and valid; `refusalReasons` is `vipm-not-pro, labview-absent`, then `vipm-absent, labview-activation-not-proven`; the probe is not run without LabVIEW
