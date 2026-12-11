# Installer framework: test plan (part 4 of 4)

| Id | Level | Requirements | Precondition | Steps | Expected result |
|----|-------|--------------|--------------|-------|-----------------|
| [[INST-TC-076]] | L0, L2 | 122 | `tests/test_filing.py` (`Setup`); at L2, Windows Sandbox (no NI software, no VIPM) | Run the setup with VIPM Community and no LabVIEW, then with no VIPM and an unproven activation; at L2, run the kit | Exit code 0; all three files are written and valid; `refusalReasons` is `vipm-not-pro, labview-absent`, then `vipm-absent, labview-activation-not-proven`; the probe is not run without LabVIEW |
| [[INST-TC-077]] | L0, L2 | 123 | `tests/test_filing.py` (`Setup`, `Pins`); at L2, Windows Sandbox | List the files the setup writes; read the kit's sources; at L2, search the user profiles after the run | The setup writes exactly the receipt, `filing.json` and the inventory; no source opens `machine.cdx.json` or a VS Code `settings.json`; at L2 no `machine.cdx.json` exists and the user settings are unchanged |
| [[INST-TC-078]] | L0, L2 | 124 | `tests/test_filing.py` (`ChildEnvironment`); at L2, the VMware VM or Windows Sandbox | Set every denied variable (some in lower or mixed case) and look-alikes (`CORX`, `MYPYTHON`, `NODE_OPTIONS_X`, `MY_OPENSSL_CONF`) in the helper's environment, then run the setup, both ACL scripts and a time-out's taskkill; on Windows, put a `Microsoft.PowerShell.Utility` module first in the inherited `PSModulePath` and run the real ACL check; compile a harness with `filing/nsis/environment.nsh` and run it with the same variables after a 5000-character value, plus a denied and a kept name of 2000 characters; read both scripts; at L2, run the kit with `COR_ENABLE_PROFILING=1` and a probe `COR_PROFILER_PATH` | No child gets a denied variable and every look-alike is kept; the ACL scripts and the installer's children get `PSModulePath` = the System folder's `WindowsPowerShell\v1.0\Modules`, other children none; the planted module never runs; the long value and the long kept name are kept whole and the long denied name is removed; `filing.nsi` cleans the environment before its first `nsExec`, with the same prefixes and names as `filing/run.py`, stops with exit code 5 when it cannot, and starts the bootstrap with WOW64 file system redirection off, so its PowerShell is the 64-bit one; at L2 neither the bootstrap nor the ACL scripts load the probe DLL |


Test case count: 78. Requirement numbers from 067 up are rows split out for the singular rule or added later by operator answers; their test cases are the ones named in [[Software-Requirements-Specification]].

---

Generated from [docs/installer-spec/test-plan.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/test-plan.md) on `main`. Edit the source in the repository, not this page.

