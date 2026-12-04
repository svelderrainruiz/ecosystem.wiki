# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 3 of 8)

## SYS-REQ-057

Verdict: **stays `specified`**. Re-checked on 2026-12-04 at `7f239d3` ([Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs)): the fit criterion no longer conflicts with SYS-REQ-058, but CI's compile check does not use the pinned NSIS 3.10, and the laptop demonstration is not recorded. [ecosystem#45](https://github.com/svelderrainruiz/ecosystem/issues/45) tracks both.

| Condition | Evidence |
|-----------|----------|
| The installer requests user level only; its full choice, the default, installs into `%LOCALAPPDATA%\Programs\EcosystemConcentrator`. | `test_concentrator_surfaces.py::TestNsis` (488–490: user level, `InstallDir`, no `HKLM`). |
| It registers its uninstaller under `HKCU`. | `concentrator/nsis/concentrator.nsi` lines 98–105 `WriteRegStr HKCU "${UNINST_KEY}"` (line 16); `TestNsis` (496: `DeleteRegKey HKCU`). No test asserts the `WriteRegStr HKCU` lines. |
| Its uninstaller stops the server the installation started. | `TestNsis` (497–501, 503–508). |
| … and leaves only the configuration file and the `secrets` folder with the persona's SSH key (SYS-REQ-058). | At `7f239d3`: `test_concentrator_surfaces.py::TestShortcuts::test_remove_keeps_the_configuration` (455: only `concentrator.json` and `secrets` remain; 456: the key file in `secrets` stays); the uninstaller runs `shortcuts --remove` and deletes neither the configuration nor `secrets` (`TestNsis` 495, 497–498). Until `7f239d3` the criterion said "leaves only the configuration file", which conflicted with SYS-REQ-058. |
| CI `makensis -WX concentrator.nsi`, with the NSIS 3.10 that the statement pins. | **Fails.** CI run 47314029684 compiled it with the `nsis` 3.09 that apt installs (`.github/workflows/ci.yml` lines 46–62), not 3.10; the workstation has `makensis` v3.10-2, but its test run is not the CI compile check. ecosystem#45, part 2. |
| A newer version installed over an older one stops the older server and replaces every file. | `TestNsis` (503–508: the server stops before files change; `RMDir` before reinstall). |
| `python -m concentrator.kit verify` passes for the released kit. | `TestKit` (559–565). Inspection [I-057](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-057-kit-verify-on-the-released-kit) on the workstation: the `concentrator-v0.3.0` assets `concentrator-installer.exe` and `SHA256SUMS` in a folder named `9c772d672bbe`: `python3 -m concentrator.kit verify ../9c772d672bbe` prints `OK`, exit 0. |

Still open, in [ecosystem#45](https://github.com/svelderrainruiz/ecosystem/issues/45): CI compiles `concentrator.nsi` with NSIS 3.09, not the 3.10 that `installer/pins.json` pins (part 2), and D, a silent install and uninstall on the laptop, is not recorded. The offline Windows Sandbox run in [#30](https://github.com/svelderrainruiz/ecosystem/issues/30) left only `concentrator.json`, but it is not the laptop. [K18](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20134581) installed 0.3.0 over 0.1.4 on the laptop, but with the installer's window, not `/S`, and it did not uninstall.


## SYS-REQ-058

Verdict: **Verified**. Re-checked on 2026-12-04 with the operator's run [K18](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20134581) ([Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs)); it was `Partial` for want of that demonstration.

| Condition | Evidence |
|-----------|----------|
| The entry attaches to the sandbox it started (exchange heartbeat) or starts one. | `test_concentrator_persona.py::TestPersonaRun` (372–394: starts one; 502–514: reuses on heartbeat). |
| It runs the bridge self-test and the prompt "Show the benchmark series" with the configured model (default `qwen3:8b`). | `TestPersonaRun` (372–394: self-test and the model); default at 580. Prompt by inspection [I-058](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-058-the-persona-prompt): `concentrator/persona.py` line 48 is `PROMPT = "Show the benchmark series"`. |
| It compares the viewer's `seriesHash` with a direct `get_benchmark_series` call, and prints the sandbox IP, both receipts, the match line and `PASS` or `FAIL`. | `TestPersonaRun` (372–394: IP, receipts, match line, `PASS`; 396–400: `FAIL`). |
| A sandbox it did not start makes it fail within 90 s. | `TestPersonaRun` (494–500). |
| It creates the per-user SSH key only when it is missing. | `test_concentrator_persona.py` (276–284). |
| The uninstaller keeps that key. | `test_concentrator_surfaces.py` (455–456). |
| D: one end-to-end run on the laptop from the built kit. | [K18](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20134581): on the laptop, the `concentrator-v0.3.0` installer (SHA-256 `2CFFF1EB…7FED16`, commit `9c772d6`) installed, then the *Benchmark Actor Persona (Sandbox)* entry run with no persona Sandbox open, so the entry started one; the operator's tick: "the persona run ended with `RESULT: PASS`". `concentrator/` and `test_concentrator_persona.py` are the same at `9c772d6` and `30d0d00` except the `render.py` docstring. |

The tests show the conditions; K18 is the demonstration the verification method asks for. It does not uninstall, and it does not need to: the key's keeping is shown by the test above.


## SYS-REQ-059

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| Each kit file's URL is a GitHub release-asset URL. | `test_concentrator_persona.py` (121–125). |
| Transient HTTP or transport failures allow up to three timestamped attempts from the original URL with short backoff. | `test_concentrator_persona.py` (151–158: three attempts, sleep 1 then 2, the original URL; 160–170; 480–491: timestamps). |
| A size or SHA-256 mismatch is deleted without retry. | `test_concentrator_persona.py` (140–147: one call, nothing left). |
| A redirect away from `https` is refused. | `test_concentrator_persona.py` (148–149, 185–193). |
| The sandbox's logon script checks every kit file against the manifest again. | Inspection [I-059](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-059-the-logon-script-checks-the-kit-against-its-pins) with `pwsh` 7.6.1, lines 18–26 of `concentrator/sandbox/sandbox-logon.ps1` with stub `Step`/`Fail`: `all three files as pinned: exit 0: kit: every file matches its pin`; `openssh.bin changed: exit 1: ERROR: kit file openssh.bin does not match its pin`; `openssh.bin missing: exit 1: ERROR: kit file openssh.bin is missing`. The test (293) asserts only that `Get-FileHash` is present. |
| The uninstaller removes the kit cache. | `test_concentrator_surfaces.py` (455, 499–500). |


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

