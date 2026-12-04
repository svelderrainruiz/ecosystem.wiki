# Ecosystem: system requirements verification evidence, batches 1 and 2 (part 6 of 7)

### I-066a: two trace exports stop the build

Row: [SYS-REQ-066](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-066). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-066a.py
```

`i-066a.py`:

```python
"""SYS-REQ-066: a run folder whose NITraces holds two .xml files stops the build, which leaves no folder."""
import shutil
from pathlib import Path

from concentrator import canonical

scratch = Path("../i-066a")
shutil.rmtree(scratch, ignore_errors=True)
run = scratch / "run-00000000-0000-4000-8000-000000000000"
traces = run / "NITraces"
traces.mkdir(parents=True)
(traces / "capture.det").write_bytes(b"")
for name in ("first.xml", "second.xml"):
    (traces / name).write_text("<calls/>\n", encoding="ascii")
out = scratch / "canonical"
try:
    canonical.build(run, run / "stage6-verdict.json", run / "dett-events.json", out)
    print("built")
except canonical.CanonicalError as e:
    print(f"CanonicalError: {e}")
print(f"{out} exists: {out.exists()}")
shutil.rmtree(scratch)
```

Output:

```
CanonicalError: ../i-066a/run-00000000-0000-4000-8000-000000000000/NITraces must hold exactly one *.xml file, not 2
../i-066a/canonical exists: False
```


### I-066b: the VISA resource names kept

Row: [SYS-REQ-066](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-066). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-066b.py
```

`i-066b.py`:

```python
"""SYS-REQ-066: `canonical.ni_calls` keeps a VISA resource name only when it is COMn or ASRLn::INSTR."""
import shutil
from pathlib import Path

from concentrator import canonical

RESOURCES = ("COM5", "ASRL3::INSTR", "GPIB0::1::INSTR", "TCPIP0::host::INSTR")


def call(resource):
    return ('<call type="NI-VISA" description="viOpen" process="customer.exe" thread="0x00001A2B">'
            '<status type="ViStatus" code="0x00000000" name="VI_SUCCESS"/>'
            f'<input time="12:00:00.000100"><parameter name="VISA resource name">{resource}</parameter></input>'
            '<output time="12:00:00.000200"><parameter name="return count">5</parameter></output></call>')


scratch = Path("../i-066b")
shutil.rmtree(scratch, ignore_errors=True)
scratch.mkdir()
export = scratch / "trace.xml"
export.write_text("<calls>" + "".join(call(r) for r in RESOURCES) + "</calls>\n", encoding="ascii")
calls = canonical.ni_calls(export)
print([c["resource"] for c in calls])
print([(r, c["resource"] == r) for r, c in zip(RESOURCES, calls)])
shutil.rmtree(scratch)
```

Output:

```
['COM5', 'ASRL3::INSTR', None, None]
[('COM5', True), ('ASRL3::INSTR', True), ('GPIB0::1::INSTR', False), ('TCPIP0::host::INSTR', False)]
```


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

