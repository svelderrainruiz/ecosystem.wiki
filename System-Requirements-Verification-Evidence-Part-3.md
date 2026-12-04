# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 3 of 7)

## SYS-REQ-062

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The partner choice works only in the installer's plug-ins folder, which the installer deletes when it ends. | `test_concentrator_partner.py` (157–168: the plug-ins folder only and the allowed operations). |
| It writes nothing under the install folder and no registry value, creates no uninstall entry, `uninstall.exe`, shortcut, Startup entry, `.wsb` or concentrator configuration, and stops or starts no server. | `test_concentrator_partner.py` (157–168: no `$INSTDIR`; 172–173: the script holds no `HKCU`, `HKLM`, `Startup`, `Start-Process`, `Stop-Process`, service, `ecosystem-status`, `concentrator.json` or `.wsb`; 304–323). |
| On a PC with the full concentrator, its files, entries and running server are unchanged. | D, K6 (links under SYS-REQ-061): "The only change on this laptop is the LabVIEW Benchmark Actor record in VS Code"; the configuration, Startup shortcut, uninstall entry, the 18 installed files, the server status file and the running server are unchanged. Between `concentrator-v0.2.0` and `9c772d6`, `concentrator.nsi` changed only its version and the canonical lines. |


## SYS-REQ-063

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| Exit codes 20 to 28 each name one cause, listed in `concentrator/README.md`. | `concentrator/README.md` lines 75–83: one line per code, 20 to 28. |
| A missing `code.cmd` stops with 21 before any download. | `test_concentrator_partner.py` (333–345). |
| A redirect away from `https` is refused. | `test_concentrator_partner.py` (347–360: 22). |
| A size or SHA-256 mismatch deletes the file without passing it to VS Code. | `test_concentrator_partner.py` (379–387: 23 and 24). |
| An install or listing failure stops with 25 or 26. | `test_concentrator_partner.py` (389–400). |
| The installer's details show each step, and the installer ends with the script's exit code. | `test_concentrator_partner.py` (143, 145–155, 311–317). |


## SYS-REQ-064

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The check takes an author who is not the owner, not an administrator (a failed read counts as `none`) and not a bot as a partner, a collaborator with write access included. | `test_partner_check.py` (180–187: `write`, `read`, `none` and no answer; 441–460, 464–477: a failed read is `none`). |
| … and compares the login case-insensitively. | `test_partner_check.py` (153–155). |
| It compares each commit of `git rev-list --parents --reverse <base>..<head>` with its parent; for a partner it fails on every path outside the folder that any of these commits adds, changes, deletes or renames … | `test_partner_check.py` (189–209). |
| … also when a later commit reverts the change. | `test_partner_check.py` (211–225). |
| … and on a symlink or submodule inside the folder. | `test_partner_check.py` (227–237). |
| It fails, without scanning it, on a merge commit or a commit with no parent in the pull request of any author. | `test_partner_check.py` (257–266: a merge, partner and owner; 268–274: no parent, partner). For the owner, inspection [I-064](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-064-a-commit-with-no-parent-from-the-owner) (a throwaway repository, the owner as an administrator, a head commit with no parent that adds `partners/owner/notes.md` holding an e-mail address): exit 1, `author "svelderrainruiz": the repository owner`, `commit cf77c66: a commit with no parent, which is not checked; rebase the branch on the base branch`, `1 finding; PARTNERS.md says what a partner's pull request may hold`; the e-mail address is not reported, so the commit is not scanned. |
| It passes a pull request of the owner, an administrator or a bot whose commits, each with one parent, change other paths. | `test_partner_check.py` (168–178); CI run 47310725675: `author "ecosystem-laptop-commander[bot]": a bot`, `no finding: 2 commits, 23 changed paths, 0 of them under partners/ scanned`. |


