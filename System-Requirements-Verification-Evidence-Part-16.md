# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 16 of 24)

## SYS-REQ-026

Verdict: **fails; stays `specified`**. No passing install of the Ecosystem Runner is recorded on either machine, and the planning record, ecosystem-control#482, was opened on 2026-12-01, before any such record could exist. Issue: [#59](https://github.com/svelderrainruiz/ecosystem/issues/59).

| Condition | Evidence |
|-----------|----------|
| A record of a passing install on the laptop. | **None.** I-027b: `EcosystemRunner uninstall key: False`. ecosystem-control#341, "Demonstrate that the Ecosystem installer delivers a working runner on Windows", is `OPEN`, last updated 2026-11-25 (I-026a). No versioned release exists to install: `gh release list` shows `0` tags matching `^v[0-9]` (I-026a); the `installer-test-*` kits are test builds with a stand-in runner payload ([#56](https://github.com/svelderrainruiz/ecosystem/issues/56)). |
| A record of a passing install on the workstation. | **None.** The workstation is Linux; the installer is for Windows. |
| The planning record is dated after the later of the two. | **Fails.** ecosystem-control#482, "First ecosystem persona", is dated `2026-12-01T12:13:55Z` and says "Blocked by: installer delivery" (I-026a); this inventory, [#38](https://github.com/svelderrainruiz/ecosystem/issues/38), is dated 2026-12-04T12:47:13Z. Both precede any passing install record. Either the planning record is re-dated by a new record opened after both installs pass, or the row is changed to allow the inventory before delivery. |


## SYS-REQ-027

