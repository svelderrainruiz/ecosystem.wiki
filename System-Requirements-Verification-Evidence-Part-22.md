# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 22 of 24)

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

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

