# Ecosystem: system requirements specification (part 1 of 9)

## Document Control

- System of interest: the ecosystem as a whole: its members, its hosts and CI, the versioned releases of this repository, the stakeholder site (`ecosystem-site`), the local AI personas and the zero-overage goal (ecosystem-control#480, decision D6).
- Version: draft 1, written against `main` at `ec15fad` (2026-12-01).
- Owner: the operator.
- Status: Draft. Of the 85 rows, 25 are `Verified`, 7 are `Partial` and 53 are `specified`, after batches 1 to 3 and 5 of ecosystem#33, the re-checks of SYS-REQ-002, 051, 053, 056, 057, 058 and 060, the DRS intake of ecosystem#52 and the six rows of the status view of ecosystem-ops#106 (SYS-REQ-079 to SYS-REQ-084); the evidence is in [[System-Requirements-Verification-Evidence]]. The [[RTM]] holds the installer requirements, whose status is still `specified`.
- Standard: `rsr/ecosystem-wiki-standard@8`, `system` scope: directory `system-requirements`, ID prefix `SYS-REQ`, sections Requirement, Rationale, Fit Criterion, Verification, Source, Priority, TestID, TestArtifact, CodeRef, Status. RSR `v0.15.0` holds it, the tag that `.repo-standards-review.json` pins.
- Location: this file sits beside the SRS ([[Software-Requirements-Specification]]) because the wiki generator (`wiki_generate.py`) reads every page from one `docs` folder and has no source path per scope.
- Publication: until the RSR consumer kit generates the `system` scope (repo-standards-review#1), the wiki publishes this file as a document page, not as one page per requirement.


## System Purpose

- Keep the ecosystem's members, their wikis and the stakeholder site consistent with one standard and with each other.
- Run one CPython version, 3.14.4, on every host and in CI, and ship it with each release.
- Version the Windows toolchain of this repository through immutable GitHub releases.
- Keep the stakeholder site current with this repository's wiki and releases.
- Provide local AI personas, starting with one vision persona that reads the north-star TDMS, so that paid model calls fall, challenge by challenge, until a billing period has no overage.


## System Scope

- In scope:
  - the membership record and the public presentation of members, both public and private;
  - the CPython version of the ecosystem's hosts and CI;
  - this repository: the installer (`installer/`), the claim-verification loop (`verify/`), the Windows build toolchain (`tools/build-windows.ps1`, `installer/pins.json`), its wiki and its releases, including the CPython and npTDMS packages they carry;
  - the stakeholder site's sync from this repository;
  - the ecosystem's concentrator (`concentrator/`), which gathers the members', hosts' and billing status on the operator's laptop, and its per-user installer, whose partner choice installs only the pinned LabVIEW Benchmark Actor into a partner's VS Code;
  - the partner intake of this repository: `PARTNERS.md`, the partners' folders under `partners/` and the `partner files` check of pull requests;
  - the local personas, the Open WebUI Knowledge bases they read, and the paid-call record per operator challenge;
  - the adoption of DIAdem across the ecosystem (section 12): the requirements snapshot that this repository's releases and the concentrator build, the API confidence levels, what LBA and DRS do for a DIAdem license holder, and DRS's released interfaces (SYS-REQ-075 to SYS-REQ-078).
- Out of scope:
  - each member's own software requirements, which its own SRS and wiki hold (this repository's are the SRS ([[Software-Requirements-Specification]]));
  - the north-star TDMS format itself, which wei05 specifies;
  - customer projects, and every other use of the operator's laptop: the laptop is in scope only as an ecosystem host (SYS-REQ-005, SYS-REQ-006), as a machine that runs the installer and the first persona (SYS-REQ-026 to SYS-REQ-032), as the host of the ecosystem's concentrator (SYS-REQ-051 to SYS-REQ-063, SYS-REQ-066 and SYS-REQ-070), and for the data boundary (SYS-REQ-050);
  - the choice of billing plan and persona prompts.


## Members

The site's member list (`src/data/members.json` in ecosystem-site, last changed on 2026-11-25) names eight members. Per the standard, the RSR requirement-registry constellation is the membership authority, not this table. The SyRS also takes in the DIAdem Reviewer Station (DRS) as a member (ecosystem#52), with its requirements read at its `v0.2.0` tag commit, `d6daafdfe034ea9376426bc4a9fe0f4803c2116b739444c83a4348f0f89ab714`. The site's member list does not name it yet.

| Member | Visibility | Role, as the site states it |
|---|---|---|
| repo-standards-review (RSR) | private | The standard every member is assessed against |
| projectbuddy | public | VM, runner and SBOM engine; hosts the wiki generator and checker |
| labview-benchmark-actor (LBA) | public | VS Code extension for LabVIEW launch capture and benchmarking |
| vi-history-suite | public | VS Code extension for VI history |
| mprr | private | The manual procedure record/replay transport, aligned to LBA's shared contract |
| lbabus | public | The coordination bus CLI, split from LBA |
| diadem-reviewer-station (DRS) | public | Converts an LBA run to `run.tdms` and opens it for review in a DIAdem that the license holder already has (not on the site's list) |
| repo-standards-review-consumer-kit | public | RSR's published consumer template (no requirements of its own) |
| ecosystem | public | Ecosystem Runner installer |


## Stakeholders

- The operator: sets the challenges and the decisions (ecosystem-control#480).
- The laptop commander: the operator's agent; it opens and merges the sync PRs (D3).
- Contributors and partners: build and run the installer (SRS ([[Software-Requirements-Specification]])); partners install the LabVIEW Benchmark Actor with the concentrator installer's partner choice (SYS-REQ-061) and add their intake under `partners/<login>/` (SYS-REQ-064).
- Readers of the stakeholder site: see only public sources.


## Conventions

- Priority: M = must, S = should.
- Verification: T = test, I = inspection, D = demonstration, A = analysis, followed by how.
- Source: a decision recorded on ecosystem-control#480: D1 to D6 (comment 7309635743), D9 to D16 (comment 7310838167), the commander's answers C1 to C5 (comment 7312215164), or D17 (comment 7312357500); the operator's follow-up of 2026-12-01 13:02 to that issue ("follow-up"); the operator's standing grant G22 (ecosystem-ops#49); or a named document. wei05 is a private repository: its documents are cited by name only.
- Source, section 12 only: the operator's standing grant G25 (ecosystem-ops#56), or an item on ecosystem discussion #25.
- Ecosystem host: the operator's laptop or the workstation, the operator's machines of D12. A partner's PC is not an ecosystem host (C3).
- Test set: the fixed set of north-star test frames of the bake-off (SYS-REQ-029). The fit criteria of SYS-REQ-035 to SYS-REQ-039 take each frame, hit and frame pair of it to be labelled with the expected answer.
- Trace cells: CodeRef names only `INST-REQ` rows of the SRS ([[Software-Requirements-Specification]]), TestID only `INST-TC` cases of the test plan ([[Test-Plan]]), and TestArtifact only test files of this repository. An empty cell means that no software requirement, test case or test file exists for the row yet.


## 1. System boundary and members

| ID | Requirement | Rationale | Fit Criterion | Verification | Source | Priority | TestID | TestArtifact | CodeRef | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| SYS-REQ-001 | The ecosystem shall count as members exactly the sources recorded in the RSR requirement-registry constellation. | The standard makes that record the membership authority, so neither a page nor the site can add or drop a member. | The member list of this SyRS and of the stakeholder site differs from the constellation's source list in 0 entries. | A: compare the constellation's source list with `src/data/members.json` in ecosystem-site. | `rsr/ecosystem-wiki-standard@8`, Members; ecosystem-control#480 D6 | M | | | | specified |
| SYS-REQ-002 | The stakeholder site shall show a private member only by its identifier, its name, a one-line role, its visibility, its rule names, a link to its public summary page, its counts, whether it is exported, and its export times. | Private members (RSR, mprr) are confidential; the site is public. | `npm run build` in ecosystem-site fails when a private member's `src/data/members.json` entry holds a key outside `id, name, role, visibility, rules, summary`, or its `src/data/status.json` entry a key outside `id, exported, scopes, edges, lastExport` (the two allowlists of `scripts/check-site.mjs`), and passes on the published site. | T: `scripts/check-site.mjs` in ecosystem-site. | ecosystem-site README | M | | | | Verified |
| SYS-REQ-003 | Each member's wiki shall conform to `rsr/ecosystem-wiki-standard@8`. | One standard keeps the members' wikis comparable and checkable. | For each public member's wiki head, the reference checker `projectbuddy-wiki` (VITechnologies/projectbuddy `tools/wiki` at `946469e`) accepts the state in `seed`, and `project --commit` reports 0 findings with exit 0. | T: run the reference checker per member. | `rsr/ecosystem-wiki-standard@8`, introduction; ecosystem-control#480 D6 | M | | | | specified |
| SYS-REQ-004 | The ecosystem repository shall be public. | The installer source, its releases and its wiki are the public sources that the site and the personas read. | The repository's visibility is `public`. | I: `gh api repos/svelderrainruiz/ecosystem --jq .visibility`. | SRS ([[Software-Requirements-Specification]]) [[INST-REQ-063]]; ecosystem-control#480 D6 | M | [[INST-TC-050]] | | [[INST-REQ-063]] | Verified |


## 2. Hosts and CI

| ID | Requirement | Rationale | Fit Criterion | Verification | Source | Priority | TestID | TestArtifact | CodeRef | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| SYS-REQ-005 | Each ecosystem host and each CI job of the ecosystem shall run the ecosystem's Python code on CPython 3.14.4, the version pinned in `.python-version`. | One interpreter version makes a result on any host comparable with CI. | On each ecosystem host and in each CI job, every interpreter that runs the ecosystem's Python code prints `Python ` followed by the content of `.python-version` (`3.14.4`) for `--version`; a host or job where it prints anything else fails a check. | T: the CI step "The interpreter is the pinned patch version" (`.github/workflows/ci.yml` line 28); I: `--version` on each host. | ecosystem-control#480 D9 (comment 7310838167); `.python-version`; `.github/workflows/ci.yml` | M | | | | Partial |
| SYS-REQ-006 | An ecosystem host shall have no Python interpreter other than CPython 3.14.4 on its `PATH` or registered under PEP 514. | A second interpreter can run the ecosystem's code unnoticed; D11 removed CPython 3.11, 3.12 and 3.15 from the laptop (ecosystem-control#481). A runtime private to an application or a container is not counted, and neither is the Linux OS-owned `/usr/bin/python3`, which apt needs. | On Windows, `py -0p` (the PEP 514 registrations) lists only CPython 3.14.4, and every `python.exe` and `python3.exe` that `where.exe` finds on `PATH` prints `Python 3.14.4` for `--version`. On Linux, every `python`, `python3` and `python3.N` on `PATH` prints `Python 3.14.4`, except the OS-owned `/usr/bin/python3` and the `/usr/bin/python3.N` it links to. A host that shows any other interpreter fails the check. | T: `tools/check-host-python.py` on each host, Windows and Linux; it prints one line per interpreter and exits 1 on any other. | ecosystem-control#480 D11 (comment 7310838167), C3 (comment 7312215164) | M | | tests/test_check_host_python.py | | Verified |


## 3. Wiki

| ID | Requirement | Rationale | Fit Criterion | Verification | Source | Priority | TestID | TestArtifact | CodeRef | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| SYS-REQ-007 | The ecosystem wiki shall be regenerated from `main` by the RSR consumer kit's `wiki_generate.py` on every push to `main`. | On 2026-12-01 the wiki was 8 commits behind `main`, so it was stale against its own specification. | After each push to `main` has been processed, `wiki_generate.py --check` on a clone of the wiki reports no drift against that `main` commit (exit 0). | D: push to `main`, then run the check. | ecosystem-control#480, plan item 2 | M | | | | Verified |
| SYS-REQ-008 | The ecosystem wiki shall conform to `rsr/ecosystem-wiki-standard@8`. | The ecosystem repository is a member (SYS-REQ-003), and its wiki is a knowledge source of the first persona (SYS-REQ-041). | For the wiki head, the reference checker accepts the state in `seed`, and `project --commit` reports 0 findings with exit 0. | T: reference checker on the wiki head. | `rsr/ecosystem-wiki-standard@8`; `.repo-standards-review.json` | M | | | | specified |
| SYS-REQ-009 | The ecosystem wiki shall hold one page in `system-requirements/` for each `SYS-REQ` row of this SyRS. | The SyRS lives as the standard's `system` scope, so each system requirement is a governed page. | The page count in `system-requirements/` equals the `SYS-REQ` row count, and each page has the ten sections of the standard's `system` scope in order. | I: list the pages and their sections. | ecosystem-control#480 D6; `rsr/ecosystem-wiki-standard@8`, Wiki Profile | M | | | | specified |

---

Generated from [docs/installer-spec/syrs.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs.md) on `main`. Edit the source in the repository, not this page.

