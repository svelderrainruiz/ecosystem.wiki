# Installer framework: slice plan (part 2 of 2)

### SL-7 Logs, time zone and data boundary

- ARCH: ARCH-10, ARCH-11, ARCH-12
- Requirements: [[INST-REQ-046]], [[INST-REQ-047]], [[INST-REQ-048]], [[INST-REQ-049]], [[INST-REQ-050]], [[INST-REQ-051]], [[INST-REQ-052]], [[INST-REQ-053]], [[INST-REQ-054]], [[INST-REQ-055]], [[INST-REQ-060]], [[INST-REQ-080]], [[INST-REQ-085]], [[INST-REQ-087]]
- Depends-on: SL-3
- Paths: installer/log.py, installer/diagnostics.py, installer/diag-allowlist.txt, installer/zones.json, installer/netpolicy.json, installer/nsis/log.nsh, tests/test_installer_logs.py, tests/test_installer_zone.py
- Host verification: allow-list diagnostics zip tested on a fake install folder (every excluded class planted and proven absent); display conversion tested across a daylight-saving change; a source scan for network destinations against the policy file; `pwsh` parse-only checks
- Guest proof: base. The step log written by a real run and the zone read from Windows are checked in the SL-4 or later guest run; nothing else needs a guest.
- Independent review: yes (diagnostics are the data boundary)
- First tests:
  - test_step_log_has_command_exit_code_output (046).
  - test_machine_logs_are_utc_iso8601_and_display_is_hhmm: never a bare Z or UTC in display (047, 053, 054).
  - test_zone_stored_by_name_only (052).
  - test_zone_mapping_is_a_pinned_input: hash checked (055, 051).
  - test_diagnostics_zip_contains_only_allow_listed_items (048, 049).
  - test_only_pinned_network_destinations_and_no_upload: no forge of ours (050, 060, 080, 087).
- Definition of done: the allow-list file and the network policy file are the single sources, no upload code exists, the zip location is shown to the user.
- Size: M, about 650 lines.
- Risk: a wrong Windows-to-IANA table silently shows wrong times. SL-12 generates it from Unicode CLDR `windowsZones`; its fit to real Windows zone names is still open (U-4).


### SL-8 Proof and release gate

- ARCH: ARCH-14
- Requirements: [[INST-REQ-061]], [[INST-REQ-072]], [[INST-REQ-088]], [[INST-REQ-101]]
- Depends-on: SL-6, SL-7
- Paths: installer/proof.py, installer/rebuild-compare.py, installer/repo-rules.json, installer/ci-windows.yml, tests/test_installer_proof.py
- Host verification: the rebuild comparison tested on two fake build outputs; the repository rules file checked against a fake `gh` response; the workflow file parsed and checked to run on every change
- Guest proof: base. The clean Windows 11 proof script runs on the base before each release; the first full run closes the plan.
- Independent review: yes (release and signing gate)
- First tests:
  - test_rebuild_result_is_compared_with_release: equal and different (072).
  - test_hosted_windows_check_runs_on_every_change: workflow trigger (061).
  - test_repo_rules_require_pr_and_no_fork_pr_on_self_hosted_runner (101).
  - test_proof_script_refuses_a_dirty_base: the clean-base precondition (088).
- Definition of done: one command runs the release gate and writes a UTC-stamped evidence file; the workflow file sits in the source but is enabled only once the repository is public.
- Size: S, about 350 lines.
- Risk: the hosted Windows check needs a public repository ([[INST-REQ-063]], operator publication), so it cannot run in CI until then.


## B. Dependencies, critical path and order

```text
SL-1 --+--> SL-2
       |
       +--> SL-3 --+--> SL-4 --> SL-5 --> SL-6 --+--> SL-8
                   |                             |
                   +--> SL-7 --------------------+
```

- Critical path: SL-1, SL-3, SL-4, SL-5, SL-6, SL-8 (about 4300 lines, six pull requests in series).
- Parallel pairs (never more than two workers at once): SL-2 with SL-3; SL-7 with SL-4; SL-7 with SL-5 if SL-7 was late. SL-2 and SL-7 are off the critical path and can slip without delaying SL-8, except that SL-8 waits for SL-7.
- Recommended order: SL-1; then SL-2 and SL-3 together; then SL-4 and SL-7 together; then SL-5; then SL-6; then SL-8.
- Merge conflicts: SL-2, SL-3, SL-4 and SL-7 all touch `installer/nsis/main.nsi`. Each slice adds a `.nsh` include and one include line to `main.nsi`; a worker rebases and re-runs tests before the push.


