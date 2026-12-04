# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 5 of 8)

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


## SYS-REQ-007

Verdict: **`Verified`**, on the first push to `main` after [#41](https://github.com/svelderrainruiz/ecosystem/pull/41) merged.

| Condition | Evidence |
|-----------|----------|
| A push to `main` is processed by the RSR consumer kit's `wiki_generate.py`. | The merge of #41 pushed `main` to `c4dfe8d5a55b54391a88dce736926f9f8306a76b` at 2026-12-04T13:20:35Z. Run [47342820078](https://github.com/svelderrainruiz/ecosystem/actions/runs/47342820078) (`wiki`, event `push`, head `c4dfe8d`) succeeded: `wiki-validate` and `wiki-publish` both `success`. Its generator printed `"pages": 187` and `"problem_count": 0`, and the job printed `published wiki: 4a3a45de51b451a35e73f15154a95735e61140f5`. |
| The wiki is regenerated from that `main` commit. | The wiki's head is `4a3a45d`, committed at 2026-12-04T13:21:24Z with the message `Generate from docs/ at c4dfe8d5a55b54391a88dce736926f9f8306a76b`. Its parent is `56b9906` (25 Nov), the stale wiki of #35. |
| `wiki_generate.py --check` on a clone of the wiki reports no drift against that commit (exit 0). | On the laptop, `git -c core.autocrlf=false clone https://github.com/svelderrainruiz/ecosystem.wiki.git`, then `python .repo-standards-review/wiki_generate.py --check <clone>` in a checkout of `c4dfe8d` printed `"problem_count": 0`, `"drift": []`, `"drift_count": 0` and exited 0. The publish job runs the same check on its own fresh clone. |

A clone made with Windows' `core.autocrlf=true` reports drift on all 188 files, because the check compares bytes and that setting rewrites line endings to CRLF. The check is run on a clone with LF line endings, as the publish job's Linux runner makes.


## SYS-REQ-008

Verdict: **stays `specified`**. [ecosystem#44](https://github.com/svelderrainruiz/ecosystem/issues/44) tracks it, as for SYS-REQ-003: the checker implements `@4`, the statement names `@8`.

| Condition | Evidence |
|-----------|----------|
| For the wiki head, the reference checker accepts the state in `seed`. | Ecosystem wiki head `56b9906da641afb40c10df5705c9042ce648706e`: `seed exit 0`, `"status":"ingested","files":176`. |
| `project --commit` reports 0 findings with exit 0. | `project --commit exit 0`; `problemCount: 0`, `wikiProblemCount: 0`, `architectureProblemCount: 0`. |

The wiki head `56b9906` is from 2026-11-25 and was older than `main`; since #41 merged, the wiki is regenerated on each push (SYS-REQ-007, wiki `4a3a45d`).


## SYS-REQ-009

Verdict: **fails; stays `specified`**. The generator cannot write the `system` scope until repo-standards-review#1 ships.

| Condition | Evidence |
|-----------|----------|
| The page count in `system-requirements/` equals the `SYS-REQ` row count. | **Fails.** The ecosystem wiki at `56b9906` has 0 files under `system-requirements/`; the SyRS has 66 `SYS-REQ` rows. `.wiki-generator.json` and the wiki's `.wiki-profile.json` declare only the `software` and `test` scopes. |
| Each page has the ten sections of the standard's `system` scope in order. | No page exists to inspect. |

Inspection [I-009](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-009-the-wiki-has-no-system-requirement-page):

```
$ bash ../inspect/i-009.sh
    102 software-requirements/
     58 tests/
     16 (top level)
system-requirements entries: 0
SYS-REQ rows in syrs.md@9c772d6: 66
```

Until 2026-12-04 the fit criterion gave the row count as "(50)"; it now says "the `SYS-REQ` row count" without a number.

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

