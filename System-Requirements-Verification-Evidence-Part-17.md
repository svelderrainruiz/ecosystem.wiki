# Ecosystem: system requirements verification evidence, batches 1 to 3 and 5 (part 17 of 24)

## SYS-REQ-043

Verdict: **stays `specified`**. A caller passes the field, but the two-call test was not run. Issue: [#65](https://github.com/svelderrainruiz/ecosystem/issues/65).

| Condition | Evidence |
|-----------|----------|
| A request with `files: [{"type": "collection", "id": …}]` returns sources from the Knowledge base. | **Not shown.** The hourly healthcheck (`/opt/owui-maintenance/owui-healthcheck.py`, sha256 `66d7fda3765303affc44216426eb5108e0794ae5ef9dd63ad3b7216fadbbb941`) posts to `/api/chat/completions` with the field (line 29, I-043a), and its last run passed for all four personas (`ok=True`, I-027a); but it checks the answer, not the sources returned. |
| The same request without the field returns none. | **Not shown.** The test needs two POSTs to the chat-completions API, which this read-only inventory did not send. `verify/owui_client.py` 64 sends only `model` and `messages`, so the claim-verification loop does no retrieval (Open Issue 6). |


## SYS-REQ-044

Verdict: **stays `specified`**. No challenge records exist. Issue: [#66](https://github.com/svelderrainruiz/ecosystem/issues/66).

| Condition | Evidence |
|-----------|----------|
| 100 % of closed challenges have the number of paid calls and the number of calls answered by local personas recorded. | **Not shown.** No challenge record was found on either machine or on GitHub. The workstation's weekly KPI report (`~/.local/state/ecosystem-control/kpi-report.txt`, the 7 days to 2026-11-30) counts chores and `agent_calls_avoided: 1008`, not paid and local calls per challenge (I-027a). Where the records live is Open Issue 7. |


## SYS-REQ-045

Verdict: **stays `specified`**. No statement without an overage is recorded. Issue: [#66](https://github.com/svelderrainruiz/ecosystem/issues/66), whose challenge records this row is checked against together with a billing statement.

| Condition | Evidence |
|-----------|----------|
| One billing period's statement shows no overage charge. | **Not shown.** No billing statement is recorded. The laptop concentrator's status of 2026-12-04 14:11:46 shows the current period's billing section as `{"state":"over"}` (I-027b), the level that `concentrator/render.py` `billing_level` (46–50 at `7b7a088`) gives when the net amount is above zero or the credits used exceed those included ("over: paid beyond the included credits"). Only the level is recorded here, not an amount. |


## SYS-REQ-075

Verdict: **Partial**. Every condition is shown at the tag, but DRS-REQ-005, DRS-REQ-018, DRS-REQ-023 and DRS-REQ-024 are `Partial` there. Open conditions: DRS-REQ-005 criterion 5, `run.tdms` opened in Measurement Data Viewer 0.6.0 on the laptop; DRS-REQ-018, opening a run from LBA 3.0.0 (LBA#178, DRS#55); DRS-REQ-023, E4 acceptance, E6 display timing and real laptop acceptance (DRS#35), tracked in DRS#55; DRS-REQ-024, calling the trace check from LBA (LBA-REQ-129). Issue: [#52](https://github.com/svelderrainruiz/ecosystem/issues/52).

| Condition | Evidence |
|-----------|----------|
| The conversion, the one-command review and the trace check each take the run folder as their only run input (DRS-REQ-005, DRS-REQ-018, DRS-REQ-024). | The SRS at the tag states it: DRS-REQ-018's inputs are the run folder and the station root, and DRS-REQ-024's are the run folder and, optionally, the expected UTC offset. T-005 (7 cases) and T-024 (12 cases) pass in D-1 and D-2. T-018 (5 cases, DIAdem stubbed): all 5 pass in D-1. In D-2, 4 pass, and the Windows-only case "T-018: a station copy held open by its review refuses with code 7 and stays as it was" is skipped ("only Windows refuses to replace an open file"). Within the passing case "each refusal exits with its code and one line, and leaves the run folder unchanged", the Windows-only subcase "a run compared with a junction to it" is also skipped in D-2 ("a directory junction exists only on Windows"). Both pass in D-1, on Windows, where DRS runs. |
| In the review's compare mode, `tools/open-review.ps1 -CompareRunFolder` takes a second LBA run folder as its only other run input, and refuses a run without the anchor or with two markers matching it with exit code 4 before DIAdem is contacted (DRS-REQ-018's code table, code 4; DRS-REQ-023; DRS ADR-0019 decision 7). | DRS-REQ-018's code table at the tag gives code 4 for E4's `-CompareRunFolder`, "a run without the anchor or with two markers matching it", and ADR-0019 decision 7 says Node finds both anchors before DIAdem is contacted. DRS-REQ-023's RTM note at the tag records T-023's compare runs (DRS#86): a run without the anchor refused, checked host-free, and both run folders unchanged in the native smoke on two real runs. DRS-REQ-023 is `Partial` at the tag. |
| An ambiguous or mismatched `NITraces` folder is refused (DRS-REQ-009). | T-009 (7 cases) passes in D-1 and D-2. DRS-REQ-009 is `Implemented` at the tag. |
| The trace check refuses a folder that is not a finished LBA run with exit code 4 and one line on stderr, `<cause>. <fix hint>`, and writes nothing (DRS-REQ-024, whose code table takes code 4 from DRS-REQ-018's). | DRS-REQ-024's code table at the tag gives code 4, "Not a finished LBA run". The T-024 case "each refusal of check-traces.ps1 exits with its code and one line, and writes nothing" passes in D-1. |
| Each of the three leaves every run folder given, including the compared one, unchanged (DRS-REQ-014; DRS-REQ-018, criterion 3, the tree digest in T-018; DRS-REQ-024, criterion 5, nothing written; DRS-REQ-023, both run folders of a compare run). | T-014 (16 cases) and T-024 (12 cases) pass in D-1 and D-2, including every T-024 tree-digest check. Every T-018 tree-digest check passes in D-1. In D-2 the other T-018 digest checks pass, but two are skipped as Windows-only: the code 7 case and the junction subcase named above. DRS-REQ-014 is `Implemented`. The RTM notes of DRS-REQ-018 and DRS-REQ-024 at the tag record the unchanged tree digest, with DIAdem stubbed. DRS-REQ-023's RTM note at the tag records both run folders unchanged in the compare mode's native smoke (DRS#86). |
| Every cited row that is not `Implemented` in DRS's RTM at the tag is listed as an open condition. | Shown: DRS-REQ-005, DRS-REQ-018, DRS-REQ-023 and DRS-REQ-024 are `Partial` at the tag, and the verdict lists their open conditions. DRS-REQ-009 and DRS-REQ-014 are `Implemented`. |


## SYS-REQ-076

Verdict: **Partial**. Every condition is shown at the tag, but DRS-REQ-005 is `Partial` there. Open condition: its criterion 5, `run.tdms` opened in Measurement Data Viewer 0.6.0 on the laptop. Issue: [#52](https://github.com/svelderrainruiz/ecosystem/issues/52).

| Condition | Evidence |
|-----------|----------|
| `run.tdms` holds the seven groups and the root property `drs_schema` that names `diadem-reviewer-station/run@1` (DRS-REQ-005). | T-005 "run.tdms holds the seven groups and drs_schema" and the other T-005 cases (7 in all) pass in D-1 and D-2. DRS's npTDMS cross-check, "npTDMS reads run.tdms as the test reader does", passes in D-1 and is skipped in D-2 ("no Python with nptdms" on the runner). |
| Every instant is `Time_s` on the DETT host clock (DRS-REQ-007). | T-007 (4 cases) passes in D-1 and D-2. DRS-REQ-007 is `Implemented`. |
| The markers, the uniform 0.1 s curves, the 1 ms event counts and each input's first and last instant are in the file (DRS-REQ-010 to DRS-REQ-013). | T-010 to T-013 pass in D-1 and D-2. DRS-REQ-010 to DRS-REQ-013 are `Implemented`. |
| The file is written only under `<stationRoot>\run-<uuid>\`, and a station root inside a `captures\run-*` folder is refused (DRS-REQ-014). | T-014 (16 cases), including T-014.3, passes in D-1 and D-2. DRS-REQ-014 is `Implemented`. |
| Every cited row that is not `Implemented` in DRS's RTM at the tag is listed as an open condition. | Shown: DRS-REQ-005 is `Partial` at the tag, and the verdict lists its open condition. The other cited rows are `Implemented`. |


## SYS-REQ-077

Verdict: **Partial**. Every condition is shown at the tag, but DRS-REQ-018 is `Partial` there. Open condition: opening a run from LBA 3.0.0 (LBA#178, DRS#55). DRS-REQ-019 is `Implemented`; its RTM note says a native refusal of an unlisted release cannot be exercised, because none is installed, so that case is shown with DIAdem stubbed. Issue: [#52](https://github.com/svelderrainruiz/ecosystem/issues/52).

| Condition | Evidence |
|-----------|----------|
| Each file of `diadem-reviewer-station-v0.2.0.zip` is named by DRS's packaging list, and none is NI content. | D-3: its 54 entries are exactly `FILES` at the tag, and none is an NI binary, help file, manual, installer or TDMS file. |
| `diadem-support.json` names the supported 64-bit releases by product name and version only (DRS-REQ-019). | At the tag it lists one release: `product` `DIAdem 2026 Q4`, `productVersion` `26.8.0f10135`, `bitness` 64, and no other key. T-019: all 6 cases pass in D-1. In D-2, 5 pass, and the Windows-only case "T-019: the bundled probe runs in a child of a Restricted session without requiring DIAdem" is skipped (it runs only on Windows, and no reason is printed). |
| An absent, unlisted or 32-bit DIAdem registration is refused with a fix hint before conversion or DIAdem contact, and detection reads registration metadata only (DRS-REQ-018, DRS-REQ-019). | The T-019 cases "absent, unlisted and 32-bit registrations are refused with a fix hint", "a verified 64-bit product version is admitted using registration metadata only" and "the live route refuses an unlisted DIAdem release before conversion or DIAdem contact" pass in D-1, with DIAdem stubbed. |
| Every cited row that is not `Implemented` in DRS's RTM at the tag is listed as an open condition. | Shown: DRS-REQ-018 is `Partial` at the tag, and the verdict lists its open condition. DRS-REQ-019 is `Implemented`. |


## SYS-REQ-078

Verdict: **Verified**. Every condition is shown at the tag, and DRS-REQ-014 and DRS-REQ-016 are both `Implemented` there.

| Condition | Evidence |
|-----------|----------|
| DRS's data-boundary check runs on every pull request and each push to `develop`, and passes on the tag commit (DRS-REQ-016). | `.github/workflows/data-boundary.yml` at the tag runs on `pull_request` and on `push` to `main` and `develop`. Its run on the tag commit, [`data-boundary`](https://github.com/labview-benchmark-actor-plugins/diadem-reviewer-station/actions/runs/47996630006/job/147241461440), is `success` (D-2). The Python tests of the check pass in D-1. |
| `test/fixtures/APPROVED.md` lists each waived file with a link to its approval item on ecosystem discussion #25. | At the tag it waives one file, `test/fixtures/example/resources.jsonl` ("Truncated subset, times shifted, GPU names replaced"), with the link of item D5 on ecosystem discussion #25 (`#discussioncomment-20137499`). |
| The release asset holds no file under `test/`. | D-3: no entry of `diadem-reviewer-station-v0.2.0.zip` is under `test/` or `tests/`. |
| T-014 shows the run folder unchanged after a conversion, with only `<stationRoot>\run-<uuid>\` changed (DRS-REQ-014). | The T-014.1 and T-014.2 case for a read-only run folder (it converts, only `<stationRoot>\run-<uuid>\` changes, and the run listing stays) passes in D-1 and D-2, with the other T-014 cases (16 in all). |
| Every cited row that is not `Implemented` in DRS's RTM at the tag is listed as an open condition. | Shown: none is. DRS-REQ-014 and DRS-REQ-016 are `Implemented` at the tag. |


## SYS-REQ-079

`Partial`. On the laptop, in a clone of ecosystem-ui at `2d5f874` and in ecosystem-ops `6f1fdd9` (the same package under `tools/ecosystem-ui`): `npm run types-report --silent -- labview/type-report.txt --vi labview` prints `39 types, 0 differences`; `npm test` gives 32 of 32 and 26 of 26. Open condition: four types of the 43 of the mapping table have no type VI (`Banner`, `EncodedFrame`, `Reading`, `Handoff`).


## SYS-REQ-080

`Verified`. In ecosystem-ui at `2d5f874`: `npm test` gives 32 of 32; the parser's 11 cases are among them (the two forms of absence; the unit of a measured value).


## SYS-REQ-081

`Verified`. In ecosystem-ui at `2d5f874`: `npm test` 32 of 32 and `npm run typecheck` exit 0. In ecosystem-ops at `6f1fdd9`, under `tools/ecosystem-ui`: `npm test` 26 of 26 and `npm run typecheck` exit 0.


## SYS-REQ-082

`specified`. Measured on 2026-12-17: the 38 rows of the panel run from pixel row 462 to 1313 at the reference scaling of 150 %. Open condition: the reading from three metres.


## SYS-REQ-083

`specified`. Measured on the frame of 2026-12-17: the workstation group holds twelve rows, read over one read-only SSH session. Open condition: the presence, health, free space and age of the last backup of every backup disk.


## SYS-REQ-084

`specified`. Not measured on 2026-12-17.

---

Generated from [docs/installer-spec/syrs-evidence.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs-evidence.md) on `main`. Edit the source in the repository, not this page.

