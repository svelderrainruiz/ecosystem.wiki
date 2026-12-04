# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 4 of 7)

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


## SYS-REQ-022

Verdict: **Verified**.

| Condition | Evidence |
|-----------|----------|
| The sync clones anonymously with credential helpers disabled. | `scripts/sync-content.mjs` lines 43–46 at `de1f62d`: `execFileSync('git', ['-c', 'credential.helper=', 'clone', '--quiet', '--depth', '1', url, dir], { ..., env: { ...process.env, GIT_TERMINAL_PROMPT: '0', GIT_ASKPASS: '/bin/false' } })`; all six URLs are `https://github.com/<owner>/<repo>.wiki.git` (lines 13–20). `npm run sync` without credentials (also `GCM_INTERACTIVE=never`) exits 0 and copies all 8 pages. |
| A build in an environment without credentials produces the published site. | `npm ci --ignore-scripts && npm run build` at `de1f62d` without credentials (`core.autocrlf=false`, as on the Linux runner) exits 0. Each `dist/` file compared by SHA-256 with `https://svelderrainruiz.github.io/ecosystem-site/<path>`: outside `pagefind/`, 90 of 91 files are byte-identical, including all 15 HTML pages, CSS, JS, SVG and the sitemap. The 91st, `briefing/briefing.pdf`, has the same producer (`Skia/PDF m149`), 10 pages and the same 6127 characters, but another `CreationDate` and other page breaks (Windows and Ubuntu font metrics). In `pagefind/` (the search index), 19 of 28 files are identical. The published site itself comes from such a build: Pages run 47334717086 checks out with `persist-credentials: false`, and `pages.yml` passes no secret or token to `npm ci` or `npm run build`. |

Inspection [I-022](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-022-an-anonymous-sync-and-a-build-compared-with-the-published-site), re-run on the laptop; the ecosystem wiki has been regenerated since the first run (SYS-REQ-007), so its page now comes from `4a3a45d` instead of `56b9906`:

```
$ npm run sync     (no credentials)
results/north-star-business-case.md <- projectbuddy/North-Star-Business-Case.md@bb6a661
members/rsr-summary.md <- projectbuddy/RSR-Summary.md@bb6a661
members/mprr-summary.md <- projectbuddy/mprr-Summary.md@bb6a661
members/labview-benchmark-actor.md <- lba/Home.md@dbbf043
members/vi-history-suite.md <- vihs/Home.md@2b237e0
members/lbabus.md <- lbabus/Home.md@bc555c3
members/repo-standards-review-consumer-kit.md <- kit/Home.md@a7df0a0
members/ecosystem.md <- ecosystem/Home.md@4a3a45d
EXIT 0
$ npm run build    (no credentials, de1f62d)
render-briefing-pdf: wrote dist\briefing\briefing.pdf
check-site: 15 pages, links and anchors resolve, no leaks found
EXIT 0
> compare dist/ with the published site (SHA-256 per file)
files compared (excluding pagefind/): 91; identical: 90
/briefing/briefing.pdf
HTML pages: 15, of them identical: 15
pagefind files: 28 identical: 19
local: producer Skia/PDF m149, 10 pages, CreationDate D:20261204135305+00'00', 6127 characters
published: producer Skia/PDF m149, 10 pages, CreationDate D:20261204123005+00'00', 6127 characters
briefing.pdf: whole-document character multiset identical: true 6127 6127
```


## SYS-REQ-023

