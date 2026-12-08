# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 23 of 23)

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


### I-027b: the laptop inventory

Rows: [SYS-REQ-026](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-026), [SYS-REQ-027](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-027), [SYS-REQ-028](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-028), [SYS-REQ-029](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-029), [SYS-REQ-030](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-030), [SYS-REQ-031](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-031), [SYS-REQ-041](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-041), [SYS-REQ-045](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md#sys-req-045). Ran on the laptop on 2026-12-05 (PowerShell 7.6.10); exit code 0. `Probe` prints each command after `PS> `, then its output with the home folder shortened to `~` and the user and host names replaced with `<redacted>`. File names that match the bake-off, test-set and label patterns, other than `northstar*.tdms`, are counted and not listed, because the laptop holds customer documents; so are the files of `~\owui-experiment` and of the concentrator's canonical folder. The billing section is shown as its level only.

```
PS> pwsh -NoProfile -File i-027b.ps1
```

`i-027b.ps1`:

```powershell
# SYS-REQ-026 to 045, batch 5: the laptop inventory. Read-only; prints names, counts, versions, ports and hashes only.
# The home folder is shortened to ~, and the user and host names are replaced with <redacted>.
function Probe([string]$cmd) {
    "PS> $cmd"
    (Invoke-Expression $cmd 2>&1 | Out-String -Width 200).TrimEnd().Replace($env:USERPROFILE, '~').Replace($env:USERNAME, '<redacted>').Replace($env:COMPUTERNAME, '<redacted>')
}
(Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
Probe 'ollama --version'
Probe 'ollama list'
Probe 'foreach ($m in "qwen2.5vl:3b", "gemma4:e4b") { $null = (ollama show $m | Out-String) -match "(?s)Capabilities\s*\r?\n(.*?)\r?\n\s*\r?\n"; "${m}: " + (($Matches[1] -split "\s+" | Where-Object { $_ }) -join " ") }'
Probe 'Get-NetTCPConnection -State Listen -LocalPort 11434, 8080, 3000 -ErrorAction SilentlyContinue | ForEach-Object { "$($_.LocalAddress):$($_.LocalPort) $((Get-Process -Id $_.OwningProcess).ProcessName)" }'
Probe '"open-webui on PATH: " + [bool](Get-Command open-webui -ErrorAction SilentlyContinue); python -B -c "import importlib.util as u; print(''open_webui importable:'', u.find_spec(''open_webui'') is not None)"'
Probe '$u = [uri](Get-Content "$env:LOCALAPPDATA\Ecosystem\concentrator.json" -Raw | ConvertFrom-Json).thirdparty_owui_url; "thirdparty_owui_url: scheme $($u.Scheme), port $($u.Port), loopback $($u.IsLoopback)"'
Probe 'nvidia-smi --query-gpu=name,memory.total --format=csv,noheader'
Probe 'python -B -c "import sys, nptdms, numpy; print(sys.version.split()[0], ''nptdms'', nptdms.__version__, ''numpy'', numpy.__version__)"'
Probe '"EcosystemRunner uninstall key: " + (Test-Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\EcosystemRunner")'
Probe '$f = Get-ChildItem $env:USERPROFILE, D:\ -Recurse -Depth 6 -Force -File -ErrorAction SilentlyContinue -Include "northstar*.tdms", "*bakeoff*", "*bake-off*", "*test-set*", "*testset*", "*label*.json*" | Where-Object FullName -NotMatch "\\node_modules\\|\\\.git\\|\\\.copilot\\"; $n = @($f | Where-Object Name -Like "northstar*.tdms"); "northstar*.tdms: $($n.Count) files, largest $(($n | Measure-Object Length -Maximum).Maximum) bytes, outside a wei05-* or lba-* run folder: $(@($n | Where-Object FullName -NotMatch "\\(wei05|lba)-[^\\]+\\").Count)"; $n | ForEach-Object { (Get-FileHash $_.FullName).Hash.Substring(0, 12).ToLower() } | Group-Object -NoElement | ForEach-Object { "  $($_.Count) x sha256 $($_.Name)" }; "other matches (bake-off, test-set, testset or label file names): $(@($f | Where-Object Name -NotLike "northstar*.tdms").Count), not listed"'
Probe '(Get-ChildItem $env:USERPROFILE -Directory -Recurse -Depth 3 -Force -ErrorAction SilentlyContinue | Where-Object { $_.Name -match "knowledge|open-?webui|owui" -and $_.FullName -notmatch "\\node_modules\\|\\\.git\\|\\site-packages\\" }).FullName'
Probe '(Get-ChildItem "$env:USERPROFILE\owui-experiment" -Recurse -File).Count'
Probe 'Get-ChildItem "$env:LOCALAPPDATA\Ecosystem\canonical" -Recurse -File | Group-Object Extension -NoElement | ForEach-Object { "$($_.Count) $($_.Name)" }'
Probe '$s = Get-Content "$env:LOCALAPPDATA\Ecosystem\status\status.json" -Raw | ConvertFrom-Json; "$($s.date) $($s.time) view=$($s.view) version=$($s.version) billing=$($s.sections.billing | ConvertTo-Json -Compress)"'
```

Output:

```
2026-12-05T01:53:19Z
PS> ollama --version
ollama version is 0.40.16
Warning: client version is 0.40.19
PS> ollama list
NAME                           ID              SIZE      MODIFIED    
deepseek-v4.1-flash:cloud      4ac3801a8d7e    -         4 days ago     
gemma4:12b                     6114515d63c1    8.0 GB    6 days ago     
gemma4:e4b                     dc35e8d9c606    6.6 GB    9 days ago     
qwen2.5vl:3b                   fb90415cde1e    3.2 GB    9 days ago     
qwen3:14b                      bdbd181c33f2    9.3 GB    2 weeks ago    
qwen3:8b                       500a1f067a9f    5.2 GB    2 weeks ago    
bespoke-minicheck:latest       66607904c165    4.7 GB    2 weeks ago    
projectbuddy:0.1-qwen2.5-7b    c8b2b3b117a6    4.7 GB    2 weeks ago    
qwen2.5-coder:7b               dae161e27b0e    4.7 GB    2 weeks ago    
qwen2.5:7b                     845dbda0ea48    4.7 GB    2 weeks ago    
llama3.1:8b                    46e0c10c039e    4.9 GB    2 weeks ago
PS> foreach ($m in "qwen2.5vl:3b", "gemma4:e4b") { $null = (ollama show $m | Out-String) -match "(?s)Capabilities\s*\r?\n(.*?)\r?\n\s*\r?\n"; "${m}: " + (($Matches[1] -split "\s+" | Where-Object { $_ }) -join " ") }
qwen2.5vl:3b: completion vision
gemma4:e4b: completion vision audio tools thinking levels false, true default true
PS> Get-NetTCPConnection -State Listen -LocalPort 11434, 8080, 3000 -ErrorAction SilentlyContinue | ForEach-Object { "$($_.LocalAddress):$($_.LocalPort) $((Get-Process -Id $_.OwningProcess).ProcessName)" }
127.0.0.1:11434 ollama
PS> "open-webui on PATH: " + [bool](Get-Command open-webui -ErrorAction SilentlyContinue); python -B -c "import importlib.util as u; print('open_webui importable:', u.find_spec('open_webui') is not None)"
open-webui on PATH: False
open_webui importable: False
PS> $u = [uri](Get-Content "$env:LOCALAPPDATA\Ecosystem\concentrator.json" -Raw | ConvertFrom-Json).thirdparty_owui_url; "thirdparty_owui_url: scheme $($u.Scheme), port $($u.Port), loopback $($u.IsLoopback)"
thirdparty_owui_url: scheme https, port 443, loopback False
PS> nvidia-smi --query-gpu=name,memory.total --format=csv,noheader
NVIDIA RTX PRO 1000 Blackwell Generation Laptop GPU, 8151 MiB
PS> python -B -c "import sys, nptdms, numpy; print(sys.version.split()[0], 'nptdms', nptdms.__version__, 'numpy', numpy.__version__)"
3.14.4 nptdms 1.14.0 numpy 2.5.5
PS> "EcosystemRunner uninstall key: " + (Test-Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\EcosystemRunner")
EcosystemRunner uninstall key: False
PS> $f = Get-ChildItem $env:USERPROFILE, D:\ -Recurse -Depth 6 -Force -File -ErrorAction SilentlyContinue -Include "northstar*.tdms", "*bakeoff*", "*bake-off*", "*test-set*", "*testset*", "*label*.json*" | Where-Object FullName -NotMatch "\\node_modules\\|\\\.git\\|\\\.copilot\\"; $n = @($f | Where-Object Name -Like "northstar*.tdms"); "northstar*.tdms: $($n.Count) files, largest $(($n | Measure-Object Length -Maximum).Maximum) bytes, outside a wei05-* or lba-* run folder: $(@($n | Where-Object FullName -NotMatch "\\(wei05|lba)-[^\\]+\\").Count)"; $n | ForEach-Object { (Get-FileHash $_.FullName).Hash.Substring(0, 12).ToLower() } | Group-Object -NoElement | ForEach-Object { "  $($_.Count) x sha256 $($_.Name)" }; "other matches (bake-off, test-set, testset or label file names): $(@($f | Where-Object Name -NotLike "northstar*.tdms").Count), not listed"
northstar*.tdms: 32 files, largest 5833 bytes, outside a wei05-* or lba-* run folder: 0
  19 x sha256 223bf788e1e7
  4 x sha256 5a0d8851ea8f
  2 x sha256 6b9a1e257844
  4 x sha256 d3f7058f16b6
  1 x sha256 e44fe8ee1be9
  2 x sha256 f035bc3076a3
other matches (bake-off, test-set, testset or label file names): 4, not listed
PS> (Get-ChildItem $env:USERPROFILE -Directory -Recurse -Depth 3 -Force -ErrorAction SilentlyContinue | Where-Object { $_.Name -match "knowledge|open-?webui|owui" -and $_.FullName -notmatch "\\node_modules\\|\\\.git\\|\\site-packages\\" }).FullName
~\owui-experiment
PS> (Get-ChildItem "$env:USERPROFILE\owui-experiment" -Recurse -File).Count
31
PS> Get-ChildItem "$env:LOCALAPPDATA\Ecosystem\canonical" -Recurse -File | Group-Object Extension -NoElement | ForEach-Object { "$($_.Count) $($_.Name)" }
3 .json
3 .jsonl
1 .txt
PS> $s = Get-Content "$env:LOCALAPPDATA\Ecosystem\status\status.json" -Raw | ConvertFrom-Json; "$($s.date) $($s.time) view=$($s.view) version=$($s.version) billing=$($s.sections.billing | ConvertTo-Json -Compress)"
2026-12-04 14:11:46 view=public version=0.3.0 billing={"state":"over"}
```

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

