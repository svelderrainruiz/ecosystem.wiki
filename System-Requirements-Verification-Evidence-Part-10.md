# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 10 of 24)

## SYS-REQ-060

Verdict: **Verified** at `321cac3` ([Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs)). At `9c772d6` it failed, because its fit criterion allowed only `yes` or `none` ([ecosystem#46](https://github.com/svelderrainruiz/ecosystem/issues/46)); at `d5f48e5` a masked `unknown` release still showed its reason. Line numbers are those of `321cac3`.

| Condition | Evidence |
|-----------|----------|
| A private repository's `owner/repo` and bare name (in any case, also inside a dotted or hyphenated identifier) become its alias or `PRIVATE_n`, on the page, in `status.json`, in the status files and on the command line. | `test_concentrator.py::TestPublicAliases` (743–748; 753–768, with `Secret-Two.Data` becoming `PRIVATE_1.Data` at 762–763; 800–809; 877–893: the command line and both files); `test_concentrator_surfaces.py::TestServerViews::test_the_public_query_masks_a_private_repository` (171–183). |
| Its release shows only as `yes`, `none` or `unknown`. | `TestPublicAliases::test_a_masked_release_shows_only_as_yes_none_or_unknown` (780–781: `none` and `unknown` stay, `v1` and `v2.3.0-rc.1` become `yes`; 782: no `prerelease` and no `release_reason` is left; 783: the shown labels are exactly `none`, `unknown`, `yes`, `yes`; 784: the reason's `502` is in neither the page nor `status.json`); it fails when `render.py` line 120 turns `unknown` into `yes` or `none`, or `none` into `yes`, and when line 122 no longer drops `release_reason` (Re-check runs). `render.py` line 120 keeps `none` and `unknown` and turns any other value into `yes`, and line 122 drops the reason, as its docstring (line 112) and `masking.py` line 27 `KEEP_RELEASE = ("none", "unknown", "yes")` say. Inspection [I-060a](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-060a-the-public-view-of-a-private-release), run on the laptop at `321cac3` with a real reason on the `unknown` row: each shown row has only `release`, `repo` and `state`, and the labels are `none`, `unknown` and `yes`. |
| The handoff heading shows the alias instead of the issue number. | `TestPublicAliases::test_a_hidden_handoff_still_has_no_issue_number_in_its_heading` (793–795). |
| PR, issue and comment numbers and links are removed. | `TestPublicAliases` (753–768). |
| Public repositories stay named. | `TestPublicAliases` (800–809; 893). |
| The full view is unchanged. | `TestPublicAliases::test_the_full_view_is_unchanged` (869–875). |
| No alias or abstract is committed. | Inspection [I-060b](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-060b-the-committed-aliases) (`git grep` at `9c772d6`): the only committed alias is the placeholder `example-owner/member-example` → `PROJECT_EXAMPLE` (`concentrator.example.json` lines 15–16, `concentrator/README.md` lines 272–273); the default is `{}` (`concentrator/config.py` line 27). Re-run at `d5f48e5` with `':!docs'` added, because this page quotes I-060b's output: `git grep -n '"public_aliases"' d5f48e5 -- ':!tests' ':!docs'` prints the same five lines, prefixed `d5f48e5:`; `321cac3` changes only `render.py` and the test. |

The workstation run at `e908c07`, whose code is that of `321cac3`, passed every one of these tests ([Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs)).


## SYS-REQ-061

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The full concentrator stays the default choice, and a silent `/S` install still installs it. | `test_concentrator_partner.py` (104–111). |
| The second choice, or `/S /PARTNER`, … | `test_concentrator_partner.py` (92–102, 113–130). |
| … needs no Python and runs a Windows PowerShell 5.1 script … | `test_concentrator_partner.py` (140: `WindowsPowerShell\v1.0` only, no Python; 418–426: no syntax newer than 5.1). |
| … that downloads the pinned `vsix` asset only from its GitHub release URL … | `test_concentrator_partner.py` (320, 402–416). |
| … over TLS 1.2 … | Inspection [I-061](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-061-the-security-protocol-of-the-partner-script): `concentrator/partner/install-lba.ps1` line 14 is `[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12`. No test asserts it. |
| … with up to three attempts for transient HTTP or transport failures. | `test_concentrator_partner.py` (362–377). |
| It runs `code.cmd --install-extension <file> --force` and checks that `code.cmd --list-extensions --show-versions` lists `svelderrainruiz.labview-benchmark-actor@<pinned version>`. | `test_concentrator_partner.py` (321). |
| … and deletes the download. | `test_concentrator_partner.py` (317, 323). |
| CI `makensis -WX concentrator.nsi`. | CI run 47314029684: succeeded. |
| D: the operator's partner run on the laptop (K6). | [discussion #25, K6](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20130257) and its [result](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20130381): "K6 result … **PASS**"; the extension "now comes from the VSIX", "the pinned file". It ran `concentrator-v0.2.0`; `git diff --stat concentrator-v0.2.0 9c772d6 -- concentrator/partner concentrator/sandbox-kit.json` prints nothing, and `git diff concentrator-v0.2.0 9c772d6 -- concentrator/nsis/concentrator.nsi` leaves the partner section unchanged: it changes only `VERSION`, the `canonical.py` `File` line and two uninstall lines. |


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

