# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 22 of 23)

### I-027a: the workstation inventory

Rows: [SYS-REQ-027](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-027), [SYS-REQ-028](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-028), [SYS-REQ-030](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-030), [SYS-REQ-031](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-031), [SYS-REQ-035](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-035), [SYS-REQ-042](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-042), [SYS-REQ-044](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-044). Ran on the workstation on 2026-12-05, piped over SSH from the laptop and removed afterwards; exit code 0. `r` prints each command after `$ `, then its output with the home folder shortened to `~` and the user name of the data disk's mount replaced with `<redacted>`.

```
$ bash ~/.cache/i-027a.sh
```

`i-027a.sh`:

```bash
# SYS-REQ-026 to 045, batch 5: the workstation inventory. Read-only: systemctl, journalctl, ss, ollama, curl GET, find.
# The home folder is shortened to ~ and the user name of the data mount replaced with <redacted>.
r() { echo "\$ $*"; eval "$*" 2>&1 | sed -E "s#$HOME#~#g; s#/run/media/[^/]+/#/run/media/<redacted>/#g"; }
date -u +%FT%TZ
r 'systemctl list-units --all --no-pager --legend=no "open-webui*" "owui-*" "ollama*" "*doc-sync*"'
r 'systemctl list-unit-files --no-pager --legend=no "*doc-sync*" | wc -l'
r 'systemctl --user list-unit-files --no-pager --legend=no "*doc-sync*" | wc -l'
r 'find /etc/systemd /opt /usr/local/bin ~/.config/systemd ~/.local/bin -iname "*doc-sync*" 2>/dev/null | wc -l'
r 'crontab -l 2>/dev/null | grep -ci doc-sync'
r 'systemctl list-timers --all --no-pager --legend=no "owui-*"'
r 'systemctl cat owui-healthcheck.timer --no-pager | grep -E "^On|^Persistent"'
r 'systemctl cat owui-healthcheck.service --no-pager | grep -E "^ExecStart"'
r 'journalctl -u owui-healthcheck.service --no-pager -n 6 -o short-iso | grep "healthcheck:" | cut -d" " -f1,4-'
r 'systemctl show open-webui.service -p ActiveState -p SubState --no-pager'
r 'grep -oE "^OLLAMA_BASE_URL=[^ ]*" /run/media/*/Data1/open-webui-0134/open-webui.env'
r 'curl -s -m 5 http://10.211.0.1:8080/api/version; echo'
r 'curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/api/version'
r 'ss -ltnH "( sport = :11435 or sport = :11436 or sport = :11437 or sport = :11434 )" | awk "{print \$4}" | sort -u'
r 'systemctl is-active ollama.service'
r 'OLLAMA_HOST=127.0.0.1:11435 ollama list'
r 'for m in qwen2.5vl:3b gemma4:e4b; do echo "$m: $(OLLAMA_HOST=127.0.0.1:11435 ollama show $m | sed -n "/Capabilities/,/^$/p" | tail -n +2 | xargs)"; done'
r 'python3 --version; python3 -c "import importlib.util as u; print(\"nptdms importable:\", u.find_spec(\"nptdms\") is not None)"'
r 'for r in ~ /run/media/*/Data1; do find "$r" -maxdepth 7 \( -name "northstar*.tdms" -o -iname "*bake*off*" -o -iname "*bakeoff*" -o -iname "*test-set*" -o -iname "*label*.json*" \) -not -path "*/node_modules/*" 2>/dev/null; done | sed -E "s#.*/\.copilot/session-state/.*#(a file of a Copilot session-state folder)#; s#.*/##" | sort | uniq -c'
r 'cd ~/lba-200/test/fixtures/tdms/wei05-golden && git -C ~/lba-200 rev-parse HEAD && find . -type f | sort | xargs sha256sum | cut -c1-12,65-'
r 'sed -n 1,6p ~/.local/state/ecosystem-control/kpi-report.txt'
r 'cd ~/svelderrainruiz/projectbuddy && git rev-parse HEAD && python3 -c "import json; d = json.load(open(\"tools/north-star-a4/pilot-labels.json\")); print(sorted(d), sorted({k for v in d.values() for x in v for k in x}))"'
```

