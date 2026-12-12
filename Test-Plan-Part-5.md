# Installer framework: test plan (part 5 of 5)

| Id | Level | Requirements | Precondition | Steps | Expected result |
|----|-------|--------------|--------------|-------|-----------------|
| [[INST-TC-078]] | L0, L2 | 124 | `tests/test_filing.py` (`ChildEnvironment`); at L2, the VMware VM or Windows Sandbox | Set every denied variable (some in lower or mixed case) and look-alikes (`CORX`, `MYPYTHON`, `NODE_OPTIONS_X`, `MY_OPENSSL_CONF`) in the helper's environment, then run the setup, both ACL scripts and a time-out's taskkill; on Windows, put a `Microsoft.PowerShell.Utility` module first in the inherited `PSModulePath` and run the real ACL check; compile a harness with `filing/nsis/environment.nsh` and run it with the same variables after a 5000-character value, plus a denied and a kept name of 2000 characters; read both scripts; at L2, run the kit with `COR_ENABLE_PROFILING=1` and a probe `COR_PROFILER_PATH` | No child gets a denied variable and every look-alike is kept; the ACL scripts and the installer's children get `PSModulePath` = the System folder's `WindowsPowerShell\v1.0\Modules`, other children none; the planted module never runs; the long value and the long kept name are kept whole and the long denied name is removed; `filing.nsi` cleans the environment before its first `nsExec`, with the same prefixes and names as `filing/run.py`, stops with exit code 5 when it cannot, and starts the bootstrap with WOW64 file system redirection off, so its PowerShell is the 64-bit one; at L2 neither the bootstrap nor the ACL scripts load the probe DLL |


Test case count: 78. Requirement numbers from 067 up are rows split out for the singular rule or added later by operator answers; their test cases are the ones named in [[Software-Requirements-Specification]].

---

Generated from [docs/installer-spec/test-plan.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/test-plan.md) on `main`. Edit the source in the repository, not this page.

