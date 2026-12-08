# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 19 of 23)

### I-056c: the html copy refused on a real network drive, a UNC path and OneDrive

Row: [SYS-REQ-056](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-056). Ran on the laptop (Windows, Python 3.14.4) at `3806900`, from the branch's checkout; exit code 0; its output is the same as at `9d753eb`, `ef41e0c`, `95ea148`, `b445b6b`, `fc7d32b`, `2ced973`, `bf7a831`, `65ecea8`, `065db2a`, `5aa0fcb`, `eafd40d` and `ab3fb40`. `Y:` was mapped before it and removed after it with `net use Y: /delete`. It runs `status --html` through `cli.main`, the command's own entry point, with a fresh configuration in a temporary folder on `C:`. The name of the laptop's share is replaced by `<share>` here, in the command and the output, and the script itself prints the temporary folder as `<temp>`, the OneDrive folder as `%OneDrive%` and the folder that `%OneDrive%` names for its last two paths as `<OneDrive-temp>`; nothing else was changed.

```
> net use Y: \\127.0.0.1\<share> /persistent:no
> $env:SHARE='<share>'; $env:PYTHONPATH='.'; python -B ..\inspect\i-056c.py
> net use Y: /delete
```

`i-056c.py`:

```python
r"""SYS-REQ-056: `status --html` through the real command, with Windows' real drive types and paths, on the laptop.

Before it: `net use Y: \\127.0.0.1\%SHARE% /persistent:no` maps a share of the laptop itself as the network drive Y:.
SHARE holds that share's name. The output shows it as <share>, the temporary folder (on C:) as <temp> and the OneDrive
folder as %OneDrive%. Each refused path must exit 2 with nothing written; `\\?\C:\<temp>\y.html` must be written.
Last, %OneDrive% points at a fresh folder <temp>\OneDrive-temp, shown as <OneDrive-temp>, and a `\\?\` and a `\??\` path
into it must each exit 2 with nothing written."""
import contextlib
import io
import json
import os
import pathlib
import tempfile

from concentrator import cli, config
from tests.test_concentrator import sample_doc

share = os.environ["SHARE"]
onedrive = os.environ.get("OneDrive", "")
for root in ("C:\\", "Y:\\"):
    print(f"drive_type({root!r}) = {cli.drive_type(root)}")
with tempfile.TemporaryDirectory() as made:
    tmp = os.path.realpath(made)
    assert tmp[:3].upper() == "C:\\", "the temporary folder must be on C:"
    synced = os.path.join(tmp, "OneDrive-temp")
    os.mkdir(synced)
    hidden = {synced: "<OneDrive-temp>", tmp[3:]: "<temp>", made[3:]: "<temp>", share: "<share>"}
    if onedrive:
        hidden[onedrive] = "%OneDrive%"

    def show(text):
        for real, shown in hidden.items():
            text = text.replace(real, shown)
        return text

    cfg = pathlib.Path(tmp) / "concentrator.json"
    cfg.write_text(json.dumps({"serve_port": 8799}), encoding="utf-8")
    os.environ[config.CONFIG_ENV] = str(cfg)
    status, local = pathlib.Path(tmp) / "status", pathlib.Path(tmp) / "y.html"
    refused = ["Y:\\status.html", f"\\\\127.0.0.1\\{share}\\status.html", os.path.join(onedrive, "status.html"),
               f"\\??\\UNC\\localhost\\C$\\{tmp[3:]}\\y.html", f"\\??\\GLOBALROOT\\Device\\Mup\\localhost\\C$\\{tmp[3:]}\\y.html",
               "\\\\?\\GLOBALROOT\\Device\\Mup\\server\\share\\s.html"]
    def refuse(target):
        err = io.StringIO()
        with contextlib.redirect_stderr(err):
            rc = cli.main(["status", "--html", target], out=io.StringIO(), collect_all=lambda c: 1 / 0)
        print(f"exit {rc}: {show(err.getvalue()).rstrip()}")

    for target in refused:
        refuse(target)
        print(f"  <temp>\\y.html exists: {local.exists()}; status folder exists: {status.exists()}")
    target = f"\\\\?\\{tmp}\\y.html"
    err = io.StringIO()
    with contextlib.redirect_stderr(err):
        rc = cli.main(["status", "--html", target], out=io.StringIO(), collect_all=lambda c: sample_doc())
    print(f"exit {rc}: --html {show(target)} {show(err.getvalue()).rstrip() or '(nothing on stderr)'}")
    print(f"  <temp>\\y.html exists: {local.exists()}; status folder holds: {sorted(p.name for p in status.iterdir())}")
    os.environ["OneDrive"] = synced
    before = sorted((p.name, p.stat().st_mtime_ns) for p in status.iterdir())
    for target in (f"\\\\?\\{synced}\\long.html", f"\\??\\{synced}\\nt.html"):
        refuse(target)
        print(f"  <OneDrive-temp> holds: {sorted(os.listdir(synced))}; status folder unchanged: "
              f"{sorted((p.name, p.stat().st_mtime_ns) for p in status.iterdir()) == before}")
```

