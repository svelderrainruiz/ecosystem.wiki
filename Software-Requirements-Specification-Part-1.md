# Installer framework: software requirements specification (part 1 of 3)

Private until the operator publishes it. Shape: requirements with an identifier, one testable sentence with exactly one `shall`, a rationale (decision id), a priority, a verification method and a test case, in the manner of ISO/IEC/IEEE 29148 (requirements quality and traceability), as listed in the repo-standards-review standards map. Ids are stable and need not be in numeric order: rows split out for the singular rule, or added later by the operator's answers, carry ids from 067 up and sit at the end of their section.

Priority: M = must, S = should. Method: T = test, I = inspection, D = demonstration, A = analysis. "The installer" means the NSIS installer that a contributor or partner builds from source. "The extension" means the VS Code extension. In the Decision column, "INFERRED" means no decision states it: the row rests on reviewer reasoning, and a gap behind it is recorded as an open question (OQ) or an accepted risk in [[Risks-And-Open-Questions]]. A row that implements a system requirement names its `SYS-REQ` row of [[System-Requirements-Specification]] in the Decision column instead; that row's Source gives the decisions. Decisions are in [[Decisions]], tests in [[Test-Plan]], the mapping in [[RTM]].


## 1. Trust anchor and first run

| Id | Requirement | Decision | Prio | Method | Test |
|----|-------------|----------|------|--------|------|
| [[INST-REQ-001]] | The installer shall, on the first run on a PC, show the signer's fingerprint and require the user to confirm that it matches the fingerprints published in two independent places before any build step starts (a run with a window started without the fingerprint asks for it first, [[INST-REQ-103]]). | D-R4-1 | M | D | [[INST-TC-001]] |
| [[INST-REQ-002]] | The installer shall store the confirmed fingerprint locally. | D-R4-1 | M | T | [[INST-TC-002]] |
| [[INST-REQ-003]] | The installer shall, when the signer differs from the stored one, stop before any build step, show the old and the new fingerprint, and ask again. | D-R4-1 | M | T | [[INST-TC-003]] |
| [[INST-REQ-004]] | The installer shall show, on the confirmation screen before anything is built or started, exactly these items and no others: the version, who signed, whether a second builder got the same file (shown as "not yet checked" until two builders have matched), what changed since last time, which folder, Windows service and uninstall entry it touches, whether it needs administrator rights, and which internet addresses it contacts (closed list given by the commander from the Round 4 text). | D-R3-2, D-R5-4, D-R6-4, D-R6-7 | M | D | [[INST-TC-004]] |
| [[INST-REQ-005]] | The source repository shall contain no installer `.exe` and no signature file, because each release is identified by its SSH-signed Git tag. | D-R2-6, D-R1-2, D-R6-1 | M | I | [[INST-TC-005]] |
| [[INST-REQ-006]] | The build script shall compare the sha256 of the installer it built with the one published beside the SSH-signed release tag and report match or mismatch. | D-R1-2, D-R6-1 | M | T | [[INST-TC-006]] |
| [[INST-REQ-067]] | The installer shall not repeat the fingerprint pause while the signer is unchanged. | D-R4-1 | M | T | [[INST-TC-002]] |
| [[INST-REQ-103]] | The installer shall, when a run with a window that is not the elevated copy starts without a signer fingerprint (a double click), ask for the 64 hex digits on a page shown before every other page, keep that page with a box naming the problem while the typed value is malformed, apply [[INST-REQ-001]], 002, 003 and 067 to the typed fingerprint as to a given one (a No or a refusal ends the run with exit code 3), and hand it to the elevated copy; a given malformed fingerprint, a silent run and the elevated copy are refused as before. | D-R4-1 | M | T | [[INST-TC-059]] |
| [[INST-REQ-068]] | Each signed release shall publish the installer and its expected fingerprint (hash), so a partner's own build can be checked against it. | D-R2-6, D-R1-2, D17 | M | I | [[INST-TC-005]] |


## 2. Build from source

