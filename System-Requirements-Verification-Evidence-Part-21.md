# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 21 of 23)

### I-009: the wiki has no system requirement page

Row: [SYS-REQ-009](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-009). Ran on the workstation; exit code 0.

```
$ bash ../inspect/i-009.sh
```

`i-009.sh`:

```bash
# SYS-REQ-009: the ecosystem wiki at 56b9906 has no system-requirements/ page; the SyRS has 66 SYS-REQ rows.
set -eu
wiki=../i-009-wiki
rm -rf "$wiki"
git -c credential.helper= clone -q https://github.com/svelderrainruiz/ecosystem.wiki.git "$wiki"
git -C "$wiki" checkout -q 56b9906da641afb40c10df5705c9042ce648706e
git -C "$wiki" ls-tree -r --name-only HEAD | awk -F/ '{print (NF > 1 ? $1 "/" : "(top level)")}' | sort | uniq -c
echo "system-requirements entries: $(git -C "$wiki" ls-tree -r --name-only HEAD -- system-requirements | wc -l)"
echo "SYS-REQ rows in syrs.md@9c772d6: $(git show 9c772d6:docs/installer-spec/syrs.md | grep -c '^| SYS-REQ-[0-9]* |')"
rm -rf "$wiki"
```

Output:

```
    102 software-requirements/
     58 tests/
     16 (top level)
system-requirements entries: 0
SYS-REQ rows in syrs.md@9c772d6: 66
```


### I-022: an anonymous sync and a build compared with the published site

Row: [SYS-REQ-022](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-022). Ran on the laptop; exit code exit 0.

```
$ pwsh -NoProfile -File .\i-022.ps1
```

`i-022.ps1`:

```powershell
# SYS-REQ-022: an anonymous sync and a build without credentials at ecosystem-site de1f62d, compared with the published site.
# Runs on the laptop (Windows) from the folder that holds i-022-compare.py and i-022-pdf.mjs.
$ErrorActionPreference = 'Stop'
$here = $PSScriptRoot
$site = Join-Path $here 'i-022-site'
Remove-Item Env:GH_TOKEN, Env:GITHUB_TOKEN -ErrorAction SilentlyContinue
$env:GIT_CONFIG_GLOBAL = 'NUL'; $env:GIT_CONFIG_NOSYSTEM = '1'; $env:GCM_INTERACTIVE = 'never'
if (Test-Path $site) { Remove-Item -Recurse -Force $site }
git -c core.autocrlf=false -c credential.helper= clone -q https://github.com/svelderrainruiz/ecosystem-site.git $site
Push-Location $site
try {
    git -c core.autocrlf=false checkout -q de1f62d411d7abba89dbbe10c5780267c2fdbbc0
    npm ci --ignore-scripts --no-audit --no-fund --loglevel=error | Out-Null
    Write-Output '$ npm run sync     (no credentials)'
    npm run --silent sync
    Write-Output "EXIT $LASTEXITCODE"
    git checkout -q -- .
    git clean -qfd
    Write-Output '$ npm run build    (no credentials, de1f62d)'
    npm run --silent build 2>&1 | ForEach-Object { "$_" } | Where-Object { $_ -match 'render-briefing-pdf|check-site' }
    Write-Output "EXIT $LASTEXITCODE"
    Write-Output '> compare dist/ with the published site (SHA-256 per file)'
    python -B (Join-Path $here 'i-022-compare.py')
    Copy-Item (Join-Path $here 'i-022-pdf.mjs') .
    node i-022-pdf.mjs
} finally {
    Pop-Location
}
Remove-Item -Recurse -Force $site
```

`i-022-compare.py`:

```python
"""SYS-REQ-022: each file of a local `dist/` against the published site, by SHA-256. Run in the ecosystem-site checkout after
`npm run build`."""
import hashlib
import urllib.error
import urllib.request
from pathlib import Path

SITE = "https://svelderrainruiz.github.io/ecosystem-site/"
dist = Path("dist")


def published(rel):
    try:
        with urllib.request.urlopen(SITE + rel) as response:
            return response.read()
    except urllib.error.HTTPError as e:
        return f"HTTP {e.code}".encode()


files = sorted(p.relative_to(dist).as_posix() for p in dist.rglob("*") if p.is_file())
outside = [f for f in files if not f.startswith("pagefind/")]
inside = [f for f in files if f.startswith("pagefind/")]
same = lambda rel: hashlib.sha256((dist / rel).read_bytes()).digest() == hashlib.sha256(published(rel)).digest()
differ = [f for f in outside if not same(f)]
print(f"files compared (excluding pagefind/): {len(outside)}; identical: {len(outside) - len(differ)}")
for f in differ:
    print(f"/{f}")
print(f"HTML pages: {sum(f.endswith('.html') for f in outside)}, of them identical: "
      f"{sum(f.endswith('.html') and f not in differ for f in outside)}")
print(f"pagefind files: {len(inside)} identical: {sum(map(same, inside))}")
Path("briefing-published.pdf").write_bytes(published("briefing/briefing.pdf"))
```

`i-022-pdf.mjs`:

```javascript
// SYS-REQ-022: the local and the published briefing.pdf, by producer, page count and whole-document character multiset.
import { readFileSync } from 'node:fs';
import { getDocument } from 'pdfjs-dist/legacy/build/pdf.mjs';

async function read(path) {
  const pdf = await getDocument({ data: new Uint8Array(readFileSync(path)), verbosity: 0 }).promise;
  const { info } = await pdf.getMetadata();
  let text = '';
  for (let n = 1; n <= pdf.numPages; n++) {
    const page = await pdf.getPage(n);
    text += (await page.getTextContent()).items.map((item) => item.str).join('');
  }
  const chars = [...text.replace(/\s/g, '')].sort().join('');
  return { producer: info.Producer, created: info.CreationDate, pages: pdf.numPages, chars };
}

const local = await read('dist/briefing/briefing.pdf');
const site = await read('briefing-published.pdf');
for (const [name, d] of [['local', local], ['published', site]]) {
  console.log(`${name}: producer ${d.producer}, ${d.pages} pages, CreationDate ${d.created}, ${d.chars.length} characters`);
}
console.log(`briefing.pdf: whole-document character multiset identical: ${local.chars === site.chars} ${local.chars.length} ${site.chars.length}`);
```

Output:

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


### I-024: the pull requests that say sync in their title

Row: [SYS-REQ-024](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-024). Ran on the workstation; exit code 0.

```
$ bash ../inspect/i-024.sh
```

`i-024.sh`:

```bash
# SYS-REQ-024: which ecosystem-site pull requests say "sync" in their title, and whether their bodies name
# `npm run status` and `status.json`.
set -eu
rows=$(gh pr list -R svelderrainruiz/ecosystem-site --state all --limit 100 --json number,title,body \
  --jq '.[] | "\(.number) sync-in-title=\(.title|test("sync";"i")) npm-run-status=\(.body|contains("npm run status")) status.json=\(.body|contains("status.json"))"')
echo "$rows" | grep 'sync-in-title=true' || true
echo "pull requests: $(echo "$rows" | wc -l); sync-in-title=false: $(echo "$rows" | grep -c 'sync-in-title=false')"
```

Output:

```
14 sync-in-title=true npm-run-status=false status.json=false
pull requests: 28; sync-in-title=false: 27
```


### I-026a: the planning, install and persona records on GitHub

Rows: [SYS-REQ-026](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-026), [SYS-REQ-029](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-029), [SYS-REQ-040](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-040). Ran on the laptop on 2026-12-05, `gh` signed in as the owner; each command exited 0. The commands are listed with their output.

Output:

```
$ gh issue view 482 -R svelderrainruiz/ecosystem-control --json state,createdAt,updatedAt,comments --jq '"\(.state) created \(.createdAt) updated \(.updatedAt) comments \(.comments | length)"'
OPEN created 2026-12-01T12:13:55Z updated 2026-12-01T12:13:55Z comments 0
$ gh issue view 482 -R svelderrainruiz/ecosystem-control --json body --jq '.body | test("Blocked by:\\*\\* installer delivery")'
true
$ gh issue view 38 -R svelderrainruiz/ecosystem --json createdAt --jq .createdAt
2026-12-04T12:47:13Z
$ gh issue view 341 -R svelderrainruiz/ecosystem-control --json title,state,updatedAt --jq '"\(.title) | \(.state) | updated \(.updatedAt)"'
Demonstrate that the Ecosystem installer delivers a working runner on Windows | OPEN | updated 2026-11-25T18:36:09Z
$ gh release list -R svelderrainruiz/ecosystem --limit 50 --json tagName --jq '[.[].tagName | select(test("^v[0-9]"))] | length'
0
$ gh search issues --owner svelderrainruiz "bake-off" --json repository,number --jq '.[] | "\(.repository.nameWithOwner)#\(.number)"'
svelderrainruiz/ecosystem-control#482
svelderrainruiz/ecosystem#38
svelderrainruiz/ecosystem-control#42
svelderrainruiz/ecosystem-control#480
svelderrainruiz/ecosystem-control#22
svelderrainruiz/ecosystem-control#506
svelderrainruiz/labview-benchmark-actor#150
$ gh pr view 49 -R svelderrainruiz/ecosystem-ops --json title,mergedAt,mergeCommit --jq '"\(.title) | merged \(.mergedAt) | \(.mergeCommit.oid)"'
Record grant G22 (personas only if they augment the first one) | merged 2026-12-01T12:13:11Z | 4e51a65b63218024e8c8d2f5f553644a4521905e
$ gh issue view 498 -R svelderrainruiz/ecosystem-control --json title,createdAt,body --jq '"\(.title) | created \(.createdAt) | names a capability of SYS-REQ-033 to 039: \(.body | test("frame-extract|hash-verify|hit-correlate|ui-state|ocr|frame-diff|chart-read|augment"; "i"))"'
Concentrator v0.1.2: install the sandbox VS Code + benchmark actor persona entry | created 2026-12-01T16:10:35Z | names a capability of SYS-REQ-033 to 039: false
$ gh issue view 24 -R svelderrainruiz/ecosystem --json title,createdAt,body --jq '"\(.title) | created \(.createdAt) | names a capability of SYS-REQ-033 to 039: \(.body | test("frame-extract|hash-verify|hit-correlate|ui-state|ocr|frame-diff|chart-read|augment"; "i"))"'
Persona: read the canonical run-a79502ec capture through a derived, read-only folder | created 2026-12-04T07:02:44Z | names a capability of SYS-REQ-033 to 039: false
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

