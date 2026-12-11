# INST-TC-072

<!-- page-kind: stub -->
No test definition exists yet: this stub records the docs/installer-spec/test-plan.md row of INST-TC-072.
- **Level:** L0
- **Requirements:** 118
- **Precondition:** `tests/test_filing.py` (`FilingJson`, `Setup`)
- **Steps:** Validate a written `filing.json`, an empty list, and documents with another schema, an extra key, a relative path, a repeated path, an empty or other LabVIEW label and a missing key; run without Git on a fresh machine, and with a valid `filing.json` already written and no copy ready
- **Expected result:** The written file is valid; the empty list and each fault are found; with no copy ready `filing.json` is not written, an existing one keeps its bytes and time, the receipt's `filingJson` is `not-written` (`no-plugins-copy-ready`) and the exit code is 3
