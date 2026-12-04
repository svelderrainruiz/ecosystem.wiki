# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 2 of 8)

## SYS-REQ-046

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| A claim with a dead URL is rejected. | `test_quote_check.py::TestCheckQuote` `test_dead_url_http_404` (52), `_http_500` (63), `_timeout` (72), `_connection_error` (81) assert `dead_url`; `test_loop.py::TestRunVerificationLoop::test_round_1_failures_all_fixed_by_feedback_round` (60) fails a dead URL in round 1. |
| A claim with a quote not found is rejected. | `test_quote_check.py::TestCheckQuote::test_quote_not_found` (94); `test_loop.py::TestRunVerificationLoop::test_writer_is_never_called_a_third_time` (106–107: rejected, reason `quote_not_found`). |
| A claim with an empty quote is rejected. | `test_quote_check.py::TestCheckQuote::test_empty_quote_blank_string` (97), `test_empty_quote_whitespace_only` (100). In the loop, inspection [I-046](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-046-the-loop-rejects-an-empty-quote-and-insufficient-or-unparseable-replies) (`verify.loop.run_verification_loop` with the writer and the model patched; the quote check is real for the empty quote and patched to find the quote in the other two cases): `empty_quote accepted: 0 rejected: ['empty_quote']`. |
| A claim with a verifier answer of `contradicts` is rejected. | `test_loop_writer_verifier.py::TestVerifyClaim::test_contradicts_case_and_whitespace_insensitive` (77); `test_loop.py::TestRunVerificationLoop::test_some_claims_still_rejected_after_feedback_round` (88–89: rejected, reason `verifier_contradicts`). |
| A claim with a verifier answer of `insufficient` is rejected. | Inspection [I-046](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-046-the-loop-rejects-an-empty-quote-and-insufficient-or-unparseable-replies): `insufficient accepted: 0 rejected: ['verifier_insufficient']`. |
| A claim with an unparseable verifier reply is rejected. | `test_loop_writer_verifier.py::TestVerifyClaim::test_unexpected_answer_falls_back_to_insufficient` (82), `test_empty_answer_falls_back_to_insufficient` (87); inspection [I-046](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-046-the-loop-rejects-an-empty-quote-and-insufficient-or-unparseable-replies): `unparseable accepted: 0 rejected: ['verifier_insufficient']`. |


## SYS-REQ-047

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| Per run, the writer model is called at most twice. | `test_loop.py::TestRunVerificationLoop::test_writer_is_never_called_a_third_time` (105: `call_count` 2 while a claim still fails). |
| The writer model is called a second time only when a claim failed. | `test_loop.py::TestRunVerificationLoop::test_all_pass_round_1_no_feedback_round` (32: one call when every claim passes); `test_round_1_failures_all_fixed_by_feedback_round` (65: two calls after failures). |


## SYS-REQ-048

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| Each of the three modes has a software requirement. | `srs.md` lines 73–75: [[INST-REQ-034]] (GitHub), [[INST-REQ-035]] (local-only), [[INST-REQ-036]] (GitLab). |
| Each of the three modes has a test case. | `test-plan.md` lines 70–72: [[INST-TC-029]], [[INST-TC-030]], [[INST-TC-031]], implemented by `test_installer_runners.py` `TestForgeRegistration` (69), `TestLocalOnly` (199), `TestGitlab` (234). |
| The unit tests pass. | The workstation run and CI run 47314029684 above: `OK`. |


## SYS-REQ-051

Verdict: **Partial**.

| Condition | Evidence |
|-----------|----------|
| The generated `.wsb` has `Networking` `Default`, those five elements `Disable`, `ProtectedClient` `Enable`, 4096 MB, and a `LogonCommand` that opens Microsoft Edge at the configured workstation URL as in the configuration the commander validated on 2026-12-01. | `test_concentrator_surfaces.py::TestWsb` (328–342: equals the validated `.wsb` exactly; 347–353: no `MappedFolders`, five `Disable`, `Enable`, 4096). |
| Without the verified kit, VS Code or Node it has no `MappedFolders`. | `test_concentrator_persona.py::TestWsb` (255–267: equals the v0.1.1 `.wsb`). |
| With them it maps exactly those four folders. | `test_concentrator_persona.py::TestWsb` (214–219: the four folders and their read-only flags; 222: the `LogonCommand`). |
| The canonical folder read-only as a fifth only while `persona_canonical` is true and the folder is built. | `test_concentrator_persona.py::TestWsb` (237–242, 247–252); `TestOpenSandbox` (312–316). |
| Never a drive root, profile, `Program Files`, Windows or TEMP folder, nor a folder that holds the concentrator's data. | `test_concentrator_persona.py::TestWsb` (271–274). Inspection [I-051](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-051-folders-that-may-not-be-mapped) of `mappable` with `USERPROFILE=/x/home`, `LOCALAPPDATA=/x/home/local`, `ProgramFiles=/x/pf`, `ProgramFiles(x86)=/x/pf86`, `SystemRoot=/x/win`, `TEMP`/`TMP=/x/tmp`, data `/x/home/local/Ecosystem`: `False` for `/`, `/x/home`, `/x`, `/x/pf`, `/x/pf86`, `/x/win`, `/x/tmp`, `/x/home/local`, `/x/home/local/Ecosystem`; `True` for `/x/pf/Microsoft VS Code`, `/x/home/local/Programs/Microsoft VS Code`, `/x/nodejs`. |

Not shown: D, the Workstation entry opened on the laptop from this build. A recorded run that opens the entry and shows the session's settings would show it.

Re-checked on 2026-12-04 against [K18](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20134581) ([Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs)); it stays **Partial**. K18 shows, on the laptop with the `concentrator-v0.3.0` build and `persona_canonical` true, that the persona entry started the sandbox of this row with the canonical folder mapped: the line "matches the manifest" comes only after `summary.txt` is checked inside the sandbox against the manifest (`test_concentrator_persona.py` 407–421), and the run reached the sandbox over SSH. It does not open the *Workstation Open WebUI (Sandbox)* entry or Microsoft Edge at the workstation URL, and it records none of the session's settings: `Networking`, the five redirections off, `ProtectedClient`, the memory, or which folders are mapped read-only. Those stay open.


## SYS-REQ-052

Verdict: **Partial**.

| Condition | Evidence |
|-----------|----------|
| After a `shortcuts` run, the entry opens the configured `thirdparty_owui_url`. | `test_concentrator_surfaces.py::TestShortcuts` (394: `Laptop Open WebUI.url` holds the configured URL). |
| After an install, the same. | `test_concentrator_surfaces.py::TestNsis` (494: the installer runs `shortcuts`). |
| When the URL is removed from the configuration, the next run removes the entry. | `test_concentrator_surfaces.py::TestShortcuts` (422–429). |

Not shown: D, an install on the laptop from this build that leaves the entry at the configured URL.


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