Verdict: **fails; stays `specified`**. [ecosystem-site#43](https://github.com/svelderrainruiz/ecosystem-site/issues/43) tracks it.

| Condition | Evidence |
|-----------|----------|
| A scheduled workflow in ecosystem-site runs once a day. | **Fails.** `.github/workflows/` at `de1f62d` holds `pages.yml` (`push` to `main`, `pull_request`, `workflow_dispatch`) and `judge-down.yml` (`schedule: "*/10 * * * *"`, a watchdog that opens no PR). No workflow runs `npm run sync` or opens a pull request. |
| On each day when the wiki or the releases changed, it opens one sync PR. | **Fails.** No PR in the repository's history (#2 to #42) was opened by a schedule. The ecosystem wiki changed on 2026-11-25, and ecosystem releases were published on 2026-11-25, 2026-12-01 and 2026-12-04; the only PR on those days that copies wiki content is #14 (2026-11-25), opened by hand. |
| … that changes only wiki-page content and release data. | **Fails.** `scripts/sync-content.mjs` copies wiki pages only; no script in `scripts/` refers to releases. |

```
$ gh api repos/svelderrainruiz/ecosystem-site/actions/workflows --jq '.workflows[] | "\(.path) \(.state)"'
.github/workflows/judge-down-test.yml active
.github/workflows/judge-down.yml active
.github/workflows/pages.yml active
dynamic/agents/copilot-pull-request-reviewer active
```


## SYS-REQ-024

Verdict: **stays `specified`**, blocked on [ecosystem-site#43](https://github.com/svelderrainruiz/ecosystem-site/issues/43): no scheduled sync PR exists to inspect.

| Condition | Evidence |
|-----------|----------|
| 100 % of sync PR bodies name `npm run status` and `status.json`. | No sync PR opened by a schedule exists (SYS-REQ-023). The only PR whose title says "sync", the manual #14 ("Re-sync the ecosystem member page"), names neither, inspection [I-024](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#i-024-the-pull-requests-that-say-sync-in-their-title): `14 sync-in-title=true npm-run-status=false status.json=false`. |

Not shown: any scheduled sync PR body. Inspecting the PRs that the workflow of ecosystem-site#43 opens would show it.


## SYS-REQ-025

Verdict: **stays `specified`**, blocked on [ecosystem-site#43](https://github.com/svelderrainruiz/ecosystem-site/issues/43): no scheduled sync PR exists to inspect.

| Condition | Evidence |
|-----------|----------|
| 0 sync PRs are merged with a failing or pending check. | No sync PR opened by a schedule exists. The manual #14 was merged on 2026-11-25 with `Build and leak check=SUCCESS` and `Deploy to GitHub Pages=SKIPPED` (the deploy skips pull requests). |

Not shown: the merged scheduled sync PRs and their check runs, once the workflow of ecosystem-site#43 exists.


## Inspection scripts

Each inspection below gives its row, where it ran, the exact command, the complete script and the exact output. On the workstation each ran on 2026-12-04 from the root of a fresh clone of https://github.com/svelderrainruiz/ecosystem.git at `9c772d6` (`~/work/syrs-inspect`), with the script in `../inspect/` (Python 3.14.4, PowerShell 7.6.1, git, `gh` signed in as the owner). On the laptop each ran on 2026-12-04 from the folder that holds its scripts (PowerShell 7.6.10, Python 3.14.4, Node v24.19.0, npm 11.17.0, git 2.54.0.windows.1), without credentials as described under "Batch 2 sources". Scratch files are made beside the clone or under the script's folder and removed afterwards. The registry inspection only reads; its session is forced read-only.


### I-046: the loop rejects an empty quote and insufficient or unparseable replies

Row: [SYS-REQ-046](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-046). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-046.py
```

`i-046.py`:

```python
"""SYS-REQ-046: the loop rejects an empty quote, `insufficient` and an unparseable verifier reply.

The writer (`write_claims`) gives the same claim in both rounds. The empty quote goes through the real
`check_quote`, which answers before any network access. For the other two cases `check_quote` is patched to
find the quote, and the model (`chat_completion`) gives the reply; `verify_claim` parses it unpatched.
"""
from unittest import mock

import verify.loop as loop

CLAIM = {"claim": "The sky is blue.", "url": "https://example.invalid/sky", "quote": "the sky is blue"}
real_check_quote = loop.check_quote


def found(url, quote):
    return {"result": "supported", "paragraph": "On a clear day the sky is blue."}


def run(case, claim, check_quote, model_reply):
    with mock.patch.object(loop, "write_claims", return_value=[claim]), \
         mock.patch.object(loop, "check_quote", side_effect=check_quote), \
         mock.patch.object(loop, "chat_completion", return_value=model_reply):
        result = loop.run_verification_loop("brief")
    print(f"{case} accepted: {len(result['accepted'])} rejected: {[r['reason'] for r in result['rejected']]}")


run("empty_quote", {**CLAIM, "quote": "   "}, real_check_quote, "supports")
run("insufficient", CLAIM, found, "insufficient")
run("unparseable", CLAIM, found, "I cannot tell from this paragraph.")
```

Output:

```
empty_quote accepted: 0 rejected: ['empty_quote']
insufficient accepted: 0 rejected: ['verifier_insufficient']
unparseable accepted: 0 rejected: ['verifier_insufficient']
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

