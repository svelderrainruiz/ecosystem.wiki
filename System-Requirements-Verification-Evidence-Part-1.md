# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 1 of 24)

This page records the evidence for batches 1 to 3 and 5 of [ecosystem#33](https://github.com/svelderrainruiz/ecosystem/issues/33). Batch 1 is 23 rows of the SyRS ([[System-Requirements-Specification]]) (SYS-REQ-004, 005, 020, 021, 046, 047, 048 and 051 to 066), checked against commit `9c772d6` (`9c772d672bbe5eb9a68ffc726dbbc6eb78130ab6`) on 2026-12-04. Batch 2 is SYS-REQ-001, 002, 003, 008, 009 and 022 to 025, checked on 2026-12-04 against the same commit, ecosystem-site `de1f62d` and the reference checker at `946469e`; its sources are listed under "Batch 2 sources". SYS-REQ-007 is checked on the first push to `main` after [#41](https://github.com/svelderrainruiz/ecosystem/pull/41) merged (`c4dfe8d`). Each row's fit criterion is split into its conditions, in the criterion's own words. A condition counts as shown only by a test that asserts it (file, class, method and the asserting line at `9c772d6`), by a one-command inspection with its exact output, or by the CI run on `9c772d6`. As #33 requires, a row becomes `Verified` only when every condition has evidence, `Partial` when some do (the missing conditions are listed under "Not shown"), and a row whose check fails stays `specified` with a linked issue. A demonstration (D) counts only when it is recorded on GitHub; it is linked where it is used. Test paths are relative to `tests/`.

A re-check on 2026-12-04 covers SYS-REQ-002, 051, 057, 058 and 060, after the text fixes of [#46](https://github.com/svelderrainruiz/ecosystem/issues/46), [#45](https://github.com/svelderrainruiz/ecosystem/issues/45) (part 1) and [#47](https://github.com/svelderrainruiz/ecosystem/issues/47) and the operator's persona run K18; its commits and runs are listed under [Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs). Those five sections cite the line numbers of the commit they name. A second re-check on 2026-12-04 covers SYS-REQ-053 at `aa95153` and SYS-REQ-056 at `3806900`, after the code fixes of [#49](https://github.com/svelderrainruiz/ecosystem/issues/49) and [#50](https://github.com/svelderrainruiz/ecosystem/issues/50); it is listed under the same heading. The SYS-REQ-053 section cites the lines of `aa95153`, and the SYS-REQ-056 section those of `3806900`. After the re-checks, of the SyRS's 66 rows 21 are `Verified`, 3 are `Partial` and 42 are `specified`.

Batch 3 ([ecosystem#37](https://github.com/svelderrainruiz/ecosystem/issues/37)) checks SYS-REQ-006 and SYS-REQ-050 on 2026-12-05 against `422cfaa` and ecosystem-site `de1f62d`; its runs are listed under [Batch 3 runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#batch-3-runs), and its sections cite the lines of those commits. SYS-REQ-006 is `Verified`: the new host check passes on the laptop (Windows) and the workstation (Linux). SYS-REQ-050 fails and stays `specified`, because three inputs of the releases and the site are not public ([#56](https://github.com/svelderrainruiz/ecosystem/issues/56), [ecosystem-site#44](https://github.com/svelderrainruiz/ecosystem-site/issues/44), [ecosystem-site#45](https://github.com/svelderrainruiz/ecosystem-site/issues/45)). After batch 3, of the SyRS's 66 rows 22 are `Verified`, 3 are `Partial` and 41 are `specified`.

Batch 5 ([ecosystem#38](https://github.com/svelderrainruiz/ecosystem/issues/38)) inventories the first persona, SYS-REQ-026 to SYS-REQ-045, on the laptop and the workstation on 2026-12-05 against `7b7a088`; its runs are listed under [Batch 5 runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#batch-5-runs). Every inspection only reads, and from the laptop only names, counts, versions, ports and hashes are recorded. Neither machine runs the first persona, no bake-off record, labelled test set, `owui-doc-sync` job or challenge record exists, and no passing install is recorded, so all 20 rows stay `specified`; SYS-REQ-026 and SYS-REQ-040 fail outright. Each gap has its own issue, [#59](https://github.com/svelderrainruiz/ecosystem/issues/59) to [#67](https://github.com/svelderrainruiz/ecosystem/issues/67). After batch 5, of the SyRS's 66 rows 22 are `Verified`, 3 are `Partial` and 41 are `specified`.

The DRS intake ([ecosystem#52](https://github.com/svelderrainruiz/ecosystem/issues/52)) adds SYS-REQ-075 to SYS-REQ-078, which take in the released interfaces of the DIAdem Reviewer Station (DRS). They are checked on 2026-12-08 against DRS `v0.2.0`, published at 05:44:15Z as an immutable release, with tag commit `d6daafdfe034ea9376426bc4a9fe0f4803c2116b739444c83a4348f0f89ab714`: the RTM and the SRS at the tag, the release asset, and the tests at the tag. Nothing on DRS's `develop` branch counts as evidence. SYS-REQ-078 is `Verified`. SYS-REQ-075, SYS-REQ-076 and SYS-REQ-077 are `Partial`: every condition of their fit criteria is shown, but each cites a DRS row that is `Partial` at the tag, whose open conditions it keeps. Of the 84 rows, 25 are `Verified`, 7 are `Partial` and 52 are `specified`. The runs are listed under [DRS intake runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#drs-intake-runs).

The status view rows ([ecosystem-ops#106](https://github.com/svelderrainruiz/ecosystem-ops/issues/106)) add SYS-REQ-079 to SYS-REQ-084 on 2026-12-17, on the operator's word of 16:28:31+01:00 of that day: the lead of ecosystem-ops wrote them from the six rows it had proposed for the twelve software requirements of its lane without a parent on main. They are checked on 2026-12-17 against ecosystem-ops `6f1fdd9` and ecosystem-ui `2d5f874`; their evidence is under [SYS-REQ-079](#sys-req-079).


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


The second re-check ran on 2026-12-04 on these commits on top of `main` `7413821`; the other commits on the branch change only the documents:

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

