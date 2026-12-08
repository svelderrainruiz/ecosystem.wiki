# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 20 of 23)

### I-064: a commit with no parent from the owner

Row: [SYS-REQ-064](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-064). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-064.py
```

`i-064.py`:

```python
"""SYS-REQ-064: the owner's pull request with a commit that has no parent fails, and that commit is not scanned.

A throwaway repository beside the checkout: `main` has one commit (the base); the head is a commit with no parent that
adds partners/owner/notes.md holding an e-mail address, which a scan would report."""
import os
import subprocess
import sys
import tempfile

ENV = {**os.environ, "GIT_CONFIG_GLOBAL": "/dev/null", "GIT_CONFIG_NOSYSTEM": "1",
       "GIT_AUTHOR_NAME": "Owner", "GIT_AUTHOR_EMAIL": "owner@example.invalid", "GIT_AUTHOR_DATE": "2026-12-04T12:00:00Z",
       "GIT_COMMITTER_NAME": "Owner", "GIT_COMMITTER_EMAIL": "owner@example.invalid",
       "GIT_COMMITTER_DATE": "2026-12-04T12:00:00Z"}


def git(repo, *args):
    return subprocess.run(["git", "-C", repo, *args], env=ENV, check=True, capture_output=True, text=True).stdout.strip()


def write(repo, path, text):
    os.makedirs(os.path.dirname(os.path.join(repo, path)) or repo, exist_ok=True)
    with open(os.path.join(repo, path), "w", encoding="ascii", newline="\n") as f:
        f.write(text)


with tempfile.TemporaryDirectory(dir="..") as repo:
    git(repo, "init", "-q", "-b", "main")
    write(repo, "README.md", "base\n")
    git(repo, "add", "-A")
    git(repo, "commit", "-q", "-m", "base")
    base = git(repo, "rev-parse", "HEAD")
    git(repo, "checkout", "-q", "--orphan", "root")
    write(repo, "partners/owner/notes.md", "contact: someone@example.com\n")
    git(repo, "add", "-A")
    git(repo, "commit", "-q", "-m", "a commit with no parent")
    head = git(repo, "rev-parse", "HEAD")
    print(f"base {base[:7]}, head {head[:7]}, parents of the head: {git(repo, 'rev-list', '--parents', '-n', '1', head).split()[1:]}")
    r = subprocess.run([sys.executable, "-B", "tools/partner_check.py", "--author", "svelderrainruiz", "--author-type", "User",
                        "--author-permission", "admin", "--owner", "svelderrainruiz", "--base", base, "--head", head,
                        "--repo", repo], capture_output=True, text=True)
    print(r.stdout + r.stderr, end="")
    print(f"exit {r.returncode}")
```

Output:

```
base 642443b, head cf77c66, parents of the head: []
author "svelderrainruiz": the repository owner
commit cf77c66: a commit with no parent, which is not checked; rebase the branch on the base branch
1 finding; PARTNERS.md says what a partner's pull request may hold
exit 1
```


### I-065: a file the owner adds under partners

Row: [SYS-REQ-065](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-065). Ran on the workstation; exit code 0.

```
$ PYTHONPATH=. python3 -B ../inspect/i-065.py
```

`i-065.py`:

```python
"""SYS-REQ-065: the check scans a file that the owner's commit adds under partners/.

A throwaway repository beside the checkout: the base commit, then one commit (one parent) that adds
partners/owner-notes.md with an e-mail address on line 1."""
import os
import subprocess
import sys
import tempfile

ENV = {**os.environ, "GIT_CONFIG_GLOBAL": "/dev/null", "GIT_CONFIG_NOSYSTEM": "1",
       "GIT_AUTHOR_NAME": "Owner", "GIT_AUTHOR_EMAIL": "owner@example.invalid", "GIT_AUTHOR_DATE": "2026-12-04T12:00:00Z",
       "GIT_COMMITTER_NAME": "Owner", "GIT_COMMITTER_EMAIL": "owner@example.invalid",
       "GIT_COMMITTER_DATE": "2026-12-04T12:00:00Z"}


def git(repo, *args):
    return subprocess.run(["git", "-C", repo, *args], env=ENV, check=True, capture_output=True, text=True).stdout.strip()


def write(repo, path, text):
    os.makedirs(os.path.dirname(os.path.join(repo, path)) or repo, exist_ok=True)
    with open(os.path.join(repo, path), "w", encoding="ascii", newline="\n") as f:
        f.write(text)


with tempfile.TemporaryDirectory(dir="..") as repo:
    git(repo, "init", "-q", "-b", "main")
    write(repo, "README.md", "base\n")
    git(repo, "add", "-A")
    git(repo, "commit", "-q", "-m", "base")
    base = git(repo, "rev-parse", "HEAD")
    write(repo, "partners/owner-notes.md", "contact: someone@example.com\n")
    git(repo, "add", "-A")
    git(repo, "commit", "-q", "-m", "owner notes")
    head = git(repo, "rev-parse", "HEAD")
    print(f"base {base[:7]}, head {head[:7]}")
    r = subprocess.run([sys.executable, "-B", "tools/partner_check.py", "--author", "svelderrainruiz", "--author-type", "User",
                        "--owner", "svelderrainruiz", "--base", base, "--head", head, "--repo", repo],
                       capture_output=True, text=True)
    print(r.stdout + r.stderr, end="")
    print(f"exit {r.returncode}")
```

Output:

```
base 642443b, head 0f04b71
author "svelderrainruiz": the repository owner
commit 0f04b71: "partners/owner-notes.md" line 1: an e-mail address
1 finding; PARTNERS.md says what a partner's pull request may hold
exit 1
```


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