Output:

```
2026-12-05T01:46:00Z
$ systemctl list-units --all --no-pager --legend=no "open-webui*" "owui-*" "ollama*" "*doc-sync*"
  open-webui.service       loaded active   running Open WebUI (research transport instance, admitted-IP only)
  owui-healthcheck.service loaded inactive dead    Hourly healthcheck for the Open WebUI intelligence-platform personas
  owui-healthcheck.timer   loaded active   waiting Run the Open WebUI healthcheck hourly
$ systemctl list-unit-files --no-pager --legend=no "*doc-sync*" | wc -l
0
$ systemctl --user list-unit-files --no-pager --legend=no "*doc-sync*" | wc -l
0
$ find /etc/systemd /opt /usr/local/bin ~/.config/systemd ~/.local/bin -iname "*doc-sync*" 2>/dev/null | wc -l
0
$ crontab -l 2>/dev/null | grep -ci doc-sync
0
$ systemctl list-timers --all --no-pager --legend=no "owui-*"
Fri 2026-12-04 19:01:14 MST 15min Fri 2026-12-04 18:01:14 MST 44min ago owui-healthcheck.timer owui-healthcheck.service
$ systemctl cat owui-healthcheck.timer --no-pager | grep -E "^On|^Persistent"
OnBootSec=5min
OnUnitActiveSec=1h
Persistent=true
$ systemctl cat owui-healthcheck.service --no-pager | grep -E "^ExecStart"
ExecStart=/usr/bin/python3 /opt/owui-maintenance/owui-healthcheck.py
$ journalctl -u owui-healthcheck.service --no-pager -n 6 -o short-iso | grep "healthcheck:" | cut -d" " -f1,4-
2026-12-04T18:01:48-07:00 healthcheck: wei04-coder ok=True 5.2s
2026-12-04T18:01:48-07:00 healthcheck: wei05-coder ok=True 3.2s
2026-12-04T18:01:48-07:00 healthcheck: wei06-coder ok=True 4.0s
2026-12-04T18:01:48-07:00 healthcheck: alw-judge-helper ok=True 22.0s
$ systemctl show open-webui.service -p ActiveState -p SubState --no-pager
ActiveState=active
SubState=running
$ grep -oE "^OLLAMA_BASE_URL=[^ ]*" /run/media/*/Data1/open-webui-0134/open-webui.env
OLLAMA_BASE_URL=http://127.0.0.1:11435
$ curl -s -m 5 http://10.211.0.1:8080/api/version; echo
{"version":"0.13.4","deployment_id":""}
$ curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/api/version
000
$ ss -ltnH "( sport = :11435 or sport = :11436 or sport = :11437 or sport = :11434 )" | awk "{print \$4}" | sort -u
10.211.0.1%enp134s0:11435
127.0.0.1:11435
127.0.0.1:11436
127.0.0.1:11437
$ systemctl is-active ollama.service
inactive
$ OLLAMA_HOST=127.0.0.1:11435 ollama list
NAME                                  ID              SIZE      MODIFIED    
gemma4:e4b                            dc35e8d9c606    6.6 GB    4 days ago     
projectbuddy-cpu:qwen3-14b-t16        566ceaaf00b2    9.3 GB    2 weeks ago    
qwen3:14b                             bdbd181c33f2    9.3 GB    2 weeks ago    
projectbuddy-cpu:qwen3-30b-a3b-t16    66e19a96603f    18 GB     2 weeks ago    
bespoke-minicheck:latest              66607904c165    4.7 GB    2 weeks ago    
qwen3:30b-a3b                         ad815644918f    18 GB     2 weeks ago    
qwen3:8b                              500a1f067a9f    5.2 GB    2 weeks ago    
projectbuddy:0.1-qwen2.5-7b           c9cb1607f6eb    4.7 GB    2 weeks ago    
qwen2.5vl:3b                          fb90415cde1e    3.2 GB    3 weeks ago    
qwen3-vl:4b                           a1b29c246319    3.3 GB    3 weeks ago    
qwen3-vl:2b                           0635d9d857d4    1.9 GB    3 weeks ago    
llama3.1:8b                           46e0c10c039e    4.9 GB    3 weeks ago    
qwen2.5-coder:7b                      dae161e27b0e    4.7 GB    3 weeks ago    
qwen2.5:7b                            845dbda0ea48    4.7 GB    3 weeks ago    
$ for m in qwen2.5vl:3b gemma4:e4b; do echo "$m: $(OLLAMA_HOST=127.0.0.1:11435 ollama show $m | sed -n "/Capabilities/,/^$/p" | tail -n +2 | xargs)"; done
qwen2.5vl:3b: completion vision
gemma4:e4b: completion vision audio tools thinking
$ python3 --version; python3 -c "import importlib.util as u; print(\"nptdms importable:\", u.find_spec(\"nptdms\") is not None)"
Python 3.14.4
nptdms importable: False
$ for r in ~ /run/media/*/Data1; do find "$r" -maxdepth 7 \( -name "northstar*.tdms" -o -iname "*bake*off*" -o -iname "*bakeoff*" -o -iname "*test-set*" -o -iname "*label*.json*" \) -not -path "*/node_modules/*" 2>/dev/null; done | sed -E "s#.*/\.copilot/session-state/.*#(a file of a Copilot session-state folder)#; s#.*/##" | sort | uniq -c
     12 (a file of a Copilot session-state folder)
     15 pilot-labels.json
$ cd ~/lba-200/test/fixtures/tdms/wei05-golden && git -C ~/lba-200 rev-parse HEAD && find . -type f | sort | xargs sha256sum | cut -c1-12,65-
bd919051f724be4de15459a8df29fa80d7abc630
2fc120c2832c  ./golden.json
584f97979cf0  ./input/frame-00001.png
d70ae31eea8b  ./input/frame-00002.png
6d089174832b  ./input/frame-00003.png
ac6e783a4f74  ./input/frame-00004.png
8c60504ded33  ./README.md
eb79d94580ef  ./wei05-series/images-00001.tdms
fdee165eafbe  ./wei05-series/images-00001.tdms_index
$ sed -n 1,6p ~/.local/state/ecosystem-control/kpi-report.txt
kpi report, window 7 days ending 2026-11-30T07:01Z
chores_run: 1008
chores_by_name: burn-alarm=1007, kpi-report=1
agent_calls_avoided: 1008 (includes a lower bound)
share_of_recurring_calls: 0.0343
operator_interrupts: 17
$ cd ~/svelderrainruiz/projectbuddy && git rev-parse HEAD && python3 -c "import json; d = json.load(open(\"tools/north-star-a4/pilot-labels.json\")); print(sorted(d), sorted({k for v in d.values() for x in v for k in x}))"
0611fc21440acf7d3242743eb0502dba6b26cf42
['TEST-109', 'TEST-111', 'TEST-118', 'TEST-119'] ['claim', 'kind', 'label', 'reason']
```


