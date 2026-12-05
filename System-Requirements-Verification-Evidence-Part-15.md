# Ecosystem: system requirements verification evidence, batches 1 to 3 (part 15 of 19)

## SYS-REQ-050

Verdict: **fails; stays `specified`**. Three inputs of the releases and the site are not public ([#56](https://github.com/svelderrainruiz/ecosystem/issues/56), [ecosystem-site#44](https://github.com/svelderrainruiz/ecosystem-site/issues/44), [ecosystem-site#45](https://github.com/svelderrainruiz/ecosystem-site/issues/45)), the Knowledge bases have no build whose inputs could be listed, and [[INST-TC-049]]'s network capture is not recorded.

| Condition | Evidence |
|-----------|----------|
| Every input of the releases is a public repository, wiki or site page. | **Fails: 1 input.** All five `installer-test-*` kits embed a stand-in runner payload, a local file ([#56](https://github.com/svelderrainruiz/ecosystem/issues/56)). The seven `concentrator-v*` releases have only public inputs. `installer-test-4d71a8a09e98` names the private `ecosystem-control` as its source, but this repository's `e16b48e` holds the same `installer/` tree. |
| Every input of the wikis is a public repository, wiki or site page. | The ecosystem wiki: shown, its inputs are this repository at the pushed commit and pinned public GitHub Actions. The six member wikis that the site copies are inputs of the site, read from their public wiki repositories; how each member builds its own wiki is not listed here. |
| Every input of the site is a public repository, wiki or site page. | **Fails: 2 inputs.** `src/data/status.json` is generated from the RSR requirement registry on the workstation ([ecosystem-site#44](https://github.com/svelderrainruiz/ecosystem-site/issues/44)), and the two Benchmark Actor screenshots of the briefing come from the operator's slide deck ([ecosystem-site#45](https://github.com/svelderrainruiz/ecosystem-site/issues/45)). |
| Every input of the Knowledge bases is a public repository, wiki or site page. | **Not shown.** No Knowledge base build exists: no `owui-doc-sync` job (SYS-REQ-042) is defined in any repository, so it has no inputs to list. [ecosystem#38](https://github.com/svelderrainruiz/ecosystem/issues/38) (batch 5) inventories the first persona. |
| The installer lets only redacted metadata leave a PC (T: [[INST-TC-049]], `test_installer_logs.py`). | Shown by inspection of the source, not by a network capture. At `422cfaa`, `DataBoundaryTests::test_only_pinned_network_destinations_and_no_upload` (282–295) asserts that `installer/netpolicy.json` has `upload` false and exactly the three destinations `nsis-source`, `user-forge` and `vendor-registry`, that every URL in `installer/` names one of their hosts and none of the forge names of ours, and that no installer module other than `build.py` imports a network module; `test_diagnostics_module_has_no_network_code` (297–301) that `diagnostics.py` and `log.py` import none and `diagnostics.py` runs no subprocess; `test_policy_rejects_a_planted_forge_destination` (303–307) that the scan rejects `github.com`. `DiagnosticsTests::test_diagnostics_zip_contains_only_allow_listed_items` (213–230), `StepLogTests::test_redaction_probes` (60–79) and `test_secrets_never_logged` (177–184) assert that the diagnostics zip holds only allow-listed fields and that the step log keeps no secret. All six pass on the laptop and in CI run 47449824724 ([Batch 3 runs](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#batch-3-runs)). **Not shown**: [[INST-TC-049]] in the test plan ([[Test-Plan]]) is a network capture over all modes ("Only the three allowed destinations contacted"), and no such capture is recorded. |

The artefacts and their inputs. Line numbers are those of `422cfaa` in this repository and of `de1f62d` in ecosystem-site:

| Artefact | Input | Source | Public |
|----------|-------|--------|--------|
| `concentrator-v0.1.0` to `concentrator-v0.3.0` (7 releases) | the source of `concentrator/` and `installer/` at the tag | this repository: each tag's commit (`8a5cb87`, `366e0ef`, `ec1cdb4`, `92a446d`, `1a05019`, `29a4651`, `9c772d6`) is an ancestor of `main`; the release body of `concentrator-v0.1.0` names `python -m concentrator.kit build --release-tag concentrator-v0.1.0` | yes |
| | the files that the installer embeds | `concentrator/nsis/concentrator.nsi` `File` lines 68–88 and 245–246, all under `concentrator/` (`PKG` is `..`, line 17) | yes |
| | NSIS 3.10 and its headers `LogicLib.nsh`, `nsDialogs.nsh`, `Sections.nsh` (lines 34–36) | `concentrator/kit.py` 49–52 calls `installer/build.py` `fetch_nsis` (157–169), which downloads the zip named by `installer/pins.json` lines 2–7, `https://downloads.sourceforge.net/project/nsis/NSIS%203/3.10/nsis-3.10.zip`, and checks its SHA-256 | yes: NSIS's public download |
| `installer-test-891e610c4e3e`, `-a8d1b710edc6`, `-056bd767d416`, `-d15f56810fb7` | the source of `installer/` | this repository at the commit named in each release body ("Built from: `svelderrainruiz/ecosystem` main …") | yes |
| | `VM-TEST.md` and `vm-state.ps1` | `installer/guest/vmkit.py` 53–59, from the checkout | yes |
| | `makensis` 3.10 | the release bodies: "makensis 3.10 (distribution package)", the Linux distribution's package archive | yes |
| | the runner payload | `installer/guest/vmkit.py` 28–32 passes `--payload` (88) to `installer.build` as `--runner-payload … --test-build`; `installer/build.py` 12–13: "The runner payload (SL-14) is a build input, never in Git ([[INST-REQ-005]])"; the release bodies: "the runner payload is a stand-in text file" | **no**: a local file, [#56](https://github.com/svelderrainruiz/ecosystem/issues/56) |
| `installer-test-4d71a8a09e98` | the source of `installer/` | the release body: "Built from: `svelderrainruiz/ecosystem-control` develop `4d71a8a09e983d91b8c547410be67d362a6be78c`", a private repository; its tag points to `110f22d`, a commit of this repository that only describes the kits. This repository's `e16b48e` ("Import the installer source and tests from ecosystem-control 4d71a8a", 2026-11-25) holds the same `installer/` tree: `git rev-parse e16b48e:installer` and the private commit's `installer` entry (`gh api repos/svelderrainruiz/ecosystem-control/contents/?ref=4d71a8a…`) are both `d6bf3146592b58981bd435c917b15e0c37c2b73d`, and `installer/build.py` 245 builds from `installer/` only | yes: the same tree is public in `e16b48e`, though the release body names only the private repository |
| | `VM-TEST.md`, `vm-state.ps1`, `makensis` 3.10, the runner payload | as for the other four kits | the payload: **no**, [#56](https://github.com/svelderrainruiz/ecosystem/issues/56) |
| The ecosystem wiki | `docs/`, `.wiki-generator.json` and `git rev-parse HEAD` at the pushed commit | `.github/workflows/wiki.yml` 38 and 90 run `python3 .repo-standards-review/wiki_generate.py`; the generator reads `.wiki-generator.json` (56) and the commit (474) | yes |
| | the generator `.repo-standards-review/wiki_generate.py` | committed in this repository, rendered from the public `repo-standards-review-consumer-kit` `v0.15.0` (`.cruft.json`: commit `028a485`) | yes |
| | `actions/checkout@3d3c42e` (v7.0.1) and `actions/setup-python@a26af69` (v5.6.0), CPython from `.python-version` | `wiki.yml` 29, 32–34, 67, 71–73 | yes |
| The site | the hand-written pages and layouts, and `src/data/members.json`, `results.json`, `direction.json` and `test-pages.json` | the ecosystem-site repository | yes |
| | the copied wiki pages and `src/data/ecosystem-allowed.md` | `scripts/sync-content.mjs` 13–20 clones the wikis of projectbuddy, labview-benchmark-actor, vi-history-suite, lbabus, repo-standards-review-consumer-kit and ecosystem anonymously; 102 copies projectbuddy's `Ecosystem.md` | yes: public wikis |
| | the npm packages, Chromium for the briefing PDF, the Actions | `pages.yml` 26, 31–34, 37 (`npm ci --ignore-scripts` from `package-lock.json`), 40 (`npx playwright install --with-deps chromium`), 43 (`npm run build`, `package.json` 14), 46 | yes: the npm registry and pinned public Actions |
| | `src/data/status.json` | written by `npm run status` (`package.json` 11): `scripts/gen-status.mjs` 1 "Generates src/data/status.json from the RSR requirement registry", 28–32 `psql` with `REGISTRY_HOST`, `REGISTRY_PORT`, `REGISTRY_USER`, `REGISTRY_DB` and a password file; read by `src/components/MemberCard.astro` 3, `PinSummary.astro` 2 and `scripts/check-site.mjs` 24 | **no**: the workstation's registry, [ecosystem-site#44](https://github.com/svelderrainruiz/ecosystem-site/issues/44) |
| | `public/briefing/lba-frame-correlator.png` and `public/briefing/lba-markers.png`, shown by `src/content/docs/briefing.mdx` 90 and 135 | added by ecosystem-site `aeca981` (#22, 2026-11-26), "from the operator's LabVIEW Benchmark Actor deck"; neither blob (`de5546f`, `99a73e9`) is in the labview-benchmark-actor repository or its wiki | **no**: the operator's slide deck, [ecosystem-site#45](https://github.com/svelderrainruiz/ecosystem-site/issues/45) |
| | `public/briefing/ecosystem-graph.svg` | drawn by `scripts/gen-wiki-graph.mjs` 3–6 from the public wikis | yes |
| The Knowledge bases | none listed | no build exists (SYS-REQ-042's `owui-doc-sync` job is not defined) | not shown |

`status.json` holds counts, revisions and export times, not customer data, and the screenshots show the Benchmark Actor's own charts; but the fit criterion counts inputs, not their content, so each is a non-public input. SYS-REQ-024 asks for sync PRs that run `npm run status`, so the site is designed to read the registry: the fix is to change one of the two rows, or to publish the registry's export, not only to change the site.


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

Row: [SYS-REQ-053](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-053). Ran on the workstation at `9c772d6`, and again at `aa95153` with the same output; exit code 0.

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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

