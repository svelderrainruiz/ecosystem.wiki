# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 18 of 23)

### I-056b: the sensitive-string scan

Row: [SYS-REQ-056](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-056). Ran on the laptop in the branch's checkout at `3806900`; exit code 0. `SCAN_WORDS` held nine words: the laptop's host name, a part of the workstation's host name, the operator's user names on both hosts, the workstation's four IPv4 addresses (its SSH address among them) and one organisation name.

```
> $env:SCAN_WORDS='<the nine words>'; python -B ..\inspect\i-056b.py 7413821 3806900
```

`i-056b.py`:

```python
"""SYS-REQ-056: the sensitive-string scan of the lines a change adds, and of the committed example configuration.

Usage: python3 i-056b.py BASE HEAD. SCAN_WORDS holds the operator's real host names, user names and addresses, comma-separated;
it is set only in the shell that runs the scan, so they are not published here. Each check prints its hits, then its count.
"""
import os
import re
import subprocess
import sys

base, head = sys.argv[1], sys.argv[2]
words = [w for w in os.environ.get("SCAN_WORDS", "").split(",") if w]
diff = subprocess.run(["git", "diff", "--unified=0", f"{base}..{head}"], capture_output=True, text=True, check=True).stdout
added = [line[1:] for line in diff.splitlines() if line.startswith("+") and not line.startswith("+++")]
example = subprocess.run(["git", "show", f"{head}:concentrator/concentrator.example.json"], capture_output=True, text=True,
                         check=True).stdout.splitlines()
ALLOWED_HOSTS = ("127.0.0.1", "localhost", "github.com", "api.github.com")
CHECKS = {
    "an operator word from SCAN_WORDS": lambda t: [w for w in words if w.lower() in t.lower()],
    "an IPv4 address other than 127.0.0.1": lambda t: re.findall(r"\b(?!127\.0\.0\.1\b)\d{1,3}(?:\.\d{1,3}){3}\b", t),
    "an e-mail address (systemd unit names such as postgresql@16-main.service excluded)":
        lambda t: [m for m in re.findall(r"[\w.+-]+@[\w-]+(?:\.[\w-]+)+", t) if not m.endswith(".service")],
    "a profile or home path": lambda t: re.findall(r"(?i)[a-z]:[\\\\/]+users[\\\\/]|/home/|/Users/", t),
    "a URL host outside .example": lambda t: [h for h in re.findall(r"https?://([^/:\s\"'`)]+)", t)
                                             if not h.endswith(".example") and h not in ALLOWED_HOSTS],
}
print(f"{len(words)} operator words; {len(added)} added lines in {base}..{head}; {len(example)} lines in concentrator.example.json")
for what, find in CHECKS.items():
    for source, lines in (("added", added), ("example", example)):
        hits = [hit for line in lines for hit in find(line)]
        for hit in hits:
            print(f"  {source}: {what}: {hit}")
        print(f"{source}: {what}: {len(hits)}")
```

Output:

```
9 operator words; 899 added lines in 7413821..3806900; 20 lines in concentrator.example.json
added: an operator word from SCAN_WORDS: 0
example: an operator word from SCAN_WORDS: 0
added: an IPv4 address other than 127.0.0.1: 0
example: an IPv4 address other than 127.0.0.1: 0
added: an e-mail address (systemd unit names such as postgresql@16-main.service excluded): 0
example: an e-mail address (systemd unit names such as postgresql@16-main.service excluded): 0
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
  added: a profile or home path: /home/
  added: a profile or home path: /Users/
added: a profile or home path: 32
example: a profile or home path: 0
added: a URL host outside .example: 0
example: a URL host outside .example: 0
```

The thirty-two profile-or-home-path hits come from sixteen added lines, all on this page: the check's own pattern in the copy of this script, the earlier output of this scan, and the sentences that explain it. `git diff --unified=0 7413821..3806900 -- . ':!docs/installer-spec/syrs-evidence.md'` has no added line with either string. Without the exclusion, the e-mail check finds `postgresql@16-main.service` five times in the added test lines, a systemd unit name.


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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