## SYS-REQ-065

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The check scans every file that a commit of a pull request of any author adds or changes under `partners/`, and its path. | `test_partner_check.py` (311–318; 338–346: the path). For an owner's commit, inspection [I-065](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-065-a-file-the-owner-adds-under-partners): exit 1, `commit 0f04b71: "partners/owner-notes.md" line 1: an e-mail address`. |
| It reads each blob once however many commits hold it. | `test_partner_check.py` (276–293). |
| Binary files as Latin-1, and a file with a UTF-16 byte-order mark also as UTF-16. | `test_partner_check.py` (311–318: text and binary; 326–336: UTF-16). |
| It fails on a URL, a GitHub, GitLab, AWS or Slack token, a PEM private-key block, an e-mail address and an IPv4 or IPv6 address … | `test_partner_check.py` (75–85: the kinds; 311–318: each kind). |
| … except a dotted quad right after the word `version` … | `test_partner_check.py` (320–324; the sample at line 89 is `version 192.0.2.4`). |
| … also when a later commit removes the value. | `test_partner_check.py` (248–255). |
| Its log names the commit's short SHA, the file, the line and the kind of each finding, never the matched text. | `test_partner_check.py` (239–246). |
| `partners/_template/intake.md` passes. | `test_partner_check.py` (320–324). |


## SYS-REQ-066

