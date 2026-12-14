# Installer framework: decision register (part 2 of 2)

## Ecosystem decisions (ecosystem-control#480)

| Id | Decision | Who | Quote or note | Flag |
|----|----------|-----|---------------|------|
| D17 | D1 stands: every versioned release carries `installer.exe` and its expected fingerprint (SHA-256 in `SHA256SUMS`). Partners still build from source, and a partner counts as calibrated only when their own build reproduces the published fingerprint (ecosystem-control#483 PO4). | Decided, 2026-12-01 14:16:08 (Amsterdam) | "d1_stands" | Amends D-R1-2, D-R2-6 and [[INST-REQ-068]]. |


## Filing kit decisions (ecosystem#106)

The operator's answers of 2026-12-10 and the agent's design comment of the same day, which reconciles the filing kit with the LBA change that rebuilds the machine SBOM at every capture Start. The LBA side is labview-benchmark-actor#247.

| Id | Decision | Who | Quote or note | Flag |
|----|----------|-----|---------------|------|
| D-F1 | Filing targets LabVIEW 2025 Q3 (64-bit), and the filing kit installs per machine (HKLM, administrator). | Decided, 2026-12-10 19:22 (Amsterdam) | "LabVIEW 2025 Q3 (64-bit)"; "per-machine (HKLM, admin)" | The LabVIEW target is replaced by D-F5 (2026 Q3 64-bit); the per-machine install stands. |
| D-F2 | The kit installs or clones VS Code, the LBA extension from the Marketplace, Node 24 or later, Python under the ecosystem's Python and Node contract, and the IE and AF plugins copies at pinned commits. NI products are detected, never installed. | Decided, 2026-12-10 (Amsterdam) | The install list as relayed in the implementation brief for ecosystem#106. | Narrowed 2026-12-11 (review of PR #107): the elevated kit does not install the LBA extension, which is per user; each user installs it from their own VS Code session. Extended by D-F6 (2026-12-13): the kit installs Git for Windows when no Git is found. |
| D-F3 | The kit writes subjects 2 to 4 of the machine SBOM to a separate machine-wide inventory, which LBA merges into its own per-user machine SBOM at every capture Start, and never writes that file or VS Code user settings. It lists the plugins copies in `filing.json` (`ecosystem-filing@1`) and records VIPM, LabVIEW and the runtimes in a detection receipt with no serials and no user names. | Agent design, 2026-12-10 (Amsterdam) | Design comment on ecosystem#106. | |
| D-F4 | Without VIPM Pro or without NI software, the receipt says so and the kit still completes; LBA then records the SBOM as absent and refuses filing. | Agent design, 2026-12-10 (Amsterdam) | Design comment on ecosystem#106 (refusal path in Windows Sandbox). | Implemented by labview-benchmark-actor#259 for LBA after 3.1.0, 2026-12-11: whenever LBA uses the kit's files (the copies come from `filing.json`, or the inventory is merged), it reads the receipt and records the SBOM as absent unless `capabilities.prerequisitesMet` is true and `capabilities.refusalReasons` is empty. LBA 3.1.0 and earlier, and a later LBA whose `machineSbomCopies` setting lists the copies while no inventory exists, do not read the receipt and check only the VIPM edition; with those, the receipt is checked by hand before every filing. |
| D-F5 | Filing targets LabVIEW 2026 Q3 (64-bit), replacing D-F1's 2025 Q3. The kit proves the activation with a known-answer probe VI (20 + 22 = 42) that it ships and pins by size and sha256, because no LabVIEW or LabVIEW CLI on Windows ships one. The COM1-COM2 serial traffic for NI I/O Trace (ecosystem#109) does not gate filing, and the kit's release (ecosystem#106) waits until the probe passes on the operator's test VM. | Decided, 2026-12-12 09:35 (Amsterdam) | "2026 Q3 64-bit"; probe "kit-vi"; release held. ecosystem#181. | |
| D-F6 | The filing kit installs the pinned Git for Windows (version, size and sha256 in `filing\pins.json`) for all users when no Git is found in a machine location; a Git that is found is never replaced or changed. | Decided, 2026-12-11 (Amsterdam) | Operator decision in a comment on ecosystem#106; ecosystem#108 | |


## Build decisions (ecosystem#152)

| Id | Decision | Who | Quote or note | Flag |
|----|----------|-----|---------------|------|
| D-B1 | Where the pinned NSIS ZIP's `makensis.exe` cannot run, `installer.exe` and the filing kit refuse a host makensis older than NSIS 3.12, and the concentrator kit builds with the host makensis as it is (`per_machine=False`). | Agent design, 2026-12-11 (Amsterdam) | ecosystem#152 asked for this decision; PR #161 made it. The concentrator's installer declares `RequestExecutionLevel user` and nothing in the repository starts it elevated, and both CVE fixes (CVE-2025-43715, CVE-2026-42171) act only when the installer runs as an administrator, so neither CVE reaches it (independent review of #161, R3). | An elevated caller would still run it elevated (it runs as the invoker); nothing documented does that. |

Count: 5 + 7 + 6 + 9 + 9 + 13 + 1 + 6 + 1 = 57 decisions.

---

Generated from [docs/installer-spec/decisions.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/decisions.md) on `main`. Edit the source in the repository, not this page.

