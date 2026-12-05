# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 20 of 23)

### I-001a: the source list in the live registry

Row: [SYS-REQ-001](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-001). Ran on the workstation; exit code 0.

```
$ bash ../inspect/i-001a.sh
```

`i-001a.sh`:

```bash
# SYS-REQ-001: the constellation's source list, read from the live registry (PostgreSQL 19 on the workstation, port 55432)
# in a read-only session. Each source is shown by the last part of its canonical remote.
export PGPASSFILE=~/.config/rsr-registry-local/pgpass PGOPTIONS="-c default_transaction_read_only=on"
psql -X -h localhost -p 55432 -U postgres -d registry_local -At \
  -c "SHOW transaction_read_only" \
  -c "SELECT to_char(now() AT TIME ZONE 'Europe/Amsterdam', 'YYYY-MM-DD HH24:MI') || ' Amsterdam'" \
  -c "SELECT count(*) || ' sources' FROM registry_v1.sources" \
  -c "SELECT regexp_replace(canonical_remote, '^.*/|\.wiki\.git$|\.git$', '', 'g') AS source FROM registry_v1.sources ORDER BY 1"
echo "exit $?"
```

Output:

```
on
2026-12-04 14:51 Amsterdam
8 sources
labview-benchmark-actor
lbabus
mprr
projectbuddy
repo-standards-review
repo-standards-review-consumer-kit
synthetic-smoke-only
vi-history-suite
exit 0
```


### I-001b: the SyRS Members table against the site member list

Row: [SYS-REQ-001](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-001). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-001b.py
```

`i-001b.py`:

```python
"""SYS-REQ-001: the SyRS Members table (syrs.md lines 43-50 at 9c772d6) against ecosystem-site's members.json at de1f62d."""
import json
import re
import subprocess
import urllib.request

SITE = ("https://raw.githubusercontent.com/svelderrainruiz/ecosystem-site/"
        "de1f62d411d7abba89dbbe10c5780267c2fdbbc0/src/data/members.json")

lines = subprocess.run(["git", "show", "9c772d6:docs/installer-spec/syrs.md"], capture_output=True, text=True,
                       check=True).stdout.splitlines()[42:50]
syrs = {}
for line in lines:
    cells = [c.strip() for c in line.strip().strip("|").split("|")]
    syrs[re.sub(r"\s*\(.*\)$", "", cells[0])] = cells[1]
with urllib.request.urlopen(SITE) as response:
    site = {m["id"]: m["visibility"] for m in json.load(response)}
print(f"SyRS: {len(syrs)}")
print(f"site: {len(site)} -> " + "; ".join(f"{k} {v}" for k, v in site.items()))
differences = sorted(set(syrs.items()) ^ set(site.items()))
print(f"differences: {len(differences)}", *differences)
```

Output:

```
SyRS: 8
site: 8 -> repo-standards-review private; projectbuddy public; labview-benchmark-actor public; vi-history-suite public; mprr private; lbabus public; repo-standards-review-consumer-kit public; ecosystem public
differences: 0
```


### I-002: the site check on a private member with another field

Row: [SYS-REQ-002](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-002). Ran on the laptop; exit code exit 0.

```
$ pwsh -NoProfile -File .\i-002.ps1
```

`i-002.ps1`:

```powershell
# SYS-REQ-002: ecosystem-site's check on a private member's fields, at de1f62d, without credentials.
# Builds once unmutated, then adds one field at a time to a private member and runs the check on that build.
# Runs on the laptop (Windows) from the folder that holds this script.
$ErrorActionPreference = 'Stop'
$site = Join-Path $PSScriptRoot 'i-002-site'
Remove-Item Env:GH_TOKEN, Env:GITHUB_TOKEN -ErrorAction SilentlyContinue
$env:GIT_CONFIG_GLOBAL = 'NUL'; $env:GIT_CONFIG_NOSYSTEM = '1'; $env:GCM_INTERACTIVE = 'never'
if (Test-Path $site) { Remove-Item -Recurse -Force $site }
git -c core.autocrlf=false -c credential.helper= clone -q https://github.com/svelderrainruiz/ecosystem-site.git $site
Push-Location $site
try {
    git -c core.autocrlf=false checkout -q de1f62d411d7abba89dbbe10c5780267c2fdbbc0
    npm ci --ignore-scripts --no-audit --no-fund --loglevel=error | Out-Null
    Write-Output '$ npm run build            # unmutated, de1f62d'
    npm run --silent build 2>&1 | ForEach-Object { "$_" } | Where-Object { $_ -match '^check-site|^  ' }
    Write-Output "EXIT $LASTEXITCODE"
    $mutations = @(
        @('src/data/members.json', 'mprr', 'remote', 'https://example.invalid/mprr'),
        @('src/data/members.json', 'repo-standards-review', 'revision', '0000000'),
        @('src/data/status.json', 'mprr', 'ref', 'develop'))
    foreach ($m in $mutations) {
        $file, $id, $key, $value = $m
        $add = 'import json,sys; f,i,k,v=sys.argv[1:]; d=json.load(open(f,encoding="utf-8")); rows=d if isinstance(d,list) else d["members"]; ' +
               '[r.__setitem__(k,v) for r in rows if r["id"]==i]; open(f,"w",encoding="utf-8",newline="\n").write(json.dumps(d,indent=2)+"\n")'
        python -B -c $add $file $id $key $value
        Write-Output "`$ npm run check            # ${file}: $id + `"$key`": `"$value`""
        npm run --silent check 2>&1 | ForEach-Object { "$_" }
        Write-Output "EXIT $LASTEXITCODE"
        git checkout -q -- $file
    }
} finally {
    Pop-Location
}
Remove-Item -Recurse -Force $site
```

Output:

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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

