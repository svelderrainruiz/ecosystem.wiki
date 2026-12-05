# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 6 of 23)

## SYS-REQ-005

Verdict: **Partial**.

| Condition | Evidence |
|-----------|----------|
| In each CI job, every interpreter that runs the ecosystem's Python code prints `Python 3.14.4`. | `.github/workflows/ci.yml` has two jobs, `test` (line 16) and `partner-files` (line 64); each runs the step "The interpreter is the pinned patch version" (lines 27–28 and 77–78) before any Python code. Both steps succeeded: run 47314029684 (`unit tests`) and run 47310725675 (`partner files`), each `Successfully set up CPython (3.14.4)`. |
| On the laptop, every interpreter that runs the ecosystem's Python code prints `Python 3.14.4`. | `.python-version` is `3.14.4`. `py -0p` lists one interpreter, `%LOCALAPPDATA%\Python\pythoncore-3.14-64\python.exe`. `--version` prints `Python 3.14.4` for: that file, `%LOCALAPPDATA%\Microsoft\WindowsApps\python.exe` and `python3.exe`, `%LOCALAPPDATA%\Python\bin\python.exe` and `python3.exe`, `py`, `python`, `python3`, and WSL Ubuntu's `/usr/bin/python3` and `/usr/bin/python3.14`. The concentrator's launcher `ecosystem-status.cmd` runs `python -m concentrator`; its Start Menu and Startup shortcuts target `pythoncore-3.14-64\python.exe` and `pythonw.exe`, and the running `python`/`pythonw` processes are those files. |
| On the workstation, every interpreter that runs the ecosystem's Python code prints `Python 3.14.4`. | `python3 --version`, `python3.14 --version`, each `/usr/bin/python3*` and `~/.local/bin/python3.14` print `Python 3.14.4`. Two other interpreters exist: `~/.local/bin/python3.8 --version` prints `Python 3.8.20` and `~/.local/bin/python3.9 --version` prints `Python 3.9.25` (managed by `uv`; `~/.local/bin` is not on the non-interactive `PATH`; no running process or virtual environment uses them). |

Not shown: that the workstation's `python3.8` (`Python 3.8.20`) and `python3.9` (`Python 3.9.25`) never run the ecosystem's Python code. Removing them, or naming what uses them and showing it is not the ecosystem's code, would show it.


## SYS-REQ-020

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| 100 % of `installer-test-*` releases have `prerelease=true`. | `gh api "repos/svelderrainruiz/ecosystem/releases?per_page=100" --jq '[.[] \| select(.tag_name\|startswith("installer-test-"))] \| "\(length) installer-test releases, prerelease=true: \([.[]\|select(.prerelease)]\|length)"'` prints `5 installer-test releases, prerelease=true: 5`. |


## SYS-REQ-021

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The repository's immutable-releases setting is enabled. | `gh api repos/svelderrainruiz/ecosystem/immutable-releases` prints `{"enabled":true,"enforced_by_owner":false}`. |
| 100 % of releases have `immutable=true`. | `gh api "repos/svelderrainruiz/ecosystem/releases?per_page=100" --jq '"\(length) releases, immutable=true: \([.[]\|select(.immutable==true)]\|length), immutable=false: \([.[]\|select(.immutable!=true)\|.tag_name]\|join(","))"'` prints `12 releases, immutable=true: 12, immutable=false: `. |

Before 2026-12-04, `installer-test-4d71a8a09e98` had `immutable=false`. At 12:37:21Z on 2026-12-04 the operator re-published it on its existing tag (still at commit `110f22de809df1828f28f96de7d029825e6dcf68`), with the same name, body and four assets with unchanged digests ([ecosystem#34](https://github.com/svelderrainruiz/ecosystem/issues/34)). `gh api repos/svelderrainruiz/ecosystem/releases/tags/installer-test-4d71a8a09e98 --jq '"\(.id) \(.immutable) \(.prerelease) \(.published_at)"'` prints `469141637 true true 2026-12-04T12:37:21Z`.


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