Verdict: **stays `specified`**. Neither machine runs the first persona. Issue: [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| On the laptop, a question to the persona is answered by a model process on the laptop. | **Not shown.** Ollama listens on `127.0.0.1:11434` with 11 models, but no Open WebUI runs on the laptop (`open-webui on PATH: False`, `open_webui importable: False`, nothing listens on 8080 or 3000), and the concentrator's laptop Open WebUI URL is `scheme https, port 443, loopback False`, a third-party host (I-027b). No persona is defined. |
| On the workstation, a question to the persona is answered by a model process on the workstation. | **Not shown.** Open WebUI 0.13.4 runs (`open-webui.service loaded active running`) on Ollama at `127.0.0.1:11435` (I-027a), but its four workspace models are `alw-judge-helper` (`qwen3:8b`) and `wei04-coder`, `wei05-coder` and `wei06-coder` (`qwen2.5-coder:7b`), none of them the first persona (I-041a). |


## SYS-REQ-028

Verdict: **stays `specified`**. Both candidate models are local and accept images on both machines, but no persona uses either. Issue: [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| The persona's model accepts an image as input. | **Not shown**, no persona. Both candidates are installed with the same IDs on both machines, `qwen2.5vl:3b` (`fb90415cde1e`, 3.2 GB) and `gemma4:e4b` (`dc35e8d9c606`, 6.6 GB), and `ollama show` lists `vision` for both (I-027a, I-027b). None of the four workspace models has `vision` set (`vision None`, I-041a). |
| A call to the persona sends no request beyond its machine. | **Not shown**: no persona, no traffic capture. The laptop also has `deepseek-v4.1-flash:cloud`, a model that runs remotely (I-027b), which the persona must not use. |


## SYS-REQ-029

Verdict: **stays `specified`**. No bake-off record exists. Issue: [#60](https://github.com/svelderrainruiz/ecosystem/issues/60).

| Condition | Evidence |
|-----------|----------|
| The bake-off record scores both models on the same test set. | **None.** `gh search issues --owner svelderrainruiz "bake-off"` finds ecosystem-control#482, which plans the bake-off and says its results will be posted there, and has `comments 0` (I-026a); the other hits are this batch, older planning issues and labview-benchmark-actor#150, none a scored record. No file named `*bakeoff*` or `*bake-off*` is on the workstation (I-027a); the laptop's four matches of its bake-off, test-set and label search are counted, not listed, and none is a north-star test set (I-027b). |
| … and states each model's peak memory on the laptop's GPU. | **None.** The laptop's GPU is `NVIDIA RTX PRO 1000 Blackwell Generation Laptop GPU, 8151 MiB` (I-027b), the 8 GB bound. |
| The persona's model is the highest scorer whose peak is at most 8 GB. | **Not shown**, no persona. |


## SYS-REQ-030

Verdict: **stays `specified`**. No north star built from wei05's fixtures and no persona reader exist. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| For a north star built from wei05's test fixtures, the persona lists every indexed frame, split and hit with 0 differences from `index.json`, and names the metric group's channels. | **Not shown.** The workstation's LBA clone at `bd91905` has the `wei05-golden` fixture: 4 PNG frames, `golden.json` and one split, `images-00001.tdms` with its index (I-027a). It is not a north star: it has no `northstar.tdms`, no `index.json`, no `Hits` and no metric group. The laptop has 32 `northstar*.tdms` files, at most 5833 bytes, all inside wei05 or LBA test-run folders, with 6 distinct contents (I-027b); none is the north star of SYS-REQ-030 built and kept as a test input. |
| For the workstation's north star, the persona reads the metric group and reports 0 frames. | **Not shown.** No `northstar*.tdms` is on the workstation (I-027a), and no persona. |


## SYS-REQ-031

Verdict: **stays `specified`**. No persona reader, and no npTDMS pin. Issues: [#62](https://github.com/svelderrainruiz/ecosystem/issues/62), [#63](https://github.com/svelderrainruiz/ecosystem/issues/63).

| Condition | Evidence |
|-----------|----------|
| The reader's interpreter prints `Python 3.14.4`. | Both machines have CPython 3.14.4 (I-027a: `Python 3.14.4`; I-027b: `3.14.4`), but no persona reader exists to run on it. |
| … and imports `nptdms` at the version pinned for the release (SYS-REQ-015). | **Not shown.** The laptop imports `nptdms 1.14.0` with `numpy 2.5.5` (I-027b); the workstation cannot import it (`nptdms importable: False`, I-027a). `installer/pins.json` at `7b7a088` pins neither npTDMS nor NumPy (`git grep -c` finds nothing, exit 1), as Open Issue 4 says, so there is no pinned version to compare with. |


## SYS-REQ-032

Verdict: **stays `specified`**. No persona session on the laptop, and no traffic capture. Issue: [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| While the persona on the laptop reads frames, a capture of its outbound traffic holds 0 bytes of frame data, PNG, on-screen text or frame description. | **Not shown**: no persona on the laptop (SYS-REQ-027). |
| Any other outbound payload is redacted metadata. | **Not shown**, as above. |


## SYS-REQ-033

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| 100 % of the capture times in `ImageIndex` of the test north star decode to the recorded pixel SHA-256. | **Not shown**: no test north star with an `ImageIndex` (SYS-REQ-030), no reader. |


## SYS-REQ-034

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| A frame altered in one byte is refused in 100 % of cases; an unchanged frame is used. | **Not shown**: no reader. |


## SYS-REQ-035

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| Each hit of the test set gets a description; at least 90 % name the labelled application and window state. | **Not shown**: no labelled hits. The only label files found on the workstation are 15 copies of projectbuddy's `pilot-labels.json`, which label claims (`claim`, `kind`, `label`, `reason`), not frames, and 12 files of Copilot session-state folders (I-027a). |


## SYS-REQ-036

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| At least 90 % of the test frames: the labelled application and window state. | **Not shown**: no labelled frames. |


## SYS-REQ-037

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| A character error rate of at most 5 % over the labelled text. | **Not shown**: no labelled text. |


## SYS-REQ-038

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| At least 90 % of the labelled pairs: the labelled change; 100 % of identical pairs: no change. | **Not shown**: no labelled pairs. |


## SYS-REQ-039

Verdict: **stays `specified`**. No labelled test set and no persona exist, so this capability cannot be scored. Issues: [#61](https://github.com/svelderrainruiz/ecosystem/issues/61), [#62](https://github.com/svelderrainruiz/ecosystem/issues/62).

| Condition | Evidence |
|-----------|----------|
| At least 90 % of the points asked within 5 % of the axis range. | **Not shown**: no test north star with a metric group, no rendered charts. |


## SYS-REQ-040

Verdict: **fails; stays `specified`**. A persona was prioritized after grant G22 without naming a capability that it augments. Issue: [#67](https://github.com/svelderrainruiz/ecosystem/issues/67).

| Condition | Evidence |
|-----------|----------|
| Each prioritized persona's record names the capability of SYS-REQ-033 to SYS-REQ-039 that it augments. | **Fails.** G22 was merged in ecosystem-ops#49 at `2026-12-01T12:13:11Z` (`4e51a65b63218024e8c8d2f5f553644a4521905e`). Since then, ecosystem-control#498 ("Concentrator v0.1.2: install the sandbox VS Code + benchmark actor persona entry", `2026-12-01T16:10:35Z`) and [ecosystem#24](https://github.com/svelderrainruiz/ecosystem/issues/24) ("Persona: read the canonical run-a79502ec capture through a derived, read-only folder", `2026-12-04T07:02:44Z`) prioritized the Benchmark Actor persona; neither body names `frame-extract`, `hash-verify`, `hit-correlate`, `ui-state`, `ocr`, `frame-diff`, `chart-read` or "augment" (`names a capability of SYS-REQ-033 to 039: false`, I-026a). |
| 0 prioritized personas lack one. | **Fails**: at least one, the Benchmark Actor persona. Its records could name the capability it augments, or the operator could record it as an exception to G22. The workstation's four Open WebUI personas were created on 2026-11-30, before G22 (I-041a). |


## SYS-REQ-041

Verdict: **stays `specified`**. No Knowledge base is built from the ecosystem wiki or the site. Issue: [#64](https://github.com/svelderrainruiz/ecosystem/issues/64).

| Condition | Evidence |
|-----------|----------|
| The persona has the Knowledge base attached. | **Not shown**: no first persona (SYS-REQ-027). |
| Each file of the Knowledge base traces to a page of the ecosystem wiki or the published site, with 0 other files. | **Not shown.** The workstation's Open WebUI has four Knowledge bases, `alw-judge-docs` (6 files), `wei06-docs` (4), `wei05-docs` (4) and `wei04-docs` (9) (I-041a). Their files are member documents, uploaded on 2026-11-30 for the coder and judge personas, not pages of the ecosystem wiki or the site; I-041a records their counts and one hash per Knowledge base, not their names. The laptop has no Open WebUI, so no Knowledge base; its folder `~\owui-experiment` holds 31 files, counted and not listed (I-027b). |


## SYS-REQ-042

Verdict: **stays `specified`**. No `owui-doc-sync` job exists. Issue: [#64](https://github.com/svelderrainruiz/ecosystem/issues/64).

| Condition | Evidence |
|-----------|----------|
| The Knowledge base matches the wiki head and the site as they were at most 60 minutes plus one sync run earlier. | **Not shown.** The workstation has no system or user unit file, no file under `/etc/systemd`, `/opt`, `/usr/local/bin`, `~/.config/systemd` or `~/.local/bin`, and no crontab line named `doc-sync` (four counts of `0`, and no loaded unit, I-027a); `owui-doc-sync` appears in this repository only in the SyRS and this page (`git grep -l`). The only Open WebUI timer is `owui-healthcheck.timer` (`OnUnitActiveSec=1h`), which asks each persona one question and changes no Knowledge base; the four Knowledge bases were last updated on 2026-11-30 (I-041a). |

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

