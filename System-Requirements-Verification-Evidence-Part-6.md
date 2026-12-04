# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 6 of 8)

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


### I-051: folders that may not be mapped

Row: [SYS-REQ-051](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-051). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-051.py
```

`i-051.py`:

```python
"""SYS-REQ-051: `persona.mappable` refuses a drive root, a profile-level folder and a folder that holds the data."""
from concentrator import persona

ENV = {"USERPROFILE": "/x/home", "LOCALAPPDATA": "/x/home/local", "ProgramFiles": "/x/pf", "ProgramFiles(x86)": "/x/pf86",
       "SystemRoot": "/x/win", "TEMP": "/x/tmp", "TMP": "/x/tmp"}
DATA = "/x/home/local/Ecosystem"
FOLDERS = ("/", "/x/home", "/x", "/x/pf", "/x/pf86", "/x/win", "/x/tmp", "/x/home/local", "/x/home/local/Ecosystem",
           "/x/pf/Microsoft VS Code", "/x/home/local/Programs/Microsoft VS Code", "/x/nodejs")

for folder in FOLDERS:
    print(persona.mappable(folder, DATA, ENV), folder)
```

Output:

```
False /
False /x/home
False /x
False /x/pf
False /x/pf86
False /x/win
False /x/tmp
False /x/home/local
False /x/home/local/Ecosystem
True /x/pf/Microsoft VS Code
True /x/home/local/Programs/Microsoft VS Code
True /x/nodejs
```


### I-053: an unknown reason is one line

Row: [SYS-REQ-053](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-053). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-053.py
```

`i-053.py`:

```python
"""SYS-REQ-053: an `unknown` reason is one line."""
import json

from concentrator import collectors

print(json.dumps(collectors.unknown("line one\nline two\r\n  line three")))
```

Output:

```
{"state": "unknown", "reason": "line one line two line three"}
```


### I-056: the command run on the workstation

Row: [SYS-REQ-056](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-056). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-056.py
```

`i-056.py`:

```python
"""SYS-REQ-056: the command the concentrator runs on the workstation."""
from concentrator import collectors

print(collectors.remote_script("open-webui.service", 11434))
```

Output:

```
echo @@owui; systemctl is-active open-webui.service; echo @@pg; systemctl list-units --type=service --all --no-legend --plain 'postgresql*'; echo @@ollama; curl -s --max-time 5 http://127.0.0.1:11434/api/version || echo curl exit $?; echo; echo @@df; df -h /
```


### I-057: kit verify on the released kit

Row: [SYS-REQ-057](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-057). Ran on the workstation; exit code 0.

```
$ bash ../inspect/i-057.sh
```

`i-057.sh`:

```bash
# SYS-REQ-057: `python -m concentrator.kit verify` on the released kit of concentrator-v0.3.0.
set -u
kit=../9c772d672bbe
rm -rf "$kit"
mkdir "$kit"
gh release download concentrator-v0.3.0 --repo svelderrainruiz/ecosystem \
  --pattern concentrator-installer.exe --pattern SHA256SUMS --dir "$kit"
ls "$kit"
cat "$kit/SHA256SUMS"
PYTHONPATH=. python3 -B -m concentrator.kit verify "$kit"
echo "exit $?"
rm -rf "$kit"
```

Output:

```
SHA256SUMS
concentrator-installer.exe
2cfff1ebd32b4fdc3f022e7b275f5628e87ef708c05ee4bf74697da2ba7fed16  concentrator-installer.exe
OK
exit 0
```


### I-058: the persona prompt

Row: [SYS-REQ-058](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-058). Ran on the workstation; exit code 0.

```
$ git show 9c772d6:concentrator/persona.py | sed -n 48p
```

Output:

```
PROMPT = "Show the benchmark series"
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

