# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 1 of 8)

This page records the evidence for batches 1 and 2 of [ecosystem#33](https://github.com/svelderrainruiz/ecosystem/issues/33). Batch 1 is 23 rows of the SyRS ([[System-Requirements-Specification]]) (SYS-REQ-004, 005, 020, 021, 046, 047, 048 and 051 to 066), checked against commit `9c772d6` (`9c772d672bbe5eb9a68ffc726dbbc6eb78130ab6`) on 2026-12-04. Batch 2 is SYS-REQ-001, 002, 003, 008, 009 and 022 to 025, checked on 2026-12-04 against the same commit, ecosystem-site `de1f62d` and the reference checker at `946469e`; its sources are listed under "Batch 2 sources". SYS-REQ-007 is checked on the first push to `main` after [#41](https://github.com/svelderrainruiz/ecosystem/pull/41) merged (`c4dfe8d`). Each row's fit criterion is split into its conditions, in the criterion's own words. A condition counts as shown only by a test that asserts it (file, class, method and the asserting line at `9c772d6`), by a one-command inspection with its exact output, or by the CI run on `9c772d6`. As #33 requires, a row becomes `Verified` only when every condition has evidence, `Partial` when some do (the missing conditions are listed under "Not shown"), and a row whose check fails stays `specified` with a linked issue. A demonstration (D) counts only when it is recorded on GitHub; it is linked where it is used. Test paths are relative to `tests/`.

A re-check on 2026-12-04 covers SYS-REQ-002, 051, 057, 058 and 060, after the text fixes of [#46](https://github.com/svelderrainruiz/ecosystem/issues/46), [#45](https://github.com/svelderrainruiz/ecosystem/issues/45) (part 1) and [#47](https://github.com/svelderrainruiz/ecosystem/issues/47) and the operator's persona run K18; its commits and runs are listed under [Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs). Those five sections cite the line numbers of the commit they name.


## Batch 1 runs

All runs use CPython 3.14.4.

| Where | Command | Result lines |
|-------|---------|--------------|
| The workstation, a clone at `9c772d6` | `python3 -m unittest discover -s tests -t . -v` | `Ran 1785 tests in 102.619s`, `OK` (no skip: `makensis` v3.10-2 and `pwsh` 7.6.1 are present) |
| The workstation, same clone | `python3 -m unittest tests.test_loop tests.test_loop_writer_verifier tests.test_quote_check -v` | `Ran 25 tests in 0.006s`, `OK` |
| CI run [47314029684](https://github.com/svelderrainruiz/ecosystem/actions/runs/47314029684) on `9c772d6`, job `unit tests` | the workflow's test step | `Successfully set up CPython (3.14.4)`; `Ran 1785 tests in 185.858s`, `OK (skipped=19)`; the 19 skips are installer `makensis` tests; `makensis -WX concentrator.nsi` succeeded (CI installs `nsis` 3.09 from apt) |
| CI run [47310725675](https://github.com/svelderrainruiz/ecosystem/actions/runs/47310725675), job `partner files`, on the head of [#29](https://github.com/svelderrainruiz/ecosystem/pull/29) (`b928f2b2`, the tree of `9c772d6`) | the workflow's partner check | `Successfully set up CPython (3.14.4)`; the step "The interpreter is the pinned patch version" succeeded |

Each inspection is linked to its complete script, command and output under [Inspection scripts](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#inspection-scripts). They were re-run on 2026-12-04 in a fresh clone of the repository at `9c772d6` on the workstation (Python 3.14.4, PowerShell 7.6.1), from the clone's root with the scripts in `../inspect/`; I-002 and I-022 ran on the laptop, where the site commands of batch 2 ran.


## Re-check runs

The re-check ran on 2026-12-04 on these commits on top of `main` `56e53ee`; the others on the branch change only the documents:

- `d5f48e5`: SYS-REQ-060's fit criterion says a private release shows only as `yes`, `none` or `unknown`; the docstring of `concentrator/render.py` (line 112) says the same, and the new test `test_concentrator.py::TestPublicAliases::test_a_masked_release_shows_only_as_yes_none_or_unknown` (770–780) asserts it ([#46](https://github.com/svelderrainruiz/ecosystem/issues/46)).
- `321cac3`: a masked `unknown` release drops its `release_reason`, which can name the private repository's tag (`render.py` line 122); the test now gives the `unknown` row a real reason and asserts that neither the page nor `status.json` shows it (770–786).
- `7f239d3`: SYS-REQ-057's uninstaller leaves the configuration file and the `secrets` folder with the persona's SSH key ([#45](https://github.com/svelderrainruiz/ecosystem/issues/45), part 1).
- `30d0d00`: SYS-REQ-002 names the fields a private member shows, and its fit criterion the two allowlists of ecosystem-site's `scripts/check-site.mjs` ([#47](https://github.com/svelderrainruiz/ecosystem/issues/47)).

From `9c772d6` to `30d0d00`, `concentrator/` changed only in that docstring, `test_concentrator_surfaces.py` and `test_concentrator_persona.py` did not change, and `test_concentrator.py` changed only by the new test, so its lines after 768 moved down by 12. `321cac3` changed only `render.py` (line 122 and the docstring) and that test, which moved the lines after 780 down by 6 more.

| Where | Command | Result lines |
|-------|---------|--------------|
| The workstation, a fresh clone of `main` with the three commits applied (`30d0d00`) | `PYTHONWARNINGS=error::ResourceWarning python3 -m unittest discover -s tests -t . -v` (CI's command) | `Ran 1788 tests in 101.559s`, `OK` (no skip: `makensis` v3.10-2 and `pwsh` 7.6.1 are present); `test_a_masked_release_shows_only_as_yes_none_or_unknown … ok` |
| The laptop, the new test against three changes of `render.py` line 120 (`unknown` becomes `yes`; `unknown` becomes `none`; `none` becomes `yes`), each restored afterwards | `python -m unittest tests.test_concentrator.TestPublicAliases.test_a_masked_release_shows_only_as_yes_none_or_unknown` | `FAILED (failures=1)` for each of the three |
| The laptop, the same test at `321cac3` with `render.py` line 122 (`row.pop("release_reason", None)`) removed, then restored | `python -m unittest tests.test_concentrator.TestPublicAliases.test_a_masked_release_shows_only_as_yes_none_or_unknown` | `FAILED (failures=1)`, `AssertionError: True is not false` |
| The laptop, at `321cac3` with line 122 in place | `python -m unittest tests.test_concentrator` | `Ran 58 tests in 3.418s`, `OK` |
| The workstation, a fresh clone of `main` with the branch's six commits up to `e908c07` applied (`e908c07`, whose code is that of `321cac3`) | `PYTHONWARNINGS=error::ResourceWarning python3 -m unittest discover -s tests -t .` (CI's command, without `-v`) | `Ran 1788 tests in 99.196s`, `OK` |
| The laptop, a fresh clone of ecosystem-site | `git -c core.autocrlf=false clone -q https://github.com/svelderrainruiz/ecosystem-site.git <temp>`, then `git log -1 --format='%H %ci %s'` | `de1f62d411d7abba89dbbe10c5780267c2fdbbc0 2026-12-04 05:29:26 -0700 Merge pull request #42 from svelderrainruiz/agent/41-member-note-refresh`: `main` has not moved since batch 2, and its latest `pages` run on `main` is still [47334717086](https://github.com/svelderrainruiz/ecosystem-site/actions/runs/47334717086) (`de1f62d`, success) |
| The operator's laptop, [K18](https://github.com/svelderrainruiz/ecosystem/discussions/25#discussioncomment-20134581) on discussion #25 | the five steps of K18, ticked by the operator | see below |

K18 ([#30](https://github.com/svelderrainruiz/ecosystem/issues/30) step 4) asked the operator to: (1) download `concentrator-installer.exe` from [concentrator-v0.3.0](https://github.com/svelderrainruiz/ecosystem/releases/tag/concentrator-v0.3.0), whose tag is commit `9c772d6`, and check that its SHA-256 is `2CFFF1EBD32B4FDC3F022E7B275F5628E87EF708C05EE4BF74697DA2BA7FED16`; (2) run it with the first choice, *Ecosystem Concentrator*, over the laptop's 0.1.4, and check that `ecosystem-status.cmd --version` prints `concentrator 0.3.0`; (3) set `"persona_canonical": true` in `concentrator.json`; (4) close any open persona Sandbox and build the canonical folder, whose last line must read `summary.txt  2856 bytes  SHA-256 e601a2cc24c59a0df5993a67507bfebde42cfc86411523afe752cfb2dffa4ca6`; (5) open Start Menu → *Ecosystem* → *Benchmark Actor Persona (Sandbox)*, whose console must show `canonical: summary.txt SHA-256 e601a2cc24c59a0df5993a67507bfebde42cfc86411523afe752cfb2dffa4ca6 matches the manifest` and end with `RESULT: PASS`. The operator ticked its box "**Done:** the persona run ended with `RESULT: PASS`, and its canonical line says "matches the manifest"." at 15:19:49 Amsterdam:

```
$ gh api graphql -f query='query{repository(owner:"svelderrainruiz",name:"ecosystem"){discussion(number:25){comments(last:60){nodes{databaseId lastEditedAt editor{login} userContentEdits(first:10){nodes{editedAt editor{login}}}}}}}}' --jq '.data.repository.discussion.comments.nodes[] | select(.databaseId==20134581)'
{"databaseId":20134581,"editor":{"login":"svelderrainruiz"},"lastEditedAt":"2026-12-04T14:19:49Z","userContentEdits":{"nodes":[{"editedAt":"2026-12-04T14:19:49Z","editor":{"login":"svelderrainruiz"}},{"editedAt":"2026-12-04T10:46:17Z","editor":{"login":"ecosystem-laptop-commander"}}]}}
```

The tick records the result of step 5 only: it quotes no other console line, and K18 neither opens the *Workstation Open WebUI (Sandbox)* entry nor uninstalls.


## SYS-REQ-004

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The repository's visibility is `public`. | `gh api repos/svelderrainruiz/ecosystem --jq .visibility` prints `public`. |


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

