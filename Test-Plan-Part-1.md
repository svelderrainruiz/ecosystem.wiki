# Installer framework: test plan (part 1 of 4)

Private until the operator publishes it. Test plan and cases in the manner of ISO/IEC/IEEE 29119-2 and 29119-3 (test process and test documentation), as listed in the repo-standards-review standards map; no clause number is cited. Requirements: [[Software-Requirements-Specification]]. Mapping: [[RTM]].


## 1. Levels

| Level | Where | Who runs it |
|-------|-------|-------------|
| L0 | Linux CI and a reader: file checks, inspection, schema and string checks, `tests/test_installer_spec.py` | Anyone, on every change |
| L1 | A GitHub-hosted Windows job (decided: D-R4-3) | CI, on every change |
| L2 | Our clean Windows 11 base from the VM programme (D-R4-3), restored to its snapshot before each case | The operator's agents, before each release |
| L3 | The operator's own PC (D-R4-7) | The operator, personally |
| L4 | An agent given only `docs/installer-spec/` (D-R2-5) | An agent, before each release |


## 2. What each environment can and cannot prove

Source: reviewer r3 verdict 4 (OBSERVED in GitHub's hosted-runner documentation as it cites; the rest INFERRED or UNVERIFIED as tagged).

| Environment | Can prove | Cannot prove |
|-------------|-----------|--------------|
| L1 hosted Windows (Server 2022 or 2025 image, administrator, UAC off) | Build, fingerprint checks, silent install, service create and remove, footprint, Server editions accepted (INFERRED) | UAC prompts, non-administrator behaviour, client editions, the NI container |
| L2 clean Windows 11 Pro base | Client edition, UAC and the elevation moment, snapshots and restore, time-zone variants, offline behaviour | Windows Server, Windows 10, containers (UNVERIFIED), real partner networks |
| L3 operator's own PC | Real security software, real proxy, the real forge registration, the data-boundary behaviour on a PC with customer data | Anything repeatable by others; it is a demonstration, not a regression test |
| L4 agent from the spec | That the spec is complete enough to rebuild the behaviour | That the behaviour is correct |
| L0 | Document and source consistency | Any runtime behaviour |

Windows 10, Windows Home and the other refused editions (Windows 11 Education, Windows Server 2019, Windows 11 Enterprise LTSC) cannot be run in any environment above (INFERRED); [[INST-TC-014]] therefore tests the edition gate with recorded edition values and not with a real PC (INFERRED design; the gate must read the edition from one replaceable source).


## 3. Common preconditions

- L1 and L2 start from a clean state: no previous installer folder, service or state file. L2 restores the snapshot.
- The test builds the installer from the commit under test with the pinned NSIS 3.13 zip. No secret appears in any test input; fake tokens are random strings made by the test.
- Network is blocked at L2 where a case says "offline".


## 4. Test cases

---

Generated from [docs/installer-spec/test-plan.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/test-plan.md) on `main`. Edit the source in the repository, not this page.