Verdict: **fails; stays `specified`**. [ecosystem#31](https://github.com/svelderrainruiz/ecosystem/issues/31) tracks it.

| Condition | Evidence |
|-----------|----------|
| `python -m concentrator canonical` builds `%LOCALAPPDATA%\Ecosystem\canonical` from a run folder named `run-<UUID>`. | `test_concentrator_canonical.py::TestCli` (388–391); `TestRefusals` (297–300). |
| Its one DETT `.det` through the events `dett-events.mjs` read in full, each equal to the `.det`'s message at the same position, filled slots first. | `TestRefusals` (227–234, 245–253, 255–268, 313–315). |
| Its one NI I/O Trace `.xml` export, `stage6-verdict.json`, `resources.jsonl` and `gpu.jsonl`. | `TestBuild` (154–171). One `.xml`, inspection [I-066a](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-066a-two-trace-exports-stop-the-build): two `.xml` files give `CanonicalError: <run folder>/NITraces must hold exactly one *.xml file, not 2`, and no canonical folder is left. |
| The verdict is copied byte for byte once every field is a stage 6 field, none appears twice and every text is a stage 6 text. | `TestBuild` (154–171); `TestRefusals` (277–295). |
| Every other derived file keeps only the listed keys, numbers and plain tokens, each disk named by its position and a VISA resource name only when it is `COMn` or `ASRLn::INSTR`. | `TestBuild` (154–171: `COM5` kept, others null). `ASRLn::INSTR` by inspection [I-066b](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-066b-the-visa-resource-names-kept): `[('COM5', True), ('ASRL3::INSTR', True), ('GPIB0::1::INSTR', False), ('TCPIP0::host::INSTR', False)]`. |
| Sources are named by fixed labels; `manifest.json` gives each file's and its source's size and SHA-256. | `TestBuild` (173–191). |
| A source in another form stops the build and leaves the previous folder. | `TestRefusals` (227–234, 270–275, 302–311). |
| One build runs at a time, holding `canonical.lock` beside the folder. | `TestPublish` (319–325, 327–342). |
| `persona_canonical` is false by default; with it true and no built folder the persona fails plainly while the Workstation entry opens the sandbox without the folder. | `test_concentrator_persona.py` (237; 244–252; 305–316). |
| A persona run that finds the open sandbox mapping other folders fails plainly and leaves the `.wsb` unchanged. | `test_concentrator_persona.py` (463–474). |
| The persona run checks `summary.txt` against the manifest's SHA-256 before it asks, and fails on a missing or changed file, a failed bridge run or an empty answer. | `test_concentrator_persona.py` (407–421, 423–435, 438–461). |
| The uninstaller removes the folder and its lock. | `test_concentrator_surfaces.py` (444–455, 499–501). |
| D: the persona run on the laptop over the operator's canonical capture. | [#29](https://github.com/svelderrainruiz/ecosystem/pull/29), "Real persona run on the laptop", with `persona_canonical` on: `seriesHash … match=True`, `canonical: summary.txt SHA-256 e601a2cc…4ca6 matches the manifest`, `canonical question exit code: 0; answered: True`, `RESULT: PASS`. |

Every condition of the fit criterion is shown, but the requirement does not hold: its statement asks for findings "each citing its source by SHA-256", and the fit criterion does not test it. [ecosystem#31](https://github.com/svelderrainruiz/ecosystem/issues/31) records that in both real persona runs on #29 the model named the files but gave no SHA-256, while the run still printed `answered: True` and `RESULT: PASS`.


## Batch 2 sources

- ecosystem-site `main` at `de1f62d411d7abba89dbbe10c5780267c2fdbbc0` (the merge of ecosystem-site#42). Its latest Pages run on `main`, [47334717086](https://github.com/svelderrainruiz/ecosystem-site/actions/runs/47334717086), ran at `de1f62d` and succeeded.
- The reference checker `projectbuddy-wiki`: VITechnologies/projectbuddy `tools/wiki` at `946469ee2d6a0d5357b4b50cbed6e3f0d3054162`, built on the workstation. Each wiki was cloned anonymously and checked against its own throwaway PostgreSQL 19 cluster (`initdb`, `migrate --create-database`, `seed --wiki`, `project --commit <head>`).
- The site commands ran in a throwaway worktree of ecosystem-site under `%TEMP%` after `npm ci --ignore-scripts`, without credentials: `GH_TOKEN` and `GITHUB_TOKEN` unset, `GIT_CONFIG_GLOBAL=NUL`, `GIT_CONFIG_NOSYSTEM=1`.
- repo-standards-review is private; it is cited by name only.


## SYS-REQ-001

Verdict: **fails; stays `specified`**. [ecosystem#43](https://github.com/svelderrainruiz/ecosystem/issues/43) tracks it.

| Condition | Evidence |
|-----------|----------|
| The member list of this SyRS differs from the constellation's source list in 0 entries. | **Fails: 1 difference.** A read-only query of the live registry on the workstation, inspection [I-001a](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-001a-the-source-list-in-the-live-registry) (PostgreSQL 19, port 55432, database `registry_local`, the session forced read-only), at 14:06 Amsterdam on 2026-12-04 (the database's `now()`) listed 8 sources, and its re-run at 14:51 the same 8: 7 members (labview-benchmark-actor, lbabus, mprr, projectbuddy, repo-standards-review, repo-standards-review-consumer-kit, vi-history-suite) and a local-only `synthetic-smoke-only`. `ecosystem` is not registered, while the SyRS Members table lists 8 members including `ecosystem`. |
| The member list of the stakeholder site differs from the constellation's source list in 0 entries. | **Fails: 1 difference.** `src/data/members.json` lists the same 8 members, including `ecosystem`. |

The SyRS Members table and `members.json` agree with each other (inspection [I-001b](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-001b-the-syrs-members-table-against-the-site-member-list)):

```
$ PYTHONPATH=. python3 -B ../inspect/i-001b.py
SyRS: 8
site: 8 -> repo-standards-review private; projectbuddy public; labview-benchmark-actor public; vi-history-suite public; mprr private; lbabus public; repo-standards-review-consumer-kit public; ecosystem public
differences: 0
```


## SYS-REQ-002

Verdict: **fails; stays `specified`**. [ecosystem#47](https://github.com/svelderrainruiz/ecosystem/issues/47) tracks it.

| Condition | Evidence |
|-----------|----------|
| `npm run build` in ecosystem-site fails when a private member's entry holds any other field. | **Fails for four fields.** "Other" means other than the statement's "counts, export times and rule names". `scripts/check-site.mjs` lines 116–123 at `de1f62d` fail a private member whose `members.json` entry holds a key outside `id, name, role, visibility, rules, summary`, or whose `status.json` entry holds a key outside `id, exported, scopes, edges, lastExport`. So `name`, `role`, `visibility` and `summary` pass in `members.json`, and the statement does not list them. For other fields the check fails, as the three runs below show (inspection [I-002](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-002-the-site-check-on-a-private-member-with-another-field): one unmutated build, then `npm run check` on that build after each change). `npm run build` is `astro build && node scripts/render-briefing-pdf.mjs && node scripts/check-site.mjs` (`package.json`). |
| … and passes on the published site. | The unmutated `npm run build` at `de1f62d` exits 0, and its 15 HTML pages are byte-identical to the published pages (SYS-REQ-022). Pages run 47334717086 logs the same check line. |

```
$ npm run build            # unmutated, de1f62d
check-site: 15 pages, links and anchors resolve, no leaks found
EXIT 0
$ npm run check            # src/data/members.json: mprr + "remote": "https://example.invalid/mprr"
check-site: 1 finding(s)
  src/data/members.json: private member mprr carries remote
EXIT 1
$ npm run check            # src/data/members.json: repo-standards-review + "revision": "0000000"
check-site: 1 finding(s)
  src/data/members.json: private member repo-standards-review carries revision
EXIT 1
$ npm run check            # src/data/status.json: mprr + "ref": "develop"
check-site: 1 finding(s)
  src/data/status.json: private member mprr carries ref
EXIT 1
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

