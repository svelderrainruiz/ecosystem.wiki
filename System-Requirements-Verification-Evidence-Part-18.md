# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 18 of 23)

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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

