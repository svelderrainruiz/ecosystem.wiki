# Ecosystem: system requirements specification (part 7 of 7)

| Date | Change |
|------|--------|
| 2026-12-04 | SYS-REQ-056 re-checked at `3806900`: `status --html` now resolves the path once, for its checks, and writes the page to that destination, so a link retargeted into a OneDrive folder while the status is collected can no longer take the page there (ecosystem#50). Every condition is shown at `3806900`, and the row stays `Verified`; the totals do not change. Evidence in [[System-Requirements-Verification-Evidence]]. |
| 2026-12-05 | Batch 3 of ecosystem#33 (ecosystem#37), against `422cfaa` and ecosystem-site `de1f62d`. SYS-REQ-006 has its host check, `tools/check-host-python.py`, with `tests/test_check_host_python.py`, and is `Verified`: the check passes on the laptop (Windows) and on the workstation (Linux), where every interpreter on `PATH` is the OS-owned `/usr/bin/python3` or the `/usr/bin/python3.14` it links to. SYS-REQ-050 fails and stays `specified`: the stand-in runner payload of the `installer-test-*` kits (ecosystem#56), the site's `status.json`, generated from the RSR requirement registry on the workstation (ecosystem-site#44), and the two Benchmark Actor screenshots of the site's briefing, taken from the operator's slide deck (ecosystem-site#45), are not public; the Knowledge bases have no build whose inputs could be listed (ecosystem#38); and [[INST-TC-049]]'s network capture is not recorded. Of the 66 rows, 22 are `Verified`, 3 are `Partial` and 41 are `specified`. Evidence in [[System-Requirements-Verification-Evidence]]. |

---

Generated from [docs/installer-spec/syrs.md](https://github.com/svelderrainruiz/ecosystem/blob/main/docs/installer-spec/syrs.md) on `main`. Edit the source in the repository, not this page.