## C. Guest-proof plan

| Slice | Where proven |
|-------|--------------|
| SL-1 | Host only: fakes. |
| SL-2 | Host only (reference model, `pwsh` parse-only); screens seen in the SL-4 guest run. |
| SL-3 | Host only (fakes, `pwsh` parse-only); real edition read in the SL-4 guest run. |
| SL-4 | Clean base (guest). First guest slice. |
| SL-5 | Host fakes for forges; clean base for service and log-on error; real registration on the operator's own PC. |
| SL-6 | Host fakes with injected failures; clean base from snapshot for rollback and offline uninstall; real update on the operator's own PC. |
| SL-7 | Host only; one log and zone read in a guest run. |
| SL-8 | Clean base for the release proof; the operator's own PC for [[INST-REQ-062]] and [[INST-REQ-097]] (section E). |

- Agents never touch the operator's own PC. They hand over a script and a checklist; the operator runs it and records the result.
- The ONE planned base rebuild belongs at SL-4, before its guest run. The base has no network card, so the pinned NSIS zip (3.10 when planned; 3.13 since ecosystem#117) must be baked in rather than downloaded, and the guest needs the Windows features the service test uses. Doing it once at SL-4 serves SL-2, SL-3, SL-4, SL-5 and SL-6 guest runs, which then use snapshots of that one base.
- Until SL-4 every slice is verified on the host, so SL-1 to SL-3 can merge before any guest time is spent.


## D. Open decisions for the operator

| Id | Question | Pick |
|----|----------|------|
| O-1 | Where does the extension code live? [[INST-REQ-011]], [[INST-REQ-037]] and [[INST-REQ-081]] are extension behaviour. | The extension stays in its own repository; SL-6 delivers the installer-side contract and a host check only. |
| O-2 | In which language does installer logic run on the target PC? Python cannot be assumed there. | NSIS plus PowerShell on the target; Python only for the build script and host-side models (as `winev/bake.py` does). |
| O-3 | Where is the installer source built until the operator publishes it ([[INST-REQ-063]])? | In this private repository under `installer/`; the operator exports it to a new public repository at publication, and the hosted Windows workflow is enabled then. |
| O-4 | Which SBOM and test tooling does local-only mode run ([[INST-REQ-035]])? | The smallest pinned choice made in SL-5 and recorded as a new decision by the operator before SL-5 merges. |


## E. Requirements that are not code

| Id | Reason |
|----|--------|
| [[INST-REQ-012]] | A release gate: the hardening of issue #39 is extension work done elsewhere; the check is the release checklist. |
| [[INST-REQ-014]] | A claim rule: needs two real builds on two machines, one being the operator's; no code can make it true. |
| [[INST-REQ-015]] | A release process step: an agent given only the spec rebuilds the installer; the comparison script is SL-8 ([[INST-REQ-072]]). |
| [[INST-REQ-057]] | Custody process: the operator alone signs. |
| [[INST-REQ-058]] | Custody process: no recovery key exists; an accepted risk (AR-1). |
| [[INST-REQ-059]] | A pre-partner checklist: key replacement, marketplace account security and two matching builds. |
| [[INST-REQ-062]] | Operator-only: the operator tests on his own PC himself. |
| [[INST-REQ-063]] | Publication by the operator. |
| [[INST-REQ-064]] | Review process: a repo-standards-review run and an independent reviewer before a release. |
| [[INST-REQ-065]] | Already enforced by `tests/test_installer_spec.py`; no new code. |
| [[INST-REQ-090]] | Already enforced by `tests/test_installer_spec.py` (traceability); no new code. |
| [[INST-REQ-097]] | Operator-only: the own-PC test is completed before the first partner joins. |
| [[INST-REQ-102]] | Documentation-only follow-up: the container-type probe was already implemented by ENGINE-1 (#175); this requirement records it without new code work. |


## F. Spec defects found while planning

- [[INST-REQ-033]], [[INST-REQ-034]] and [[INST-REQ-036]] state a delivery order, which is a plan fact rather than testable behaviour; they are claimed by the slice that builds the mode.
- The base has no network card, yet [[INST-REQ-069]] has the build script download NSIS: the guest run needs the zip baked in (section C).
- ARCH-13 lists [[INST-REQ-011]], 012, 037 and 039 but not 081 and 082, which are extension rules too; they are placed in SL-6 with ARCH-13.
- [[INST-REQ-035]] names SBOM and tests without a tool (decision O-4).

---

Generated from [docs/installer-spec/slice-plan.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/slice-plan.md) on `main`. Edit the source in the repository, not this page.

