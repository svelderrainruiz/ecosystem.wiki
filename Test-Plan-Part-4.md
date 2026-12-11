# Installer framework: test plan (part 4 of 4)

| Id | Level | Requirements | Precondition | Steps | Expected result |
|----|-------|--------------|--------------|-------|-----------------|
| [[INST-TC-076]] | L0, L2 | 122 | `tests/test_filing.py` (`Setup`); at L2, Windows Sandbox (no NI software, no VIPM) | Run the setup with VIPM Community and no LabVIEW, then with no VIPM and an unproven activation; at L2, run the kit | Exit code 0; all three files are written and valid; `refusalReasons` is `vipm-not-pro, labview-absent`, then `vipm-absent, labview-activation-not-proven`; the probe is not run without LabVIEW |
| [[INST-TC-077]] | L0, L2 | 123 | `tests/test_filing.py` (`Setup`, `Pins`); at L2, Windows Sandbox | List the files the setup writes; read the kit's sources; at L2, search the user profiles after the run | The setup writes exactly the receipt, `filing.json` and the inventory; no source opens `machine.cdx.json` or a VS Code `settings.json`; at L2 no `machine.cdx.json` exists and the user settings are unchanged |


Test case count: 77. Requirement numbers from 067 up are rows split out for the singular rule or added later by operator answers; their test cases are the ones named in [[Software-Requirements-Specification]].

---

Generated from [docs/installer-spec/test-plan.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/test-plan.md) on `main`. Edit the source in the repository, not this page.