### I-041a: the workstation's Open WebUI personas and Knowledge bases

Rows: [SYS-REQ-027](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-027), [SYS-REQ-028](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-028), [SYS-REQ-041](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-041), [SYS-REQ-042](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-042). Ran on the workstation on 2026-12-05, read from standard input; exit code 0. It sends only GETs, with the token that the hourly healthcheck already reads; the token is never printed. Open WebUI listens only on `10.211.0.1:8080`, not on `127.0.0.1` (I-027a). Each Knowledge base is shown with its name, file count and times and the first 12 hexadecimal digits of one SHA-256 over the sorted SHA-256 values that Open WebUI stores for its files, joined by newlines; no file name is shown, because some Knowledge bases hold documents of private repositories.

```
$ python3 - < i-041a.py
```

`i-041a.py`:

```python
# SYS-REQ-027, 028, 041, 043: the workstation's Open WebUI personas (workspace models) and Knowledge bases.
# Read-only GETs with the token the hourly healthcheck already uses; the token is never printed.
# Per Knowledge base it prints only its name, file count and times, and one SHA-256 over its files' sorted hashes;
# no file name, because some Knowledge bases hold documents of private repositories.
import datetime, hashlib, json, pathlib, urllib.request

BASE = "http://10.211.0.1:8080"
TOKEN = pathlib.Path("/etc/owui-commander.token").read_text(encoding="utf-8").strip()


def get(path):
    request = urllib.request.Request(BASE + path, headers={"Authorization": "Bearer " + TOKEN})
    with urllib.request.urlopen(request, timeout=30) as response:
        return json.load(response)


def utc(seconds):
    return datetime.datetime.fromtimestamp(seconds, datetime.UTC).strftime("%Y-%m-%dT%H:%MZ")


print("version", get("/api/version")["version"])
kbs = {k["id"]: k for k in get("/api/v1/knowledge/")["items"]}
models = get("/api/v1/models/list")
print(f"workspace models: {models['total']}")
for m in models["items"]:
    meta = m.get("meta") or {}
    caps = meta.get("capabilities") or {}
    names = [kbs.get(k.get("id"), {}).get("name", k.get("id")) for k in meta.get("knowledge") or []]
    print(f"  {m['id']}: created {utc(m['created_at'])}, base {m['base_model_id']}, vision {caps.get('vision')}, knowledge {names}, params {sorted((m.get('params') or {}).keys())}")
base_ids = sorted(d["id"] for d in get("/api/models")["data"] if "base_model_id" not in (d.get("info") or {}) or not d["info"].get("base_model_id"))
print(f"base models offered: {len(base_ids)}")
print(f"knowledge bases: {len(kbs)}")
for k in kbs.values():
    files = get(f"/api/v1/knowledge/{k['id']}/files")
    hashes = sorted(f.get("hash") or (f.get("meta") or {}).get("file_hash") or "" for f in files["items"])
    aggregate = hashlib.sha256("\n".join(hashes).encode("ascii")).hexdigest()[:12]
    print(f"  {k['name']}: created {utc(k['created_at'])}, updated {utc(k['updated_at'])}, file_count {k['file_count']}, listed {len(files['items'])} of {files['total']}, files without a hash {hashes.count('')}, sha256 of the sorted file hashes {aggregate}")
```