Output:

```
drive_type('C:\\') = 3
drive_type('Y:\\') = 4
exit 2: HtmlPathError: --html Y:\status.html is on Y:, a network drive, so the page would leave the laptop; nothing was written
  <temp>\y.html exists: False; status folder exists: False
exit 2: HtmlPathError: --html \\127.0.0.1\<share>\status.html is a UNC path (\\server\share), so the page would leave the laptop; nothing was written
  <temp>\y.html exists: False; status folder exists: False
exit 2: HtmlPathError: --html %OneDrive%\status.html is inside the OneDrive folder of %OneDrive%, which syncs it off the laptop; nothing was written
  <temp>\y.html exists: False; status folder exists: False
exit 2: HtmlPathError: --html \??\UNC\localhost\C$\<temp>\y.html is a UNC path (\\server\share), so the page would leave the laptop; nothing was written
  <temp>\y.html exists: False; status folder exists: False
exit 2: HtmlPathError: --html \??\GLOBALROOT\Device\Mup\localhost\C$\<temp>\y.html is a device path that names no drive letter, so it may reach a network share; nothing was written
  <temp>\y.html exists: False; status folder exists: False
exit 2: HtmlPathError: --html \\?\GLOBALROOT\Device\Mup\server\share\s.html is a device path that names no drive letter, so it may reach a network share; nothing was written
  <temp>\y.html exists: False; status folder exists: False
exit 0: --html \\?\C:\<temp>\y.html (nothing on stderr)
  <temp>\y.html exists: True; status folder holds: ['status.html', 'status.json']
exit 2: HtmlPathError: --html \\?\<OneDrive-temp>\long.html is inside the OneDrive folder of %OneDrive%, which syncs it off the laptop; nothing was written
  <OneDrive-temp> holds: []; status folder unchanged: True
exit 2: HtmlPathError: --html \??\<OneDrive-temp>\nt.html is inside the OneDrive folder of %OneDrive%, which syncs it off the laptop; nothing was written
  <OneDrive-temp> holds: []; status folder unchanged: True
```

The two `\??\…\localhost\C$\<temp>\y.html` paths name the inspection's own temporary folder through the administrative share of `C:`, so a write through either would have created `<temp>\y.html`; it does not exist after either.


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

This ran before ecosystem#89. A later release's `SHA256SUMS` also lists `ecosystem-requirements.json` after the installer's line; the same script then downloads only the two kit files, and `verify` ignores that one line because the folder does not hold the snapshot.


### I-058: the persona prompt

Row: [SYS-REQ-058](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-058). Ran on the workstation; exit code 0.

```
$ git show 9c772d6:concentrator/persona.py | sed -n 48p
```

Output:

```
PROMPT = "Show the benchmark series"
```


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

