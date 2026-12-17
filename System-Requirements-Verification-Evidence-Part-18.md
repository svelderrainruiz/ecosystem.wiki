# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 18 of 24)

## DRS intake runs

- D-1, the laptop (Windows, Node 24, Python 3.14.4), on 2026-12-08: a detached worktree of DRS at `v0.2.0` (`git rev-parse HEAD` prints `d6daafdfe034ea9376426bc4a9fe0f4803c2116b739444c83a4348f0f89ab714`), then `npm ci`, `npm test` and `python -m unittest discover -s tests`. `npm test`: 551 tests, 545 pass, 0 fail, 6 skipped. The per-case results were recorded again with `node --test --test-reporter=tap "test/*.test.mjs"`, which gives the same counts. The six skips are Windows limits:
  - the T-023 E7 FIFO case (FIFOs);
  - two stages of a T-023 E7 report case (a folder holding an open file cannot be renamed);
  - the requirements snapshot-symlink case (symbolic links);
  - two T-023 P4 subcases (a file symbolic link; an owner-unwritable folder).

  None is a T-005, T-007, T-009 to T-014, T-018, T-019 or T-024 case, and each passes in D-2. The Python suite: 46 tests, OK, 2 skipped.
- D-2: DRS's CI on the tag commit: [`tests`](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/actions/runs/47996629964/job/147241460934), [`data-boundary`](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/actions/runs/47996630006/job/147241461440), `wiki-validate`, `consumer-check` and CodeQL are `success`, and the commit statuses `drs/A5` and `drs/A6` are `success`. `tests` (Linux) has 551 tests: 509 pass, 0 fail and 42 skipped. Of the skips, 40 are DIAdem/WSH-only or other Windows-only cases:
  - 33 run only on Windows, among them the DIAdem scripts that run under `cscript.exe`;
  - 3 need a directory junction;
  - 2 need Windows PowerShell;
  - 1 needs an open file that Windows refuses to replace;
  - 1 needs a local Windows path for the `-Tdms` route.

  The other 2 are the npTDMS cross-checks (no Python with npTDMS on the runner). Each of the 42 passes in D-1.
- D-3: `gh release download v0.2.0` of DRS. `diadem-reviewer-station-v0.2.0.zip` (215360 bytes) has SHA-256 `e787a34d1e5f05c86147a50f9e9749d3b4a2364332adc86bd7778cacdbcfeab3`, the line that `SHA256SUMS` gives it. It holds 54 entries, exactly the `FILES` list of `tools/package_release.py` at the tag, with the extensions `.json`, `.md`, `.mjs`, `.ps1`, `.vbs` and none (`LICENSE`). No entry is under `test/` or `tests/`, and none is a `.dll`, `.exe`, `.chm`, `.pdf`, `.msi`, `.vi`, `.lvlib`, `.tdm`, `.tdms` or `.nipkg` file.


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


### I-053b: each value of the workstation section has its own state

Row: [SYS-REQ-053](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-053). Ran on the workstation at `aa95153`; exit code 0. The first answer is the one quoted in [ecosystem#49](https://github.com/svelderrainruiz/ecosystem/issues/49).

```
$ PYTHONPATH=. python3 -B ../inspect/i-053b.py
```

`i-053b.py`:

```python
"""SYS-REQ-053: each value of the workstation section has its own state, for the answer of ecosystem#49 and two others."""
import json

from concentrator import collectors

ANSWERS = {
    "issue 49": "@@owui\n@@pg\n@@ollama\n{\"version\":\"0.9\"}\n@@df\nFilesystem Size Used Avail Use% Mounted\n/dev/sda1 100G 50G 50G 50% /\n",
    "inactive": "@@owui\ninactive\n@@pg\npostgresql.service loaded failed failed PostgreSQL RDBMS\n@@ollama\ncurl exit 7\n@@df\n",
    "active": "@@owui\nactive\n@@pg\npostgresql.service loaded active exited PostgreSQL RDBMS\n@@ollama\n{\"version\":\"0.12.3\"}\n"
              "@@df\nFilesystem Size Used Avail Use% Mounted\n/dev/nvme0n1p2 1.8T 700G 1.1T 40% /\n",
}
for name, out in ANSWERS.items():
    print(name, json.dumps(collectors.parse_remote(out)))
```

Output:

```
issue 49 {"owui_unit": {"state": "unknown", "reason": "no answer from systemctl is-active"}, "postgres": {"state": "unknown", "reason": "no postgresql unit"}, "ollama": {"state": "ok", "version": "0.9"}, "disk_root": {"state": "ok", "size": "100G", "used": "50G", "avail": "50G", "use": "50%"}}
inactive {"owui_unit": {"state": "unknown", "reason": "systemctl is-active printed inactive, not active", "status": "inactive"}, "postgres": [{"state": "unknown", "reason": "postgresql.service is failed, not active", "unit": "postgresql.service", "active": "failed"}], "ollama": {"state": "unknown", "reason": "Ollama at 127.0.0.1:11434 on the workstation did not answer (curl exit 7: nothing answers on that port)"}, "disk_root": {"state": "unknown", "reason": "df -h / printed no usable line"}}
active {"owui_unit": {"state": "ok", "status": "active"}, "postgres": [{"state": "ok", "unit": "postgresql.service", "active": "active"}], "ollama": {"state": "ok", "version": "0.12.3"}, "disk_root": {"state": "ok", "size": "1.8T", "used": "700G", "avail": "1.1T", "use": "40%"}}
```


### I-056: the command run on the workstation

Row: [SYS-REQ-056](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-056). Ran on the workstation at `9c772d6`, and again at `aa95153` with the same output; exit code 0.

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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