Output:

```
version 0.13.4
workspace models: 4
  alw-judge-helper: created 2026-11-30T17:37Z, base qwen3:8b, vision None, knowledge ['alw-judge-docs'], params ['system']
  wei05-coder: created 2026-11-30T16:02Z, base qwen2.5-coder:7b, vision None, knowledge ['wei05-docs'], params ['system']
  wei06-coder: created 2026-11-30T16:02Z, base qwen2.5-coder:7b, vision None, knowledge ['wei06-docs'], params ['system']
  wei04-coder: created 2026-11-30T16:02Z, base qwen2.5-coder:7b, vision None, knowledge ['wei04-docs'], params ['system']
base models offered: 14
knowledge bases: 4
  alw-judge-docs: created 2026-11-30T17:35Z, updated 2026-11-30T17:35Z, file_count 6, listed 6 of 6, files without a hash 0, sha256 of the sorted file hashes 776bfc218914
  wei06-docs: created 2026-11-30T16:00Z, updated 2026-11-30T16:00Z, file_count 4, listed 4 of 4, files without a hash 0, sha256 of the sorted file hashes 11b469d5aa07
  wei05-docs: created 2026-11-30T16:00Z, updated 2026-11-30T16:00Z, file_count 4, listed 4 of 4, files without a hash 0, sha256 of the sorted file hashes ae6f13595536
  wei04-docs: created 2026-11-30T16:00Z, updated 2026-11-30T16:00Z, file_count 9, listed 9 of 9, files without a hash 0, sha256 of the sorted file hashes 52056685ebb4
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

