# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 19 of 23)

### I-059: the logon script checks the kit against its pins

Row: [SYS-REQ-059](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-059). Ran on the workstation; exit code 0.

```
$ pwsh -NoProfile -File ../inspect/i-059.ps1
```

`i-059.ps1`:

```powershell
# SYS-REQ-059: the sandbox logon script checks every kit file against the manifest again.
# Runs lines 18-26 of concentrator/sandbox/sandbox-logon.ps1, read from the checkout, against a kit of three files,
# with stub Step and Fail (the real ones also write a timestamp and stop a transcript).
$ErrorActionPreference = 'Stop'
$lines = Get-Content -LiteralPath 'concentrator/sandbox/sandbox-logon.ps1'
$check = $lines[17..25] -join "`n"
Write-Output 'lines 18-26:'
Write-Output $check
$scratch = Join-Path (Resolve-Path '..') 'i-059'
if (Test-Path $scratch) { Remove-Item -Recurse -Force $scratch }
$stubs = @'
function Step($m) { Write-Output $m }
function Fail($m) { Step "ERROR: $m"; exit 1 }
'@
$names = [ordered]@{ vsix = 'ext.vsix'; openssh = 'openssh.bin'; lbabus = 'lbabus.exe' }
foreach ($case in 'all three files as pinned', 'openssh.bin changed', 'openssh.bin missing') {
    $kit = Join-Path $scratch ($case -replace ' ', '-')
    New-Item -ItemType Directory -Force $kit | Out-Null
    $pins = foreach ($role in $names.Keys) {
        $p = Join-Path $kit $names[$role]
        Set-Content -NoNewline -LiteralPath $p -Value "content of $role"
        [ordered]@{ role = $role; name = $names[$role]; sha256 = (Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash.ToLowerInvariant() }
    }
    @{ files = @($pins) } | ConvertTo-Json -Depth 3 | Set-Content -LiteralPath (Join-Path $kit 'sandbox-kit.json')
    if ($case -eq 'openssh.bin changed') { Add-Content -LiteralPath (Join-Path $kit 'openssh.bin') -Value 'x' }
    if ($case -eq 'openssh.bin missing') { Remove-Item -LiteralPath (Join-Path $kit 'openssh.bin') }
    $script = Join-Path $scratch "$($case -replace ' ', '-').ps1"
    Set-Content -LiteralPath $script -Value ("`$Kit = '$kit'`n" + $stubs + "`n" + $check + "`n")
    $out = & pwsh -NoProfile -File $script
    Write-Output "${case}: exit ${LASTEXITCODE}: $($out -join ' | ')"
}
Remove-Item -Recurse -Force $scratch
```

Output:

```
lines 18-26:
$Pins = (Get-Content "$Kit\sandbox-kit.json" -Raw | ConvertFrom-Json).files
$File = @{}
foreach ($f in $Pins) {
    $p = Join-Path $Kit $f.name
    if (-not (Test-Path -LiteralPath $p -PathType Leaf)) { Fail "kit file $($f.name) is missing" }
    if ((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash -ne $f.sha256.ToUpperInvariant()) { Fail "kit file $($f.name) does not match its pin" }
    $File[$f.role] = $p
}
Step 'kit: every file matches its pin'
all three files as pinned: exit 0: kit: every file matches its pin
openssh.bin changed: exit 1: ERROR: kit file openssh.bin does not match its pin
openssh.bin missing: exit 1: ERROR: kit file openssh.bin is missing
```


### I-060a: the public view of a private release

Row: [SYS-REQ-060](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-060). Ran on the laptop at `321cac3`; exit code 0.

```
$ PYTHONPATH=. python -B ../inspect/i-060a.py
```

`i-060a.py`:

```python
"""SYS-REQ-060: the public view of a private repository's release `none`, `unknown` (with a reason) and `v1`.

With no visibility lookup every repository is private (masking.RepoMask fails closed)."""
from concentrator import masking, render

CFG = {"members": ["acme/secret"]}
shown = []
for release in ("none", "unknown", "v1"):
    row = {"repo": "acme/secret", "state": "ok", "release": release}
    if release == "unknown":
        row["release_reason"] = "gh api repos/acme/secret/releases/latest: HTTP 502 tag secret-v9.1"
    doc = {"sections": {"members": {"state": "ok", "rows": [row]}}}
    row = render.public(doc, masking.RepoMask(CFG))["sections"]["members"]["rows"][0]
    shown.append((row["repo"], render.release_label(row), sorted(row)))
print(shown)
```

Output:

```
[('PRIVATE_1', 'none', ['release', 'repo', 'state']), ('PRIVATE_1', 'unknown', ['release', 'repo', 'state']), ('PRIVATE_1', 'yes', ['release', 'repo', 'state'])]
```


### I-060b: the committed aliases

Row: [SYS-REQ-060](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-060). Ran on the workstation; exit code 0.

```
$ bash ../inspect/i-060b.sh
```

`i-060b.sh`:

```bash
# SYS-REQ-060: every place that sets public_aliases at 9c772d6 (tests excluded), and the two committed values.
git grep -n '"public_aliases"' 9c772d6 -- ':!tests'
git show 9c772d6:concentrator/README.md | sed -n 272,274p
git show 9c772d6:concentrator/concentrator.example.json | sed -n 15,16p
```

Output:

```
9c772d6:concentrator/README.md:272:"public_aliases": {
9c772d6:concentrator/concentrator.example.json:15:  "public_aliases": {"example-owner/member-example": {"name": "PROJECT_EXAMPLE",
9c772d6:concentrator/config.py:27:    "public_aliases": {},
9c772d6:concentrator/config.py:130:    check_aliases(cfg["public_aliases"])
9c772d6:concentrator/masking.py:69:    for repo, entry in ((cfg or {}).get("public_aliases") or {}).items():
"public_aliases": {
  "example-owner/member-example": {"name": "PROJECT_EXAMPLE", "abstract": "One line that tells an audience what the project is"}
}
  "public_aliases": {"example-owner/member-example": {"name": "PROJECT_EXAMPLE",
                                                      "abstract": "One line that tells an audience what the project is"}},
```


### I-061: the security protocol of the partner script

Row: [SYS-REQ-061](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-061). Ran on the workstation; exit code 0.

```
$ git show 9c772d6:concentrator/partner/install-lba.ps1 | sed -n 14p
```

Output:

```
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

