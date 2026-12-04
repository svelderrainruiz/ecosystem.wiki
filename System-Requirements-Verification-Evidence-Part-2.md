# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 2 of 7)

## SYS-REQ-053

Verdict: **fails; stays `specified`**. [ecosystem#49](https://github.com/svelderrainruiz/ecosystem/issues/49) tracks it.

The six sections and the times are shown below, but "each value inside a section" is not: `parse_remote` (`concentrator/collectors.py` 322–345) returns `owui_unit` as a bare string, `postgres` as a list with no state, and `disk_root` with no state when it is fine. With an empty `@@owui` part it returns `"owui_unit": "no answer from systemctl is-active"` inside an `ok` section. The test cited for the first condition asserts only the six section states.

| Condition | Evidence |
|-----------|----------|
| Each of the six sections, and each value inside a section, is `ok` or `unknown`. | **Not shown for the values.** `test_concentrator.py::TestCollectAll::test_a_crash_and_a_hang_become_unknown_and_never_stop_the_run` (479: the six collectors; 482: each section state `ok` or `unknown`); no test walks the values, and the workstation section's values have no state (above). |
| … with a one-line reason. | `test_concentrator.py::TestCollectAll::test_every_unknown_carries_a_reason` (553: no bare `unknown`). One line, inspection [I-053](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-053-an-unknown-reason-is-one-line): `collectors.unknown("line one\nline two\r\n  line three")` prints `{"state": "unknown", "reason": "line one line two line three"}`. |
| A collector that fails or exceeds its timeout makes only its own section `unknown`. | `test_concentrator.py::TestCollectAll` (480–482: a crash and a hang; 499–500: a late collector is `unknown`, another stays `ok`). |
| Times are the laptop's local time, without `Z` or `UTC`. | `test_concentrator.py::TestCollectAll::test_times_are_local_hh_mm_ss_without_z_or_utc` (560–565); `TestMembers` (143–144). |


## SYS-REQ-054

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| `/` returns the page, which reloads every 60 s. | `test_concentrator_surfaces.py::TestServer::test_page_json_and_404` (76–78). |
| `/status.json` returns the status. | Same test (80). |
| `/openapi.json` describes exactly one operation, `getEcosystemStatus`. | `TestServer::test_openapi_has_the_one_operation` (92). |
| The status is recollected at most once per 60 s; only a cold read waits; expired reads serve the last document while one refresh runs. | `TestStatusCache::test_stale_readers…` (268–281: no refresh at 159.9 s, 270–271; the stale document served during the refresh, 274–276; two collections, 281). |
| CORS headers are sent only to the origins in `owui_origins`. | `TestServer::test_cors_only_for_the_configured_origins` (97–105). |


## SYS-REQ-055

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The listening address is `127.0.0.1` in 100 % of runs, and no option chooses another address. | `test_concentrator_surfaces.py` (69–72: `HOST` is `127.0.0.1` and the server takes no host parameter). `concentrator/cli.py` lines 127–147 define no host option (`serve` has only `--port`). |
| A request whose `Host` is not `127.0.0.1` or `localhost` at the port is refused with 403. | `test_concentrator_surfaces.py` (108–110: `localhost` 200; a foreign host 403 `forbidden host`). |


## SYS-REQ-056

Verdict: **fails; stays `specified`**. [ecosystem#50](https://github.com/svelderrainruiz/ecosystem/issues/50) tracks it.

The first and third conditions are shown below, but "the status files are written only beside the local configuration" is not: `status --html PATH` (`concentrator/cli.py` 31–32 and 131, documented in `concentrator/README.md` 10, tested in `tests/test_concentrator.py` 901) also writes the status page to any path given, a network share included. The tests cited below show only that `status.json` and `status.html` go to the status folder.

| Condition | Evidence |
|-----------|----------|
| The workstation command runs only `systemctl is-active`, `systemctl list-units`, one loopback GET and `df`, and never restarts a service or connects to PostgreSQL. | `test_concentrator.py::TestWorkstation::test_the_remote_command_only_reads` (314–319). Inspection [I-056](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-056-the-command-run-on-the-workstation): `collectors.remote_script("open-webui.service", 11434)` prints `echo @@owui; systemctl is-active open-webui.service; echo @@pg; systemctl list-units --type=service --all --no-legend --plain 'postgresql*'; echo @@ollama; curl -s --max-time 5 http://127.0.0.1:11434/api/version \|\| echo curl exit $?; echo; echo @@df; df -h /`. |
| The status files are written only beside the local configuration. | **Fails.** `status --html PATH` (`concentrator/cli.py` 31–32) also writes the page to any path given; `TestCli` (901) passes `--html <dir>/copy.html` and does not assert against it. The default status folder alone is shown by `test_concentrator.py::TestConfig::test_paths_are_absolute_and_follow_localappdata_and_the_override` (101–102) and `TestCli::test_status_json_writes_both_files` (904–907). |
| The committed example configuration holds no host name, address, user name or local path. | `test_concentrator.py::TestConfig::test_example_config_has_every_key_and_no_real_host` (125–132); `concentrator.example.json` holds only placeholders (`workstation`, `*.example`, `example-owner`, `example-user`). |


## SYS-REQ-057

Verdict: **fails; stays `specified`**.

| Condition | Evidence |
|-----------|----------|
| The installer requests user level only; its full choice, the default, installs into `%LOCALAPPDATA%\Programs\EcosystemConcentrator`. | `test_concentrator_surfaces.py::TestNsis` (488–490: user level, `InstallDir`, no `HKLM`). |
| It registers its uninstaller under `HKCU`. | `concentrator/nsis/concentrator.nsi` lines 98–105 `WriteRegStr HKCU "${UNINST_KEY}"` (line 16); `TestNsis` (496: `DeleteRegKey HKCU`). No test asserts the `WriteRegStr HKCU` lines. |
| Its uninstaller stops the server the installation started. | `TestNsis` (497–501, 503–508). |
| … and leaves only the configuration file. | **Fails.** `test_concentrator_surfaces.py` line 455 asserts that `["concentrator.json", "secrets"]` remain and line 456 that the persona's SSH key stays, as SYS-REQ-058 requires. The two rows conflict. |
| A newer version installed over an older one stops the older server and replaces every file. | `TestNsis` (503–508: the server stops before files change; `RMDir` before reinstall). |
| `python -m concentrator.kit verify` passes for the released kit. | `TestKit` (559–565). Inspection [I-057](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-057-kit-verify-on-the-released-kit) on the workstation: the `concentrator-v0.3.0` assets `concentrator-installer.exe` and `SHA256SUMS` in a folder named `9c772d672bbe`: `python3 -m concentrator.kit verify ../9c772d672bbe` prints `OK`, exit 0. |

[ecosystem#45](https://github.com/svelderrainruiz/ecosystem/issues/45) tracks this failure: the conflict with SYS-REQ-058, CI's NSIS 3.09 and the laptop demonstration.

Not shown either: D, a silent install and uninstall on the laptop. The offline Windows Sandbox run in [#30](https://github.com/svelderrainruiz/ecosystem/issues/30) left only `concentrator.json`, but it is not the laptop. CI builds with `nsis` 3.09 from apt, not the 3.10 that `installer/pins.json` pins.


## SYS-REQ-058

Verdict: **Partial**.

| Condition | Evidence |
|-----------|----------|
| The entry attaches to the sandbox it started (exchange heartbeat) or starts one. | `test_concentrator_persona.py::TestPersonaRun` (372–394: starts one; 502–514: reuses on heartbeat). |
| It runs the bridge self-test and the prompt "Show the benchmark series" with the configured model (default `qwen3:8b`). | `TestPersonaRun` (372–394: self-test and the model); default at 580. Prompt by inspection [I-058](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-058-the-persona-prompt): `concentrator/persona.py` line 48 is `PROMPT = "Show the benchmark series"`. |
| It compares the viewer's `seriesHash` with a direct `get_benchmark_series` call, and prints the sandbox IP, both receipts, the match line and `PASS` or `FAIL`. | `TestPersonaRun` (372–394: IP, receipts, match line, `PASS`; 396–400: `FAIL`). |
| A sandbox it did not start makes it fail within 90 s. | `TestPersonaRun` (494–500). |
| It creates the per-user SSH key only when it is missing. | `test_concentrator_persona.py` (276–284). |
| The uninstaller keeps that key. | `test_concentrator_surfaces.py` (455–456). |

Not shown: D, one end-to-end run on the laptop from the built kit (the `concentrator-v0.3.0` installer).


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

Verdict: **fails; stays `specified`**.

| Condition | Evidence |
|-----------|----------|
| A private repository's `owner/repo` and bare name (in any case, also inside a dotted or hyphenated identifier) become its alias or `PRIVATE_n`, on the page, in `status.json`, in the status files and on the command line. | `test_concentrator.py::TestPublicAliases` (743–748; 753–768, with a dotted identifier at 762–763; 782–791; 859–875: the command line and both files); `test_concentrator_surfaces.py` (171–183). |
| Its release shows only as `yes` or `none`. | **Fails.** `concentrator/masking.py` line 27 `KEEP_RELEASE = ("none", "unknown", "yes")` and `render.py` line 120 keep `unknown`. Inspection [I-060a](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-060a-the-public-view-of-a-private-release), masking a private row with release `none`, `unknown` and `v1`: `[('PRIVATE_1', 'none'), ('PRIVATE_1', 'unknown'), ('PRIVATE_1', 'yes')]`. No test asserts `none` (line 756 shows `v1` becoming `yes`). [ecosystem#46](https://github.com/svelderrainruiz/ecosystem/issues/46) tracks this failure. |
| The handoff heading shows the alias instead of the issue number. | `TestPublicAliases::test_a_hidden_handoff_still_has_no_issue_number_in_its_heading` (775–777). |
| PR, issue and comment numbers and links are removed. | `TestPublicAliases` (753–768). |
| Public repositories stay named. | `TestPublicAliases` (782–791; 875). |
| The full view is unchanged. | `TestPublicAliases::test_the_full_view_is_unchanged` (851–857). |
| No alias or abstract is committed. | Inspection [I-060b](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-060b-the-committed-aliases) (`git grep` at `9c772d6`): the only committed alias is the placeholder `example-owner/member-example` → `PROJECT_EXAMPLE` (`concentrator.example.json` lines 15–16, `concentrator/README.md` lines 272–273); the default is `{}` (`concentrator/config.py` line 27). |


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

