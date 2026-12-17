# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 23 of 24)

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


### I-043a: the healthcheck passes the Knowledge base field

Rows: [SYS-REQ-043](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-043). Ran on the workstation on 2026-12-05, as I-027a; exit code 0.

```
$ bash ~/.cache/i-043a.sh
```

`i-043a.sh`:

```bash
r() { echo "\$ $*"; eval "$*" 2>&1 | sed -E "s#$HOME#~#g; s#/run/media/[^/]+/#/run/media/<redacted>/#g"; }
date -u +%FT%TZ
r 'sha256sum /opt/owui-maintenance/owui-healthcheck.py'
r 'grep -n "\"files\"\|/api/chat/completions" /opt/owui-maintenance/owui-healthcheck.py'
```

Output:

```
2026-12-05T01:57:54Z
$ sha256sum /opt/owui-maintenance/owui-healthcheck.py
66d7fda3765303affc44216426eb5108e0794ae5ef9dd63ad3b7216fadbbb941  /opt/owui-maintenance/owui-healthcheck.py
$ grep -n "\"files\"\|/api/chat/completions" /opt/owui-maintenance/owui-healthcheck.py
29:        "files": [{"type": "collection", "id": persona["kb"]}],
33:        f"{BASE_URL}/api/chat/completions", data=body, method="POST",
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