| Id | Requirement | Decision | Prio | Method | Test |
|----|-------------|----------|------|--------|------|
| [[INST-REQ-007]] | The build script shall use the downloaded NSIS 3.13 portable zip only after its sha256 equals the recorded fingerprint. Where the zip's `makensis.exe` cannot run, it shall refuse a host `makensis` older than NSIS 3.12, or one whose version it cannot read, for an installer that runs elevated (`installer.exe`, the filing kit; ecosystem#152). It shall read that version only from a first line that starts with `v` and ASCII digits, within a short timeout of its own, and say which makensis compiles; and it shall run makensis, the pinned one included, without `NSISDIR` and `NSISCONFDIR`, which would give it other stubs, plugins and `nsisconf.nsh` (ecosystem#162, #163). | D-R4-5, D-B1 | M | T | [[INST-TC-007]] |
| [[INST-REQ-008]] | The build script shall refuse to use an NSIS zip whose sha256 differs from the recorded one. | D-R4-5 | M | T | [[INST-TC-007]] |
| [[INST-REQ-009]] | The build script shall check that Git and the container engine are present and report their versions, or `version unknown` when a version cannot be read within a short timeout (ecosystem#164). | D-R4-5 | M | T | [[INST-TC-008]] |
| [[INST-REQ-010]] | The build script shall, when a required tool is missing, stop and name the tool the user must install himself. | D-R4-5 | M | T | [[INST-TC-008]] |
| [[INST-REQ-011]] | The extension shall offer one command that builds the installer from source and starts it only after the confirmation screen of [[INST-REQ-004]]. | D-R3-2 | M | D | [[INST-TC-009]] |
| [[INST-REQ-012]] | The extension shall not release the command of [[INST-REQ-011]] before the hardening of issue #39 is done (workspace trust, machine-scoped settings, no plain-text password setting, confirmation screen, no silent elevation). | D-R3-6 | M | I | [[INST-TC-013]] |
| [[INST-REQ-013]] | The build shall fix its inputs: NSIS 3.13 files pinned by hash, `SetDateSave off`, a fixed compressor and dictionary size, a sorted file list, no build date or time macros, one Unicode setting, `-NOCONFIG` among the pinned compile flags, so that no `nsisconf.nsh` outside the checkout is read (ecosystem#166), pinned plugin hashes, stock plugins only (the full list is INFERRED from reviewer r5). | D-R5-2, D-R1-2 | M | I | [[INST-TC-010]] |
| [[INST-REQ-014]] | The project shall not claim that builds match, or that the installer is reproducible, until two real builds on two machines produce the same hash. | D-R5-2, D-R2-5 | M | A | [[INST-TC-011]] |
| [[INST-REQ-015]] | Before each release an agent given only `docs/installer-spec/` shall rebuild the installer. | D-R2-5 | S | D | [[INST-TC-012]] |
| [[INST-REQ-069]] | The build script shall download the NSIS 3.13 portable zip per user. | D-R4-5 | M | T | [[INST-TC-007]] |
| [[INST-REQ-070]] | The build script shall tell the user when it refuses an NSIS zip. | D-R4-5 | M | T | [[INST-TC-007]] |
| [[INST-REQ-071]] | The build script and the installer shall never install or change Git or the container engine. | D-R4-5 | M | T | [[INST-TC-008]] |
| [[INST-REQ-072]] | The result of the agent's rebuild shall be compared with the release. | D-R2-5 | S | D | [[INST-TC-012]] |
| [[INST-REQ-105]] | Each versioned release shall carry the CPython 3.14.4 Windows embeddable ZIP for amd64 whose size and sha256 equal its pin in `installer/pins.json`, a pin that names the file's python.org download URL. | SYS-REQ-014 | M | T | [[INST-TC-061]] |
| [[INST-REQ-106]] | Each versioned release shall carry npTDMS and every package of its run-time dependency closure for CPython 3.14.4 on Windows amd64 as wheels, each pinned in `installer/pins.json` by name, version, PyPI URL, size and sha256. | SYS-REQ-015 | M | T | [[INST-TC-062]] |


## 3. Accepted PCs, licences and inputs

| Id | Requirement | Decision | Prio | Method | Test |
|----|-------------|----------|------|--------|------|
| [[INST-REQ-016]] | The installer shall refuse every Windows edition that [[INST-REQ-017]] does not accept, among them Windows 10, Windows Home, Windows 11 Education, Windows Server 2019 and Windows 11 Enterprise LTSC, giving the edition and a plain-words reason. | D-R4-2, D-R6-6 | M | T | [[INST-TC-014]] |
| [[INST-REQ-017]] | The installer shall accept exactly these editions: Windows 11 Pro, Windows 11 Enterprise, Windows Server 2022 and Windows Server 2025. | D-R4-2, D-R6-6 | M | T | [[INST-TC-015]] |
| [[INST-REQ-018]] | The installer shall show the NI licence conditions and the container engine's licence conditions as two separate, initially unticked "yes" boxes, only when a container image is chosen and before any image is pulled. | D-R4-2, D-R3-1, D-R6-5, D-R6-8 | M | D | [[INST-TC-016]] |
| [[INST-REQ-019]] | The installer shall keep a local record, with a UTC date, of the "yes, we hold a development licence" answer. | D-R3-1, D-R2-4 | M | T | [[INST-TC-017]] |
| [[INST-REQ-020]] | One schema shall generate both the interactive screens and the silent-mode keys, so that every input has both. | D-R1-3 | M | T | [[INST-TC-018]] |
| [[INST-REQ-021]] | The installer shall ask for: URLs, keys or tokens, allow-lists, folder paths, proxy or DNS settings, partner or organisation ID, the LabVIEW version, the NI docker image with its container type and version, each chosen from a drop-down list (the digest is never asked: it comes from the pinned list). | D-R1-3, D-R6-5 | M | T | [[INST-TC-018]] |
| [[INST-REQ-022]] | The container type, version and image digest choices shall come from a list pinned at build time (the version list offers only the versions pinned for the chosen container type); exactly one container type per installation: a Windows container or a Linux container, never both. | D-R1-3, D-R6-5 | M | I | [[INST-TC-021]] |
| [[INST-REQ-102]] | The installer shall use a successful engine probe to refuse a mismatched container type with a message box and exit 46, while allowing the pull after a failed probe. | D-R6-5 | M | T | [[INST-TC-058]] |
| [[INST-REQ-023]] | The installer shall never accept a secret on its command line. | D-R1-3, D-R2-3, D-R6-2 | M | T | [[INST-TC-019]] |
| [[INST-REQ-024]] | The installer shall contain no secret. | D-R2-3 | M | T | [[INST-TC-020]] |
| [[INST-REQ-025]] | The installer shall offer a silent mode, driven by the same schema, for automated tests and for IT teams deploying to many PCs. | D-R1-4, D-R6-2 | M | T | [[INST-TC-022]] |
| [[INST-REQ-026]] | In silent mode the installer shall exit 0 only on success and otherwise with a distinct non-zero code per failure class and a written reason in the log (INFERRED; the code values are fixed in the code slice, one per failure class, D-R6-2). | D-R1-4, D-R6-2 | M | T | [[INST-TC-022]] |
| [[INST-REQ-073]] | The installer shall continue past the licence boxes only when both are ticked. | D-R4-2 | M | D | [[INST-TC-016]] |
| [[INST-REQ-074]] | The installer shall not send the local licence record anywhere. | D-R3-1 | M | T | [[INST-TC-017]] |
| [[INST-REQ-075]] | Silent mode shall exit with a typed code when a secret is given on the command line. | D-R1-3, D-R2-3 | M | T | [[INST-TC-019]] |
| [[INST-REQ-076]] | Secrets shall be entered in a separate, repeatable, interactive "add secrets" step. | D-R2-3, D-R6-2 | M | T | [[INST-TC-020]] |
| [[INST-REQ-098]] | Silent mode shall accept no secret from the command line, a file or standard input. | D-R6-2 | M | T | [[INST-TC-019]] |
| [[INST-REQ-077]] | The installer shall hold one key per PC. | D-R2-3 | M | T | [[INST-TC-020]] |

---

Generated from [docs/installer-spec/srs.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/srs.md) on `main`. Edit the source in the repository, not this page.

