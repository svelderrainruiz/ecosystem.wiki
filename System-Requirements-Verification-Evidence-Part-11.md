# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 11 of 23)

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

Verdict: **Verified** at ecosystem `30d0d00` and ecosystem-site `de1f62d` ([Re-check runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#re-check-runs)). At `9c772d6` it failed, because its statement listed only counts, export times and rule names ([ecosystem#47](https://github.com/svelderrainruiz/ecosystem/issues/47)). Since `30d0d00` the statement names what a private member shows, and the fit criterion names the two allowlists of `scripts/check-site.mjs`. A fresh clone of ecosystem-site's `main` is still at `de1f62d`, so batch 2's runs below are at the same commit.

| Condition | Evidence |
|-----------|----------|
| `npm run build` in ecosystem-site fails when a private member's `src/data/members.json` entry holds a key outside `id, name, role, visibility, rules, summary`. | `scripts/check-site.mjs` at `de1f62d`, line 117 `for (const m of members.filter((x) => x.visibility === 'private'))`, line 121 `const extraMember = Object.keys(m).filter((k) => !['id', 'name', 'role', 'visibility', 'rules', 'summary'].includes(k));` and line 122, which fails on any such key. Inspection [I-002](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-002-the-site-check-on-a-private-member-with-another-field): `remote` on `mprr` and `revision` on `repo-standards-review` each give `EXIT 1`. `npm run build` ends with `node scripts/check-site.mjs`, which `npm run check` runs alone (`package.json` lines 14–15). |
| … or its `src/data/status.json` entry a key outside `id, exported, scopes, edges, lastExport`. | Lines 118–120: `const extra = Object.keys(s ?? {}).filter((k) => !['id', 'exported', 'scopes', 'edges', 'lastExport'].includes(k));` fails on any such key. I-002: `ref` on `mprr` gives `EXIT 1`. |
| … and passes on the published site. | The unmutated `npm run build` at `de1f62d` exits 0, and its 15 HTML pages are byte-identical to the published pages (SYS-REQ-022). Pages run 47334717086 logs the same check line. |

The allowed keys are the statement's fields: `id` its identifier, `name` its name, `role` a one-line role, `visibility`, `rules` its rule names, `summary` the link to its public summary page, `scopes` and `edges` its counts, `exported` whether it is exported, and `lastExport` its export time. The two private members at `de1f62d` hold exactly these keys (each `members.json` entry, then its `status.json` entry, printed with Python's `json.dumps` from the fresh clone):

```
{"id": "repo-standards-review", "name": "repo-standards-review (RSR)", "role": "The standard every member is assessed against", "visibility": "private", "rules": ["rsr/ecosystem-wiki-standard@8", "rsr/registry-snapshot@1"], "summary": "/members/rsr-summary/"}
[{"id": "repo-standards-review", "exported": true, "scopes": {"software": 76, "system": 26, "test": 83}, "edges": 116, "lastExport": "2026-11-19T19:11:47Z"}]
{"id": "mprr", "name": "mprr", "role": "The manual procedure record/replay transport, aligned to LBA's shared contract", "visibility": "private", "rules": ["rsr/ecosystem-wiki-standard", "rsr/wiki-profile@2", "observation check"], "summary": "/members/mprr-summary/"}
[{"id": "mprr", "exported": true, "scopes": {"software": 184, "test": 148}, "edges": 382, "lastExport": "2026-11-19T18:34:48Z"}]
```

ecosystem-site's README line 45 and the comment at `check-site.mjs` line 116 still say "counts, export times and rule names"; #47 asks for the README to follow the statement.

At `9c772d6` the evidence was:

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


## SYS-REQ-003

Verdict: **stays `specified`**. [ecosystem#44](https://github.com/svelderrainruiz/ecosystem/issues/44) tracks it.

The statement asks for conformance to `rsr/ecosystem-wiki-standard@8`, but the reference checker at `946469e` implements `rsr/ecosystem-wiki-standard@4`: `tools/wiki/ProjectBuddy.Wiki/Standard.cs` line 9 (`public const string Id = "rsr/ecosystem-wiki-standard@4";`), `tools/wiki/README.md` line 52 and `CHANGELOG.md` line 23. So the runs below show what `@4` accepts, not `@8`.

| Condition | Evidence |
|-----------|----------|
| For each public member's wiki head, the reference checker accepts the state in `seed`. | The six public members of the SyRS Members table each have a wiki (`gh api repos/<owner>/<repo> --jq '"\(.full_name) \(.visibility) has_wiki=\(.has_wiki)"'`). `seed` exits 0 with `ingested` for each, in the table below. |
| `project --commit` reports 0 findings with exit 0. | `project --commit` exits 0 with `problemCount`, `wikiProblemCount` and `architectureProblemCount` 0 for each, and reports `standard: {"id": "rsr/ecosystem-wiki-standard@4", …}`. |

| Member wiki | Head (commit date) | `seed` | `project --commit` exit | Problem counts |
|---|---|---|---|---|
| VITechnologies/projectbuddy | `bb6a661` (2026-11-20) | exit 0, `ingested`, 358 files | 0 | 0 / 0 / 0 |
| svelderrainruiz/labview-benchmark-actor | `dbbf043` (2026-12-04) | exit 0, `ingested`, 429 files | 0 | 0 / 0 / 0 |
| svelderrainruiz/vi-history-suite | `2b237e0` (2026-11-20) | exit 0, `ingested`, 382 files | 0 | 0 / 0 / 0 |
| svelderrainruiz/lbabus | `bc555c3` (2026-11-19) | exit 0, `ingested`, 18 files | 0 | 0 / 0 / 0 |
| svelderrainruiz/repo-standards-review-consumer-kit | `a7df0a0` (2026-11-19) | exit 0, `ingested`, 1 file | 0 | 0 / 0 / 0 |
| svelderrainruiz/ecosystem | `56b9906` (2026-11-25) | exit 0, `ingested`, 176 files | 0 | 0 / 0 / 0 |

```
===== projectbuddy
wiki: https://github.com/VITechnologies/projectbuddy.wiki.git head bb6a661db866eaded1e7de6c10462fc2b0e8020a (2026-11-20T05:02:05-07:00)
seed exit 0
{"commit":"bb6a661db866eaded1e7de6c10462fc2b0e8020a",...,"status":"ingested","files":358,...}
project --commit exit 0
standard: {"id": "rsr/ecosystem-wiki-standard@4", "rsrRelease": "v0.8.0", "rsrCommit": "d4d022b92f1c5a8bedd4995aab8ca6d65b678e93"}
problemCount: 0
wikiProblemCount: 0
architectureProblemCount: 0
exportable: true
```

The other five runs print the same lines with their own head, file count and `problemCount: 0`, `wikiProblemCount: 0`, `architectureProblemCount: 0`.

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

